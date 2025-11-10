Excellent ⚙️ — this is your **24th OSS practical**, which demonstrates two key UNIX/Linux network services:

* **NIS (Network Information Service)** → for centralized **user authentication and account management** across a LAN.
* **NFS (Network File System)** → for **sharing files and directories** between systems on a network.

You’ll configure both on Ubuntu (server and clients), create **users, groups**, share a directory using NFS, and demonstrate NIS authentication from client machines.

---

# 🧩 PRACTICAL AIM

✅ Configure and demonstrate **NIS** and **NFS** on Ubuntu (LAN-connected systems).
✅ Create **5 users and 2 groups** and demonstrate access across clients.
✅ Show **important configuration files and commands**.

---

# 🧠 THEORY

## 🔹 NIS (Network Information Service)

* Developed by Sun Microsystems (formerly “Yellow Pages”).
* Provides **centralized management of user accounts, passwords, and groups**.
* Clients use NIS to authenticate users from a **central NIS server**.
* Service name: `ypserv` (server) and `ypbind` (client).

✅ **Purpose:** Manage users across multiple systems in a LAN using one database.

---

## 🔹 NFS (Network File System)

* Allows directories on one machine (server) to be **mounted and accessed** on another system (client).
* Provides **file sharing** between systems in a LAN.
* Uses ports **2049 (TCP/UDP)**.

✅ **Purpose:** Share files/directories across systems seamlessly.

---

# ⚙️ NETWORK SETUP (Example)

| Role           | Hostname  | IP Address     |
| -------------- | --------- | -------------- |
| NIS/NFS Server | `server1` | `192.168.1.10` |
| Client 1       | `client1` | `192.168.1.11` |
| Client 2       | `client2` | `192.168.1.12` |

All systems must be connected in LAN and able to ping each other.

---

# 🧩 PART 1 — NIS CONFIGURATION

## 🧰 Step 1: Install Packages on Server

```bash
sudo apt update
sudo apt install nis -y
```

---

## 🧾 Step 2: Set NIS Domain Name

```bash
sudo ypdomainname mynisdomain
```

To make it permanent, add it to `/etc/defaultdomain`:

```bash
echo "mynisdomain" | sudo tee /etc/defaultdomain
```

---

## ⚙️ Step 3: Configure NIS Server

Edit file:

```bash
sudo nano /etc/ypserv.securenets
```

Allow local and LAN clients:

```
255.0.0.0      127.0.0.0
255.255.255.0  192.168.1.0
```

Edit NIS default file:

```bash
sudo nano /etc/default/nis
```

Ensure:

```
NISSERVER=master
NISCLIENT=false
```

---

## 🧱 Step 4: Create Users and Groups

```bash
sudo groupadd projectA
sudo groupadd projectB

# Create users and assign to groups
sudo useradd -m -g projectA user1
sudo useradd -m -g projectA user2
sudo useradd -m -g projectB user3
sudo useradd -m -g projectB user4
sudo useradd -m -g projectB user5

# Set passwords
echo "user1:password1" | sudo chpasswd
echo "user2:password2" | sudo chpasswd
echo "user3:password3" | sudo chpasswd
echo "user4:password4" | sudo chpasswd
echo "user5:password5" | sudo chpasswd
```

---

## ⚙️ Step 5: Build the NIS Database

```bash
sudo /usr/lib/yp/ypinit -m
```

When prompted for domain name → `mynisdomain`
It will create NIS maps in `/var/yp/mynisdomain/`

---

## 🧩 Step 6: Start NIS Service

```bash
sudo systemctl enable nis
sudo systemctl start nis
```

---

## 🧪 Step 7: Verify on Server

```bash
ypcat passwd
ypcat group
```

---

## ⚙️ Step 8: Configure NIS Client (on `client1`, `client2`)

Install packages:

```bash
sudo apt install nis -y
```

Set domain:

```bash
sudo ypdomainname mynisdomain
echo "mynisdomain" | sudo tee /etc/defaultdomain
```

Edit `/etc/yp.conf`:

```bash
sudo nano /etc/yp.conf
```

Add:

```
domain mynisdomain server 192.168.1.10
```

Edit `/etc/nsswitch.conf` and modify:

```
passwd: files nis
group: files nis
shadow: files nis
```

Restart NIS:

```bash
sudo systemctl restart nis
```

---

## 🧪 Step 9: Test Login on Client

Try switching user to NIS account:

```bash
su - user1
```

If successful → NIS is working (user verified by NIS server).

---

# 🧩 PART 2 — NFS CONFIGURATION

## 🧰 Step 1: Install NFS Packages on Server

```bash
sudo apt install nfs-kernel-server -y
```

---

## 🧱 Step 2: Create Shared Directory

```bash
sudo mkdir -p /srv/nfs/shared
sudo chmod -R 777 /srv/nfs/shared
echo "Welcome to shared NFS directory" | sudo tee /srv/nfs/shared/readme.txt
```

---

## ⚙️ Step 3: Configure NFS Exports

Edit `/etc/exports`:

```bash
sudo nano /etc/exports
```

Add:

```
/srv/nfs/shared 192.168.1.0/24(rw,sync,no_root_squash)
```

Apply changes:

```bash
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

---

## ⚙️ Step 4: On Client Machine (client1 or client2)

Install NFS utilities:

```bash
sudo apt install nfs-common -y
```

Create mount point:

```bash
sudo mkdir -p /mnt/shared
```

Mount the shared directory:

```bash
sudo mount 192.168.1.10:/srv/nfs/shared /mnt/shared
```

Verify:

```bash
ls /mnt/shared
cat /mnt/shared/readme.txt
```

---

## ⚙️ Step 5: Automount via `/etc/fstab` (Optional)

Add entry in `/etc/fstab`:

```
192.168.1.10:/srv/nfs/shared /mnt/shared nfs defaults 0 0
```

Now the directory mounts automatically at boot.

---

# 📚 IMPORTANT CONFIGURATION FILES

| Service    | Configuration File       | Description                           |
| ---------- | ------------------------ | ------------------------------------- |
| NIS Server | `/etc/ypserv.securenets` | Defines allowed networks              |
| NIS Server | `/etc/default/nis`       | Defines NIS mode (server/client)      |
| NIS Client | `/etc/yp.conf`           | Defines NIS domain and server         |
| NIS Client | `/etc/nsswitch.conf`     | Defines lookup order for passwd/group |
| NFS Server | `/etc/exports`           | Defines directories shared via NFS    |
| NFS Client | `/etc/fstab`             | Defines auto-mount points             |

---

# 🧠 WORKING CONCEPT

### 🔹 NIS Working:

* Server maintains central databases: `/var/yp/`
* Clients query the server for user/group data using RPC.
* Authentication is centralized.

### 🔹 NFS Working:

* Server exports directories.
* Clients mount them locally.
* Any file modification is reflected on all connected clients.

---

# 🧩 AUTOMATION SCRIPT — `nis_nfs_setup.sh`

```bash
#!/bin/bash
# -----------------------------------------------------------
# NIS and NFS Setup Script for Ubuntu
# -----------------------------------------------------------

set -e

echo "🚀 Installing NIS and NFS..."

sudo apt update
sudo apt install nis nfs-kernel-server -y

# Set NIS domain
echo "mynisdomain" | sudo tee /etc/defaultdomain
sudo ypdomainname mynisdomain

# Configure NIS
sudo bash -c 'cat > /etc/default/nis <<EOF
NISSERVER=master
NISCLIENT=false
EOF'

# Create users and groups
sudo groupadd projectA
sudo groupadd projectB
for i in {1..5}; do
  sudo useradd -m user$i
  echo "user$i:pass$i" | sudo chpasswd
done

sudo usermod -aG projectA user1
sudo usermod -aG projectA user2
sudo usermod -aG projectB user3
sudo usermod -aG projectB user4
sudo usermod -aG projectB user5

sudo /usr/lib/yp/ypinit -m
sudo systemctl restart nis

# Configure NFS
sudo mkdir -p /srv/nfs/shared
sudo chmod 777 /srv/nfs/shared
echo "/srv/nfs/shared 192.168.1.0/24(rw,sync,no_root_squash)" | sudo tee /etc/exports
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server

echo "✅ NIS and NFS setup completed!"
```

---

# 📘 MARKDOWN REPORT (`nis_nfs_demo.md`)

````markdown
# 🧩 Demonstration: NIS and NFS Configuration on Ubuntu

## 🎯 Aim
To configure and demonstrate **NIS (Network Information Service)** and **NFS (Network File System)** on Ubuntu in a LAN environment.

---

## 🧰 Tools Used
- Ubuntu (Server + Clients)
- Packages: `nis`, `nfs-kernel-server`, `nfs-common`
- LAN Connection

---

## ⚙️ NIS Configuration (Server)
```bash
sudo apt install nis -y
sudo ypdomainname mynisdomain
echo "mynisdomain" | sudo tee /etc/defaultdomain
sudo nano /etc/default/nis
# NISSERVER=master
sudo /usr/lib/yp/ypinit -m
sudo systemctl restart nis
````

Created users and groups:

```bash
groupadd projectA
groupadd projectB
useradd -m -g projectA user1
useradd -m -g projectA user2
useradd -m -g projectB user3
useradd -m -g projectB user4
useradd -m -g projectB user5
```

---

## ⚙️ NIS Configuration (Client)

```bash
sudo apt install nis -y
sudo ypdomainname mynisdomain
echo "mynisdomain" | sudo tee /etc/defaultdomain
sudo nano /etc/yp.conf
# domain mynisdomain server 192.168.1.10
sudo nano /etc/nsswitch.conf
# passwd: files nis
# group: files nis
sudo systemctl restart nis
```

---

## ⚙️ NFS Configuration (Server)

```bash
sudo apt install nfs-kernel-server -y
sudo mkdir -p /srv/nfs/shared
sudo chmod 777 /srv/nfs/shared
echo "/srv/nfs/shared 192.168.1.0/24(rw,sync,no_root_squash)" | sudo tee /etc/exports
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

---

## ⚙️ NFS Configuration (Client)

```bash
sudo apt install nfs-common -y
sudo mkdir -p /mnt/shared
sudo mount 192.168.1.10:/srv/nfs/shared /mnt/shared
ls /mnt/shared
```

---

## 📚 Important Configuration Files

| File                 | Description                 |
| -------------------- | --------------------------- |
| `/etc/yp.conf`       | NIS client configuration    |
| `/etc/nsswitch.conf` | System authentication order |
| `/etc/default/nis`   | NIS mode setup              |
| `/etc/exports`       | NFS directory export list   |

---

## 🧩 Verification

* Logged in as NIS user on client: `su - user1`
* Mounted shared NFS directory: `ls /mnt/shared`
* Read and write tested successfully.

---

## ✅ Conclusion

NIS provides **centralized user authentication** across multiple systems, while NFS provides **shared directory access**.
Together, they simplify **network-based user and file management** in a LAN environment.

---

## 📚 References

* [Ubuntu NIS Documentation](https://help.ubuntu.com/community/SettingUpNISHowTo)
* [Ubuntu NFS Guide](https://help.ubuntu.com/community/SettingUpNFSHowTo)
* [man ypserv](https://linux.die.net/man/8/ypserv)
* [man exports](https://linux.die.net/man/5/exports)

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What is NIS? | Network Information Service – centralized user management. |
| What is NFS? | Network File System – share directories between systems. |
| Ports used? | NIS: 111 (RPC), NFS: 2049 (TCP/UDP). |
| NIS server config file? | `/etc/default/nis`, `/etc/ypserv.securenets` |
| NIS client config file? | `/etc/yp.conf`, `/etc/nsswitch.conf` |
| NFS config file? | `/etc/exports` |
| How many users created? | 5 users in 2 groups. |
| How to verify NIS? | `ypcat passwd`, `su - user1` on client. |
| How to verify NFS? | Mount shared directory and list files. |
| Why use NIS+NFS together? | For centralized login and shared data access. |

---

Would you like me to include a **LAN architecture diagram (Markdown or PNG)** showing how **NIS Server + NFS Server → Client machines authenticate and access shared directories**? It’s ideal for your lab record diagram page.
```
