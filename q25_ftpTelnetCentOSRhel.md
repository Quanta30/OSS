Excellent 👏 — this is your **25th OSS practical**, which is the **CentOS/RPM-based OS** version of your earlier Ubuntu FTP & Telnet setup.

Here you’ll demonstrate the **installation, configuration, and working** of both **FTP (File Transfer Protocol)** and **Telnet (Remote Terminal Access)** services on a **CentOS** or **RHEL-based system** — either in a **VM** or **Docker container**.

You’ll also make a **“Pub” folder** available for all users via FTP and record the **important configuration file names** on your answer sheet.

---

# 🧩 PRACTICAL AIM

✅ Configure and demonstrate the use of **FTP** and **Telnet** on a CentOS/RHEL-based OS.
✅ Show **important configuration files** and commands.
✅ Create a **publicly accessible FTP folder (Pub)**.
✅ Demonstrate Telnet login and service operation.

---

# 🧠 THEORY

### 🔹 FTP (File Transfer Protocol)

* Used for transferring files between client and server.
* Uses **port 21 (control)** and **port 20 (data)**.
* Can allow **anonymous** or **authenticated** access.
* Server software: `vsftpd` (Very Secure FTP Daemon).

### 🔹 Telnet

* Used for **remote command-line access** to another system.
* Uses **port 23 (TCP)**.
* Provides plaintext login (unsecured).
* Replaced by SSH in secure setups but still used for demonstration.

---

# ⚙️ PART 1 — FTP CONFIGURATION (CentOS / RHEL)

We’ll use `vsftpd` as the FTP server.

---

## 🧰 Step 1: Install FTP Server

```bash
sudo yum install vsftpd -y
```

---

## 🧾 Step 2: Start and Enable the Service

```bash
sudo systemctl enable vsftpd
sudo systemctl start vsftpd
sudo systemctl status vsftpd
```

---

## ⚙️ Step 3: Edit Configuration File

**File:** `/etc/vsftpd/vsftpd.conf`

Open it:

```bash
sudo nano /etc/vsftpd/vsftpd.conf
```

Make sure these lines exist or are uncommented:

```ini
listen=YES
anonymous_enable=YES
local_enable=YES
write_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
chroot_local_user=YES
```

Save & close (`Ctrl+O`, `Enter`, `Ctrl+X`).

---

## 🧱 Step 4: Create “Pub” Folder for Public Access

```bash
sudo mkdir -p /var/ftp/Pub
sudo chmod 777 /var/ftp/Pub
sudo chown ftp:ftp /var/ftp/Pub
```

---

## 🔥 Step 5: Restart FTP Service

```bash
sudo systemctl restart vsftpd
```

---

## 🧪 Step 6: Allow Firewall Ports

```bash
sudo firewall-cmd --permanent --add-port=21/tcp
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload
```

---

## 🧩 Step 7: Test FTP Access

### On same system:

```bash
ftp localhost
```

Login as anonymous:

```
Name: anonymous
Password: (press Enter)
ftp> cd Pub
ftp> put test.txt
ftp> get test.txt
ftp> bye
```

✅ You have successfully uploaded and downloaded a file.

---

## 📁 Important Files for FTP

| File                      | Description                                     |
| ------------------------- | ----------------------------------------------- |
| `/etc/vsftpd/vsftpd.conf` | Main FTP configuration                          |
| `/var/ftp/Pub`            | Public folder shared via FTP                    |
| `/etc/selinux/config`     | (Optional) Disable SELinux if permission issues |
| `/var/log/vsftpd.log`     | FTP logs                                        |

---

# ⚙️ PART 2 — TELNET CONFIGURATION (CentOS / RHEL)

Telnet allows users to log into the system remotely using text commands.

---

## 🧰 Step 1: Install Telnet Packages

```bash
sudo yum install telnet telnet-server xinetd -y
```

---

## 🧾 Step 2: Enable and Start Services

```bash
sudo systemctl enable xinetd
sudo systemctl start xinetd
sudo systemctl enable telnet.socket
sudo systemctl start telnet.socket
```

---

## ⚙️ Step 3: Verify Telnet Service

Check if listening on port 23:

```bash
sudo ss -tuln | grep 23
```

---

## 🧱 Step 4: Allow Firewall Port 23

```bash
sudo firewall-cmd --permanent --add-port=23/tcp
sudo firewall-cmd --reload
```

---

## 🧪 Step 5: Test Telnet Access

From local machine:

```bash
telnet localhost
```

You should see:

```
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
CentOS login:
```

Login with your system username and password.
Exit session:

```bash
exit
```

---

# ⚙️ OPTIONAL: Access from Remote Machine (Same LAN)

```bash
telnet <SERVER_IP>
```

---

## 🧩 Step 6: Enable SELinux / Disable (If Connection Denied)

If Telnet or FTP access fails due to SELinux, temporarily disable it:

```bash
sudo setenforce 0
```

Permanent disable:
Edit `/etc/selinux/config`

```
SELINUX=disabled
```

Then reboot.

---

# 🧾 AUTOMATION SCRIPT — `ftp_telnet_centos.sh`

```bash
#!/bin/bash
# -----------------------------------------------------------
# FTP and Telnet Configuration Script (CentOS/RHEL)
# -----------------------------------------------------------

set -e
echo "🚀 Setting up FTP and Telnet on CentOS..."

# Install FTP and Telnet
sudo yum install vsftpd telnet telnet-server xinetd -y

# Configure FTP
sudo systemctl enable vsftpd
sudo systemctl start vsftpd

sudo cp /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.backup

sudo bash -c 'cat > /etc/vsftpd/vsftpd.conf <<EOF
listen=YES
anonymous_enable=YES
local_enable=YES
write_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
chroot_local_user=YES
EOF'

sudo mkdir -p /var/ftp/Pub
sudo chmod 777 /var/ftp/Pub
sudo chown ftp:ftp /var/ftp/Pub

sudo systemctl restart vsftpd

# Configure Telnet
sudo systemctl enable xinetd
sudo systemctl start xinetd
sudo systemctl enable telnet.socket
sudo systemctl start telnet.socket

# Open firewall ports
sudo firewall-cmd --permanent --add-port=21/tcp
sudo firewall-cmd --permanent --add-port=23/tcp
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload

echo "✅ FTP and Telnet setup complete!"
echo "📂 FTP folder available: /var/ftp/Pub"
echo "💻 Test Telnet using: telnet localhost"
```

---

# 🧩 VERIFICATION TABLE

| Test                  | Command                          | Expected Result   |
| --------------------- | -------------------------------- | ----------------- |
| Check FTP status      | `systemctl status vsftpd`        | Active (running)  |
| Access FTP            | `ftp localhost`                  | Login prompt      |
| Upload file           | `put file.txt`                   | Transfer complete |
| Telnet service status | `systemctl status telnet.socket` | Active (running)  |
| Connect via Telnet    | `telnet localhost`               | Login prompt      |

---

# 🧱 IMPORTANT FILES (for Answer Sheet)

| Service  | Configuration File                | Purpose                      |
| -------- | --------------------------------- | ---------------------------- |
| FTP      | `/etc/vsftpd/vsftpd.conf`         | FTP server configuration     |
| FTP      | `/var/ftp/Pub`                    | Public directory             |
| Telnet   | `/etc/xinetd.d/telnet`            | Telnet service configuration |
| SELinux  | `/etc/selinux/config`             | Security control file        |
| Firewall | `/etc/firewalld/zones/public.xml` | Port rules                   |

---

# 📘 MARKDOWN REPORT (`ftp_telnet_centos_demo.md`)

````markdown
# 🧩 Demonstration: FTP and Telnet Configuration on CentOS (RPM-based OS)

## 🎯 Aim
To configure and demonstrate the use of **FTP** and **Telnet** on a CentOS (or RHEL) system, and make a public folder accessible to all.

---

## 🧰 Tools Used
- CentOS / RHEL VM or Container  
- Packages: `vsftpd`, `telnet`, `telnet-server`, `xinetd`  
- FirewallD (enabled)

---

## ⚙️ FTP Configuration

1. **Install FTP Server**
   ```bash
   sudo yum install vsftpd -y
````

2. **Enable and Start Service**

   ```bash
   sudo systemctl enable vsftpd
   sudo systemctl start vsftpd
   ```

3. **Edit Configuration File**

   ```bash
   sudo nano /etc/vsftpd/vsftpd.conf
   ```

   Enable:

   ```
   listen=YES
   anonymous_enable=YES
   local_enable=YES
   write_enable=YES
   anon_upload_enable=YES
   anon_mkdir_write_enable=YES
   chroot_local_user=YES
   ```

4. **Create Public Folder**

   ```bash
   sudo mkdir -p /var/ftp/Pub
   sudo chmod 777 /var/ftp/Pub
   sudo chown ftp:ftp /var/ftp/Pub
   ```

5. **Restart and Test**

   ```bash
   sudo systemctl restart vsftpd
   ftp localhost
   ```

   Login as `anonymous`, upload and download a file.

---

## ⚙️ Telnet Configuration

1. **Install Packages**

   ```bash
   sudo yum install telnet telnet-server xinetd -y
   ```

2. **Start Services**

   ```bash
   sudo systemctl enable xinetd
   sudo systemctl start xinetd
   sudo systemctl enable telnet.socket
   sudo systemctl start telnet.socket
   ```

3. **Open Firewall Ports**

   ```bash
   sudo firewall-cmd --permanent --add-port=23/tcp
   sudo firewall-cmd --reload
   ```

4. **Test Connection**

   ```bash
   telnet localhost
   ```

---

## 📚 Important Files

| File                      | Description                     |
| ------------------------- | ------------------------------- |
| `/etc/vsftpd/vsftpd.conf` | FTP main configuration          |
| `/var/ftp/Pub`            | Public folder accessible by all |
| `/etc/xinetd.d/telnet`    | Telnet service configuration    |
| `/etc/selinux/config`     | SELinux control file            |

---

## 🧩 Verification

| Action            | Command            | Output                  |
| ----------------- | ------------------ | ----------------------- |
| FTP connection    | `ftp localhost`    | Login success           |
| Upload test       | `put test.txt`     | Transfer complete       |
| Telnet connection | `telnet localhost` | Login prompt            |
| Public folder     | `/var/ftp/Pub`     | Accessible to all users |

---

## ✅ Conclusion

FTP allows secure file sharing between clients and the CentOS server.
Telnet enables remote login and management of the server from a terminal.
The `/var/ftp/Pub` directory was successfully shared for public access.

---

## 📚 References

* [RHEL FTP Server Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/)
* [vsftpd Documentation](https://security.appspot.com/vsftpd.html)
* [Telnet Service Configuration](https://linux.die.net/man/8/xinetd)

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What is FTP? | File Transfer Protocol – for file sharing. |
| Which ports does FTP use? | Ports 20 and 21. |
| What is Telnet used for? | Remote terminal login over network. |
| Which port does Telnet use? | Port 23 (TCP). |
| FTP configuration file? | `/etc/vsftpd/vsftpd.conf` |
| Telnet configuration file? | `/etc/xinetd.d/telnet` |
| Public FTP folder path? | `/var/ftp/Pub` |
| Firewall command to open FTP? | `firewall-cmd --permanent --add-service=ftp` |
| Is Telnet secure? | No, it sends credentials in plaintext. |
| Secure alternative to Telnet? | SSH (Secure Shell). |

---

Would you like me to include a **diagram (Markdown or PNG)** showing the **CentOS FTP + Telnet Server and LAN clients** interaction (ports, public folder access, Telnet connection flow)? It looks great in your record or viva notes.
```
