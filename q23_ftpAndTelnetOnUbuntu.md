Perfect ⚙️ — this is your **23rd OSS practical**, and it’s based on **network services configuration** in **Ubuntu** — specifically **FTP (File Transfer Protocol)** and **Telnet (Remote Terminal Access)**.

You’ll **install, configure, and demonstrate** both services, make a **public folder available via FTP**, and understand their working and configuration files.

Below you’ll find:
✅ Commands
✅ Configuration steps
✅ File names
✅ Automation script
✅ Theory and viva prep
✅ Markdown report

---

# 🧩 PRACTICAL AIM

✅ Configure and demonstrate the use of **FTP** and **Telnet** on Ubuntu.
✅ Show important configuration files and commands.
✅ Make a **Public folder accessible to all users via FTP**.
✅ Demonstrate Telnet connection to the local/remote system.

---

# 🧠 THEORY

## 🧩 FTP (File Transfer Protocol)

* FTP is a **client-server protocol** used to transfer files between computers over a network.
* It runs on **TCP ports 20 (data)** and **21 (control)**.
* FTP supports **anonymous** or **authenticated** access.

### Common FTP Commands:

```
ftp <hostname>
ls
cd
get <file>
put <file>
bye
```

---

## 🧩 Telnet (Telecommunication Network)

* Telnet is a **protocol for remote login** to a command-line interface on another system.
* It uses **TCP port 23**.
* Used for remote system administration, though replaced by SSH for secure use.

### Telnet Commands:

```
telnet <hostname> <port>
help
quit
```

---

# ⚙️ PART 1 — FTP CONFIGURATION (on Ubuntu)

We’ll use **vsftpd** (Very Secure FTP Daemon) — the default FTP server on Ubuntu.

---

## 🧰 Step 1: Install FTP Server

```bash
sudo apt update
sudo apt install vsftpd -y
```

---

## 🧾 Step 2: Configuration File

The main configuration file:

```
/etc/vsftpd.conf
```

---

## ⚙️ Step 3: Edit Configuration File

Open:

```bash
sudo nano /etc/vsftpd.conf
```

Make sure the following lines are set/uncommented:

```ini
listen=YES
anonymous_enable=YES
local_enable=YES
write_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
chroot_local_user=YES
```

Save and exit `Ctrl+O`, `Enter`, `Ctrl+X`.

---

## 📂 Step 4: Create Public Directory for FTP Access

```bash
sudo mkdir -p /srv/ftp/Pub
sudo chmod 777 /srv/ftp/Pub
sudo systemctl restart vsftpd
```

Now the **`Pub`** folder is readable/writable to everyone.

---

## 🧪 Step 5: Verify FTP Service

Check status:

```bash
sudo systemctl status vsftpd
```

Test locally:

```bash
ftp localhost
```

Anonymous login:

```
Name: anonymous
Password: (press Enter)
ftp> cd Pub
ftp> put test.txt
ftp> get test.txt
ftp> bye
```

---

## 🔐 Step 6: Open Port (if needed)

```bash
sudo ufw allow 20/tcp
sudo ufw allow 21/tcp
sudo ufw reload
```

---

# ⚙️ PART 2 — TELNET CONFIGURATION (on Ubuntu)

Telnet allows command-line access from a remote machine.

---

## 🧰 Step 1: Install Telnet Client and Server

```bash
sudo apt update
sudo apt install telnetd inetutils-telnet -y
```

---

## 🧾 Step 2: Check Telnet Service

```bash
sudo systemctl status inetd
```

If it’s not running:

```bash
sudo systemctl start inetd
sudo systemctl enable inetd
```

---

## ⚙️ Step 3: Connect Locally

Open a terminal and type:

```bash
telnet localhost
```

You’ll see:

```
Trying 127.0.0.1...
Connected to localhost.
Ubuntu login:
```

Login using your system username and password.
Type `exit` to close the session.

---

## 🧠 Step 4: Remote Access (Optional)

If you have another system on the same LAN:

```bash
telnet <IP_of_remote_system>
```

---

## 🔒 Step 5: Enable Firewall Rules (if required)

```bash
sudo ufw allow 23/tcp
sudo ufw reload
```

---

# 🧩 AUTOMATION SCRIPT — `ftp_telnet_setup.sh`

```bash
#!/bin/bash
# -----------------------------------------------------------
# FTP and Telnet Configuration Script for Ubuntu
# -----------------------------------------------------------

set -e
echo "🚀 Installing FTP and Telnet servers..."

sudo apt update
sudo apt install vsftpd telnetd inetutils-telnet -y

# Configure FTP
echo "📂 Setting up FTP (vsftpd)..."
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.backup

sudo bash -c 'cat > /etc/vsftpd.conf <<EOF
listen=YES
anonymous_enable=YES
local_enable=YES
write_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
chroot_local_user=YES
EOF'

sudo mkdir -p /srv/ftp/Pub
sudo chmod 777 /srv/ftp/Pub
sudo systemctl restart vsftpd
sudo systemctl enable vsftpd

echo "✅ FTP setup complete. Folder /srv/ftp/Pub is publicly accessible."

# Configure Telnet
echo "💻 Setting up Telnet..."
sudo systemctl restart inetd || true
sudo systemctl enable inetd || true
sudo ufw allow 20/tcp
sudo ufw allow 21/tcp
sudo ufw allow 23/tcp
sudo ufw reload

echo "✅ Telnet service running. Try: telnet localhost"
```

---

### Run It:

```bash
chmod +x ftp_telnet_setup.sh
sudo ./ftp_telnet_setup.sh
```

---

# 🧩 VERIFY DEMONSTRATION

| Test              | Command                        | Expected Output     |
| ----------------- | ------------------------------ | ------------------- |
| FTP Status        | `sudo systemctl status vsftpd` | Active (running)    |
| Connect via FTP   | `ftp localhost`                | Login success       |
| Upload File       | `put file.txt`                 | Transfer complete   |
| Telnet Connection | `telnet localhost`             | Ubuntu login prompt |
| Logout            | `exit`                         | Connection closed   |

---

# 📚 IMPORTANT CONFIGURATION FILES

| Service  | File               | Purpose                           |
| -------- | ------------------ | --------------------------------- |
| FTP      | `/etc/vsftpd.conf` | Main configuration for FTP server |
| Telnet   | `/etc/inetd.conf`  | Defines Telnet service daemon     |
| Firewall | `/etc/ufw/`        | Firewall configuration rules      |

---

# 🧠 WORKING THEORY SUMMARY

### 🔹 FTP Working:

1. Client connects to server using port 21 (control)
2. Authenticates (anonymous or user)
3. Transfers files via port 20 (data connection)
4. Supports commands like `ls`, `get`, `put`
5. Allows public or restricted directory access

### 🔹 Telnet Working:

1. Client connects to remote host via port 23
2. Provides a text-based terminal session
3. Allows remote system management
4. Lacks encryption (use SSH in real systems)

---

# ⚖️ FTP vs TELNET

| Feature            | **FTP**               | **Telnet**                |
| ------------------ | --------------------- | ------------------------- |
| Purpose            | File transfer         | Remote command-line login |
| Port               | 20, 21                | 23                        |
| Protocol           | TCP                   | TCP                       |
| Authentication     | Username/Password     | Username/Password         |
| Encryption         | None                  | None                      |
| Replacement        | SFTP                  | SSH                       |
| Configuration File | `/etc/vsftpd.conf`    | `/etc/inetd.conf`         |
| Demonstration      | Upload/download files | Remote terminal access    |

---

# 📘 MARKDOWN REPORT FILE — `ftp_telnet_demo.md`

````markdown
# 🧩 Demonstration: FTP and Telnet Configuration on Ubuntu

## 🎯 Aim
To configure and demonstrate the use of **FTP** and **Telnet** services on Ubuntu, and make a public folder available for access to all.

---

## 🧠 Tools Used
- Ubuntu (Server or Desktop)
- vsftpd (FTP Server)
- telnetd (Telnet Server)
- ufw (Firewall)

---

## ⚙️ Steps Performed

### 1️⃣ FTP Configuration
```bash
sudo apt install vsftpd -y
sudo nano /etc/vsftpd.conf
````

Enabled the following settings:

```
listen=YES
anonymous_enable=YES
local_enable=YES
write_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
chroot_local_user=YES
```

Created public folder:

```bash
sudo mkdir -p /srv/ftp/Pub
sudo chmod 777 /srv/ftp/Pub
sudo systemctl restart vsftpd
```

Verified access:

```bash
ftp localhost
Name: anonymous
ftp> cd Pub
ftp> put test.txt
ftp> get test.txt
ftp> bye
```

---

### 2️⃣ Telnet Configuration

```bash
sudo apt install telnetd inetutils-telnet -y
sudo systemctl restart inetd
```

Connected:

```bash
telnet localhost
```

Logged in using system credentials.

---

### 3️⃣ Public Folder Access

The **/srv/ftp/Pub** directory is publicly available via FTP (read/write for all users).

---

## 🧩 Important Files

| File               | Description          |
| ------------------ | -------------------- |
| `/etc/vsftpd.conf` | FTP configuration    |
| `/etc/inetd.conf`  | Telnet configuration |
| `/srv/ftp/Pub`     | Public FTP directory |

---

## ⚖️ Comparison: FTP vs Telnet

| Feature        | **FTP**           | **Telnet**               |
| -------------- | ----------------- | ------------------------ |
| Purpose        | File transfer     | Remote command execution |
| Port           | 20, 21            | 23                       |
| Authentication | Username/password | Username/password        |
| Encryption     | None (plaintext)  | None (plaintext)         |
| Config File    | /etc/vsftpd.conf  | /etc/inetd.conf          |

---

## ✅ Conclusion

Both **FTP** and **Telnet** are classic TCP/IP services for file transfer and remote access.

* FTP allows uploading and downloading files.
* Telnet provides terminal access for system management.

Although insecure compared to modern alternatives (SFTP/SSH), they are excellent for demonstrating **basic client-server communication** and **network service configuration** in Linux.

---

## 📚 References

* [Ubuntu Official Docs – vsftpd](https://help.ubuntu.com/lts/serverguide/ftp-server.html)
* [Telnet Manual Page](https://linux.die.net/man/1/telnet)
* [RFC 959 – FTP Specification](https://www.rfc-editor.org/rfc/rfc959)
* [RFC 854 – Telnet Protocol](https://www.rfc-editor.org/rfc/rfc854)

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What is FTP? | File Transfer Protocol for transferring files between client and server. |
| What is Telnet? | A remote login protocol allowing command-line access. |
| Which ports do they use? | FTP – 20/21; Telnet – 23 |
| Config file for FTP? | `/etc/vsftpd.conf` |
| Config file for Telnet? | `/etc/inetd.conf` |
| How to test FTP locally? | `ftp localhost` |
| How to test Telnet locally? | `telnet localhost` |
| What folder is publicly accessible? | `/srv/ftp/Pub` |
| Are these protocols secure? | No (plaintext) — use SSH/SFTP in production. |

---

Would you like me to include a **network diagram (in Markdown or PNG)** showing how **FTP and Telnet clients connect to the Ubuntu server (with ports and folder access)** for your practical record?
```
