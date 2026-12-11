Here is a quick, end-to-end setup guide to deploy `gammu-smsd` with UTF-8 Chinese support and Telegram forwarding on a fresh Proxmox LXC container.

## Disclaimer

> **Use at Your Own Risk:** I take no credit and/or responsibility for the code provided in this guide, as it was generated with the assistance of Google Gemini. However, I have personally tested and verified this exact setup on my own environment:
> * **Hypervisor:** Proxmox VE 9.2.28
> * **Guest OS:** Debian 13 (Trixie) LXC
> * **4G Module:** DJI 4G Module Gen 1 (However it worked on EC20/EC25 module as well)
>
> However feel free to ping me on GitHub if you run into questions or need help!

---

### **0\. Create a Debian LXC in Proxmox VE**

Provision a fresh Debian 12 LXC container (also compatible with Debian 13\) on Proxmox VE with low resource requirements:

* **CPU:** 1 vCPU  
* **RAM / Swap:** 128 MB RAM / 128 MB Swap  
* **Disk:** 4 GB

Assign a fixed IP address, update packages with `apt update && apt upgrade -y`, and shut down the LXC container before proceeding to the next step.

### **1\. Proxmox Host Passthrough (CT Config)**

Before starting the new LXC container, map the USB GSM modem device (e.g., `/dev/ttyUSB0` or a persistent `/dev/serial/by-id/...` symlink) into the container's config on the Proxmox host (`/etc/pve/lxc/<CTID>.conf`):

```sh
lxc.cgroup2.devices.allow: c 188:* rwm
lxc.cgroup2.devices.allow: c 189:* rwm
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
lxc.mount.entry: /dev/bus/usb dev/bus/usb none bind,optional,create=dir
lxc.mount.entry: /dev/ttyUSB0 dev/ttyUSB0 none bind,optional,create=file
lxc.mount.entry: /dev/ttyUSB1 dev/ttyUSB1 none bind,optional,create=file
lxc.mount.entry: /dev/ttyUSB2 dev/ttyUSB2 none bind,optional,create=file
lxc.mount.entry: /dev/ttyUSB3 dev/ttyUSB3 none bind,optional,create=file

```

*(Note: If you use an unprivileged LXC container, ensure permissions on `/dev/ttyUSB0` allow the container's `dialout` group (`gid 20` \-\> host `100020`) to read/write the device.)*

*Verify Step*

```sh
grep -H . /sys/bus/usb/devices/*/product /sys/bus/usb/devices/*/manufacturer 2>/dev/null
```

### **2\. Base System, Timezone & Packages**

Inside the new LXC container, set your timezone, install `gammu`, `gammu-smsd`, `curl`, and `python3-minimal` (needed for `tg_cmd_bot.py`), and set `C.utf8` system-wide so interactive editors (`nano`/`vi`) handle Chinese UTF-8 cleanly:

```sh
timedatectl set-timezone Asia/Hong_Kong
apt-get update && apt-get install -y gammu gammu-smsd curl python3-minimal

update-locale LANG=C.utf8 LC_ALL=C.utf8
export LANG=C.utf8
export LC_ALL=C.utf8

```

Verify your UTF-8 locale is available (`C.utf8` is included by default in Debian):

```sh
locale -a
```

### **3\. Force UTF-8 on the `gammu-smsd` Daemon**

Create the drop-in directory for `gammu-smsd` to force `C.utf8` (preventing Chinese characters from turning into `?`) and trigger `tg-alert@%n` if the service fails:

```sh
mkdir -p /etc/systemd/system/gammu-smsd.service.d

cat <<'EOF' > /etc/systemd/system/gammu-smsd.service.d/locale.conf
[Service]
Environment="LANG=C.utf8"
Environment="LC_ALL=C.utf8"
EOF

cat <<'EOF' > /etc/systemd/system/gammu-smsd.service.d/override.conf
[Unit]
OnFailure=tg-alert@%n
EOF

```

*Verify Step*

```sh
cat /etc/systemd/system/gammu-smsd.service.d/override.conf
cat /etc/systemd/system/gammu-smsd.service.d/locale.conf
```

### 

### **4\. Configure `/etc/gammu-smsdrc`**

Configure the modem port, file spooling, standard UTF-8 inbox format, and the `RunOnReceive` hook:

```sh
cat <<'EOF' > /etc/gammu-smsdrc
[gammu]
port = /dev/ttyUSB2
connection = at115200

[smsd]
service = files
logfile = syslog
debuglevel = 0
inboxformat = standard
transmitformat = auto
runonreceive = /usr/local/bin/sms2tg.sh
inboxpath = /var/spool/gammu/inbox/
outboxpath = /var/spool/gammu/outbox/
sentsmspath = /var/spool/gammu/sent/
errorsmspath = /var/spool/gammu/error/

EOF
```

(Note: Verify whether your DJI 4G module's AT port is `/dev/ttyUSB2` or `/dev/ttyUSB0`, and keep `MODEM_DEVICE` in `/etc/sms2tg.env` aligned with the active port you want monitored.)

*Verify Step*

```sh
cat /etc/gammu-smsdrc
```

### **5\. Create the Shared Environment File (`/etc/sms2tg.env`)**

Store all Telegram credentials, paths, and bot settings in one central config file:

```sh
cat <<'EOF' > /etc/sms2tg.env
# Telegram Credentials
BOT_TOKEN="YOUR_TELEGRAM_BOT_TOKEN"
CHAT_ID="YOUR_TELEGRAM_CHAT_ID"

# Gammu & Modem Paths
MODEM_DEVICE="/dev/ttyUSB0"
GAMMU_SPOOL_DIR="/var/spool/gammu"
GAMMU_SERVICE_NAME="gammu-smsd"

# Command Bot Settings
POLL_TIMEOUT="30"
RETRY_DELAY="5"
ALLOWED_COMMANDS="/status,/gammu_stop,/gammu_start,/lastsms,/reboot_lxc"
EOF

chmod 640 /etc/sms2tg.env
chown root:gammu /etc/sms2tg.env 2>/dev/null || chmod 600 /etc/sms2tg.env
```

*Verify Step*

```sh
cat /etc/sms2tg.env | less \ls -las /etc/sms2tg.env
```

### **6\. Create the SMS Forwarding Script (/usr/local/bin/sms2tg.sh)**

Forwards incoming SMS (including multi-part messages) with sender, message body, and formatted timestamp parsed from the Gammu inbox filename:

```sh
cat <<'EOF' > /usr/local/bin/sms2tg.sh
#!/bin/bash
export LANG=C.utf8
export LC_ALL=C.utf8

CONF_FILE="/etc/sms2tg.env"
[ -f "$CONF_FILE" ] && source "$CONF_FILE"

INBOX_DIR="${GAMMU_SPOOL_DIR:-/var/spool/gammu}/inbox"

if [ $# -gt 0 ] && [ -f "${INBOX_DIR}/$1" ]; then 
    SENDER=$(echo "$1" | cut -d'_' -f4)
    RAW_DATE=$(echo "$1" | cut -d'_' -f1 | sed 's/^IN//')
    RAW_TIME=$(echo "$1" | cut -d'_' -f2)
    TIMESTAMP="${RAW_DATE:0:4}-${RAW_DATE:4:2}-${RAW_DATE:6:2} ${RAW_TIME:0:2}:${RAW_TIME:2:2}:${RAW_TIME:4:2}"

    TEXT=""
    for FILE in "$@"; do 
        [ -f "${INBOX_DIR}/$FILE" ] && TEXT+=$(cat "${INBOX_DIR}/$FILE") 
    done 
else
    SENDER="$SMS_1_NUMBER"
    TIMESTAMP=$(date "+%Y-%m-%d %H:%M:%S")
    TEXT=""
    for i in $(seq 1 "${SMS_MESSAGES:-1}"); do
        var="SMS_${i}_TEXT"
        TEXT+="${!var}"
    done
fi

curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
  -d chat_id="$CHAT_ID" \
  --data-urlencode "text="$'\xf0\x9f\x93\xa9'" From: ${SENDER}"$'\n\n'"${TEXT}"$'\n\n'$'\xf0\x9f\x95\x92'" Time: ${TIMESTAMP}" > /dev/null
EOF
chmod +x /usr/local/bin/sms2tg.sh

```

### **7\. Create the Failure Alert Script & `systemd` Template (`tg-alert@.service`)**

```sh
cat <<'EOF' > /usr/local/bin/tg_alert.sh
#!/bin/bash
export LANG=C.utf8
export LC_ALL=C.utf8

CONF_FILE="/etc/sms2tg.env"
[ -f "$CONF_FILE" ] && source "$CONF_FILE"

SERVICE_NAME="${1:-unknown-service}"
HOST_NAME=$(hostname)
NOW=$(date "+%Y-%m-%d %H:%M:%S")

curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
  -d chat_id="$CHAT_ID" \
  --data-urlencode "text="$'\xf0\x9f\x9a\xa8'" Service Alert (${HOST_NAME})"$'\n\n'"• Unit: ${SERVICE_NAME}"$'\n'"• State: Dead / Failed"$'\n\n'$'\xf0\x9f\x95\x92'" Time: ${NOW}" > /dev/null
EOF
chmod +x /usr/local/bin/tg_alert.sh

cat <<'EOF' > /etc/systemd/system/tg-alert@.service
[Unit]
Description=Send Telegram alert when %i fails 
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/tg_alert.sh %i
EOF
```

*Verify Step*

```sh
cat /usr/local/bin/tg_alert.shcat /etc/systemd/system/tg-alert@.service
```

### **8\. Create the Telegram Command Bot Script (`/usr/local/bin/tg_cmd_bot.py`)**

Listens for `/status`, `/ping`, or `/check` from your `CHAT_ID` and replies with `gammu-smsd` health and LXC system metrics:

```sh
cat <<'EOF' > /usr/local/bin/tg_cmd_bot.py
#!/usr/bin/env python3
from datetime import datetime
import json
import os
import shutil
import socket
import subprocess
import sys
import time
import urllib.parse
import urllib.request

CONF_FILE = "/etc/sms2tg.env"

def load_env_file(path):
    if not os.path.exists(path):
        return
    with open(path, encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if not line or line.startswith("#") or "=" not in line:
                continue
            k, v = line.split("=", 1)
            os.environ.setdefault(k.strip(), v.strip().strip('"').strip("'"))

load_env_file(CONF_FILE)

BOT_TOKEN = os.environ["BOT_TOKEN"]
ALLOWED_CHAT_ID = os.environ["CHAT_ID"]
MODEM_DEVICE = os.environ.get("MODEM_DEVICE", "/dev/ttyUSB2")
SPOOL_DIR = os.environ.get("GAMMU_SPOOL_DIR", "/var/spool/gammu")
SERVICE_NAME = os.environ.get("GAMMU_SERVICE_NAME", "gammu-smsd")
SMS2TG_SCRIPT = os.environ.get("SMS2TG_SCRIPT", "/usr/local/bin/sms2tg.sh")
POLL_TIMEOUT = int(os.environ.get("POLL_TIMEOUT", "30"))
RETRY_DELAY = int(os.environ.get("RETRY_DELAY", "5"))
MAX_MSG_AGE = int(os.environ.get("MAX_MSG_AGE", "120"))
DEFAULT_CMDS = "/status,/ping,/check,/gammu_stop,/gammu_start,/lastsms,/reboot_lxc"
ALLOWED_COMMANDS = {c.strip() for c in os.environ.get("ALLOWED_COMMANDS", DEFAULT_CMDS).split(",") if c.strip()}

API_URL = f"https://api.telegram.org/bot{BOT_TOKEN}"
CONFIRM_TTL = 30  # seconds before confirmation prompt expires
pending_reboot_ts = 0.0

def log_err(msg):
    ts = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    print(f"[{ts}] {msg}", file=sys.stderr, flush=True)

def api_call(method, params):
    data = urllib.parse.urlencode(params).encode("utf-8")
    try:
        req = urllib.request.urlopen(f"{API_URL}/{method}", data=data, timeout=10)
        return json.loads(req.read().decode("utf-8"))
    except Exception as e:
        log_err(f"API error ({method}): {e}")
        return None

def register_commands():
    commands = [
        {"command": "status", "description": "Check gammu-smsd & system status"},
        {"command": "ping", "description": "Check bot and modem status"},
        {"command": "check", "description": "Check gammu-smsd & system status"},
        {"command": "lastsms", "description": "Resend the latest received SMS"},
        {"command": "gammu_stop", "description": "Stop gammu-smsd service"},
        {"command": "gammu_start", "description": "Start gammu-smsd service"},
        {"command": "reboot_lxc", "description": "Reboot LXC container (with confirmation)"},
    ]
    api_call("setMyCommands", {"commands": json.dumps(commands)})

def send_msg(text, reply_markup=None):
    params = {"chat_id": ALLOWED_CHAT_ID, "text": text}
    if reply_markup is not None:
        params["reply_markup"] = json.dumps(reply_markup)
    api_call("sendMessage", params)

def edit_msg(message_id, text):
    api_call("editMessageText", {
        "chat_id": ALLOWED_CHAT_ID,
        "message_id": message_id,
        "text": text,
    })

def answer_callback(callback_id, text=""):
    params = {"callback_query_id": callback_id}
    if text:
        params["text"] = text
    api_call("answerCallbackQuery", params)

def fmt_bytes(b):
    if b >= 1024**3:
        val = b / (1024**3)
        return f"{val:.1f}".rstrip("0").rstrip(".") + "G"
    return f"{int(b / (1024**2))}M"

def get_system_status():
    uptime_str = subprocess.run(["uptime", "-p"], capture_output=True, text=True).stdout.strip()

    total, used, _ = shutil.disk_usage("/")
    disk_pct = round((used / total) * 100)
    disk_str = f"{fmt_bytes(used)} / {fmt_bytes(total)} ({disk_pct}%)"

    meminfo = {}
    with open("/proc/meminfo", encoding="utf-8") as f:
        for line in f:
            parts = line.split(":")
            if len(parts) == 2:
                meminfo[parts[0].strip()] = int(parts[1].strip().split()[0]) * 1024

    mem_total = meminfo.get("MemTotal", 0)
    mem_avail = meminfo.get("MemAvailable", meminfo.get("MemFree", 0))
    mem_used = mem_total - mem_avail
    mem_total_mb = int(mem_total / (1024**2))
    mem_used_mb = int(mem_used / (1024**2))
    mem_pct = (mem_used / mem_total * 100) if mem_total else 0
    mem_str = f"{mem_used_mb}MB / {mem_total_mb}MB ({mem_pct:.1f}%)"

    return (
        f"📊 System Status\n"
        f"• Uptime: {uptime_str}\n"
        f"• Disk (/): {disk_str}\n"
        f"• Memory: {mem_str}"
    )

def check_status():
    svc = subprocess.run(["systemctl", "is-active", SERVICE_NAME], capture_output=True, text=True).stdout.strip()
    modem_ok = os.path.exists(MODEM_DEVICE)
    inbox_dir = os.path.join(SPOOL_DIR, "inbox")
    error_dir = os.path.join(SPOOL_DIR, "error")
    inbox_cnt = len(os.listdir(inbox_dir)) if os.path.exists(inbox_dir) else 0
    error_cnt = len(os.listdir(error_dir)) if os.path.exists(error_dir) else 0

    state_icon = "✅" if (svc == "active" and modem_ok) else "❌"
    gammu_block = (
        f"{state_icon} gammu-smsd status ({socket.gethostname()})\n"
        f"• Service: {svc}\n"
        f"• Modem ({MODEM_DEVICE}): {'Connected' if modem_ok else 'Missing'}\n"
        f"• Inbox SMS: {inbox_cnt}\n"
        f"• Error Queue: {error_cnt}"
    )

    now_str = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    return f"{gammu_block}\n\n{get_system_status()}\n\n🕒 Time: {now_str}"

def control_gammu(action):
    res = subprocess.run(["systemctl", action, SERVICE_NAME], capture_output=True, text=True)
    state = subprocess.run(["systemctl", "is-active", SERVICE_NAME], capture_output=True, text=True).stdout.strip()
    if res.returncode == 0:
        icon = "🛑" if action == "stop" else "▶️"
        return f"{icon} {SERVICE_NAME} {action} executed.\n• Current state: {state}"
    err = res.stderr.strip() or "Unknown error"
    return f"❌ Failed to {action} {SERVICE_NAME}:\n{err}"

def resend_last_sms():
    inbox_dir = os.path.join(SPOOL_DIR, "inbox")
    if not os.path.isdir(inbox_dir):
        return "❌ Inbox directory not found."

    files = [
        f for f in os.listdir(inbox_dir)
        if os.path.isfile(os.path.join(inbox_dir, f))
    ]
    if not files:
        return "📭 Inbox is empty. No SMS to resend."

    latest_file = max(files, key=lambda f: os.path.getmtime(os.path.join(inbox_dir, f)))
    res = subprocess.run([SMS2TG_SCRIPT, latest_file], capture_output=True, text=True)
    if res.returncode != 0:
        err = res.stderr.strip() or "Unknown error"
        return f"❌ Failed to resend {latest_file}:\n{err}"
    return None

def prompt_reboot_lxc():
    global pending_reboot_ts
    pending_reboot_ts = time.time()
    keyboard = {
        "inline_keyboard": [[
            {"text": "✅ Confirm Reboot", "callback_data": "reboot_confirm"},
            {"text": "❌ Cancel", "callback_data": "reboot_cancel"},
        ]]
    }
    send_msg(
        f"⚠️ Confirm rebooting LXC ({socket.gethostname()})?\n"
        f"This prompt expires in {CONFIRM_TTL} seconds.",
        reply_markup=keyboard,
    )

def execute_reboot_lxc(offset, message_id):
    # Acknowledge update offset on Telegram before rebooting to prevent a reboot loop
    try:
        urllib.request.urlopen(f"{API_URL}/getUpdates?timeout=0&offset={offset}", timeout=5)
    except Exception:
        pass
    if message_id:
        edit_msg(message_id, f"🔄 Rebooting LXC ({socket.gethostname()})...")
    res = subprocess.run(["systemctl", "reboot"], capture_output=True, text=True)
    if res.returncode != 0:
        err = res.stderr.strip() or "Unknown error"
        send_msg(f"❌ Failed to reboot LXC:\n{err}")

def handle_command(text):
    if text in ("/status", "/ping", "/check"):
        send_msg(check_status())
    elif text == "/gammu_stop":
        send_msg(control_gammu("stop"))
    elif text == "/gammu_start":
        send_msg(control_gammu("start"))
    elif text == "/lastsms":
        err_msg = resend_last_sms()
        if err_msg:
            send_msg(err_msg)
    elif text == "/reboot_lxc":
        prompt_reboot_lxc()

def handle_callback(cb, offset):
    global pending_reboot_ts
    cb_id = cb.get("id", "")
    data = cb.get("data", "")
    msg = cb.get("message", {})
    chat_id = str(msg.get("chat", {}).get("id", ""))
    message_id = msg.get("message_id")
    msg_date = msg.get("date", 0)

    if chat_id != ALLOWED_CHAT_ID:
        return

    if msg_date and (time.time() - msg_date > MAX_MSG_AGE):
        answer_callback(cb_id, "Expired")
        return

    if data == "reboot_cancel":
        pending_reboot_ts = 0.0
        answer_callback(cb_id, "Cancelled")
        if message_id:
            edit_msg(message_id, f"❎ Reboot cancelled ({socket.gethostname()}).")
    elif data == "reboot_confirm":
        if time.time() - pending_reboot_ts > CONFIRM_TTL:
            pending_reboot_ts = 0.0
            answer_callback(cb_id, "Expired")
            if message_id:
                edit_msg(message_id, "⌛ Reboot confirmation expired. Run /reboot_lxc again.")
            return
        pending_reboot_ts = 0.0
        answer_callback(cb_id, "Rebooting...")
        execute_reboot_lxc(offset, message_id)

def main():
    register_commands()
    offset = 0
    while True:
        try:
            url = f"{API_URL}/getUpdates?timeout={POLL_TIMEOUT}&offset={offset}"
            req = urllib.request.urlopen(url, timeout=POLL_TIMEOUT + 10)
            updates = json.loads(req.read().decode("utf-8")).get("result", [])

            for upd in updates:
                offset = upd["update_id"] + 1

                if "callback_query" in upd:
                    handle_callback(upd["callback_query"], offset)
                    continue

                msg = upd.get("message", {})
                chat_id = str(msg.get("chat", {}).get("id", ""))
                text = msg.get("text", "").strip()
                msg_date = msg.get("date", 0)

                if chat_id != ALLOWED_CHAT_ID:
                    continue

                if msg_date and (time.time() - msg_date > MAX_MSG_AGE):
                    log_err(f"Ignored stale command ({int(time.time() - msg_date)}s old): {text}")
                    continue

                if text in ALLOWED_COMMANDS:
                    handle_command(text)
        except Exception as e:
            log_err(f"Polling error: {e}")
            time.sleep(RETRY_DELAY)

if __name__ == "__main__":
    if len(sys.argv) > 1 and sys.argv[1] == "--status":
        send_msg(check_status())
    else:
        main()
EOF
chmod +x /usr/local/bin/tg_cmd_bot.py
systemctl restart tg-cmd-bot

```

*Verify Step*

```sh
nano /usr/local/bin/tg_cmd_bot.py
systemctl start tg-cmd-bot
systemctl daemon-reload
systemctl restart tg-cmd-bot
```

### 9\. Create the `tg-cmd-bot.service` `systemd` Unit

```sh
cat <<'EOF' > /etc/systemd/system/tg-cmd-bot.service
[Unit]
Description=Telegram Command Bot for gammu-smsd
After=network-online.target gammu-smsd.service
Wants=network-online.target
OnFailure=tg-alert@%n

[Service]
Type=simple
EnvironmentFile=/etc/sms2tg.env
ExecStart=/usr/local/bin/tg_cmd_bot.py
Restart=always
RestartSec=5
Environment="LANG=C.utf8"
Environment="LC_ALL=C.utf8"

[Install]
WantedBy=multi-user.target
EOF

```

### 

### **10\. Enable, Start & Verify Everything**

Reload `systemd`, enable and start both `gammu-smsd` and `tg-cmd-bot`, and verify their status:

```sh
systemctl daemon-reload
systemctl enable --now gammu-smsd tg-cmd-bot
systemctl status gammu-smsd tg-cmd-bot
/usr/local/bin/tg_cmd_bot.py --status
```

***Verification & Test Commands:***

* ***View logs:*** journalctl \-u gammu-smsd \-u tg-cmd-bot \-f  
* ***Test Telegram bot status query:** Send `/status` to your bot in Telegram.*  
* ***Test failure alert:** `kill -9 $(pgrep -f tg_cmd_bot.py)` (sends `🚨 Service Alert` and auto-restarts in 5s).*  
* ***Manually re-forward latest received SMS:** `/usr/local/bin/sms2tg.sh "$(ls -t /var/spool/gammu/inbox/ | head -n 1)"`*  
* ***Send test outbound SMS:** `gammu-smsd-inject TEXT +85212345678 -text "Test SMS"`*

### 

### **11\. Add a Daily `cron` Job to Clean Up Old SMS Files**

Since `cron.service` is already running in your container, add a daily cron job to delete inbox/sent/error files older than **30 days** (leaving recent SMS available for `/lastsms`):

```sh
cat <<'EOF' > /etc/cron.daily/gammu-cleanup
#!/bin/bash
find /var/spool/gammu/inbox/ -type f -mtime +30 -delete
find /var/spool/gammu/sent/ -type f -mtime +30 -delete
find /var/spool/gammu/error/ -type f -mtime +30 -delete
EOF
chmod +x /etc/cron.daily/gammu-cleanup
```

### **12\. Send status after lxc reboot / started**

Run this to append the boot trigger to your existing `/etc/cron.d/tg-status` file (since `cron.service` is already running and requires zero extra memory overhead). Waiting 60 seconds ensures the network interface, `gammu-smsd`, and the USB modem have finished initializing before sending the report.

```sh
cat <<'EOF' >> /etc/cron.d/tg-status
@reboot root sleep 60 && /usr/local/bin/tg_cmd_bot.py --status
EOF
```

### **13\. Install beszel for monitoring (Optional)**

System monitor on uptime / diskspace  / processes

```sh
http://10.15.10.10:8090/add new client
```

### **14\. Remove unnecessary package (Optional)**

```sh
systemctl disable --now postfix nftables 2>/dev/null
apt-get purge -y postfix postfix-* nftables
apt-get autoremove --purge -ysystemctl daemon-reload
```

### **15\. Update command comment (Optional)**

Telegram’s `/` autocomplete menu in the chat UI is stored on Telegram’s servers via the **`setMyCommands`** Bot API method (or `@BotFather`), rather than read from `ALLOWED_COMMANDS` in your script. Run this on your LXC to register the updated command list with Telegram right away:

```sh
set -a && source /etc/sms2tg.env && set +a
curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/setMyCommands" \
  -H "Content-Type: application/json" \
  -d '{
    "commands": [
      {"command": "status", "description": "Check gammu-smsd & system status"},
      {"command": "lastsms", "description": "Resend the latest received SMS"},
      {"command": "gammu_stop", "description": "Stop gammu-smsd service"},
      {"command": "gammu_start", "description": "Start gammu-smsd service"},
      {"command": "reboot_lxc", "description": "Reboot LXC container (with confirmation)"}
    ]
  }'

```

