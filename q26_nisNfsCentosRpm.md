Excellent ⚙️ — this is your **26th OSS Practical**, and it’s the **CentOS / RHEL version** of your earlier Ubuntu NIS + NFS experiment.

In this one, you’ll **configure and demonstrate both NIS (Network Information Service)** and **NFS (Network File System)** on **CentOS or any RPM-based Linux system** (can be done easily using VMs or Docker containers).

You’ll create **5 users** and **2 groups**, demonstrate user authentication using NIS, and file sharing using NFS — across **LAN-connected Linux systems**.

---

# 🧩 PRACTICAL AIM

✅ Configure and demonstrate the use of **NIS** and **NFS** on CentOS/RHEL-based OS.
✅ Create **5 users** and **2 groups**, and demonstrate **centralized user login and file sharing** across the LAN.
✅ Show **important configuration files** (for answer sheet).

---

# 🧠 THEORY OVERVIEW

## 🔹 NIS (Network Information Service)

* A centralized database service that stores **user accounts, passwords, and groups** for a network.
* Developed by Sun Microsystems (formerly “Yellow Pages”).
* **Purpose:** Centralized authentication — all users log in using one NIS server.
* Uses **ports 111 (RPC)** and other RPC-assigned dynamic ports.
* Server daemon: `ypserv`
* Client daemon: `ypbind`

---

## 🔹 NFS (Network File System)

* Allows a system to **share directories and files** with other systems over a LAN.
* Clients can **mount remote directories** and work as if local.
* Uses **port 2049 (TCP/UDP)**.
* Server package: `nfs-utils`

---

# 🧭 NETWORK TOPOLOGY

| Role         | Hostname         | IP Address     |
| ------------ | ---------------- | -------------- |
| **Server**   | `nis-nfs-server` | `192.168.1.10` |
| **Client 1** | `client1`        | `192.168.1.11` |
| **Client 2** | `client2`        | `192.168.1.12` |

All systems should be on the same subnet and reachable via `ping`.

---

# ⚙️ PART 1 — NIS CONFIGURATION (CENTOS SERVER)

---

## 🧰 Step 1: Install Required Packages

```bash
sudo yum install ypserv ypbind rpcbind -y
```

---

## 🧾 Step 2: Set NIS Domain Name

```bash
sudo domainname mynisdomain
```

To make it persistent:

```bash
echo "mynisdomain" | sudo tee /etc/sysconfig/network
```

---

## ⚙️ Step 3: Configure NIS Server

Edit file:

```bash
sudo nano /etc/ypserv.securenets
```

Allow local and LAN access:

```
255.0.0.0     127.0.0.0
255.255.255.0 192.168.1.0
```

---

## 🧱 Step 4: Create Users and Groups

```bash
# Create groups
sudo groupadd projectA
sudo groupadd projectB

# Create 5 users and assign groups
sudo useradd -m -g projectA user1
sudo useradd -m -g projectA user2
sudo useradd -m -g projectB user3
sudo useradd -m -g projectB user4
sudo useradd -m -g projectB user5

# Set passwords
echo "user1:pass1" | sudo chpasswd
echo "user2:pass2" | sudo chpasswd
echo "user3:pass3" | sudo chpasswd
echo "user4:pass4" | sudo chpasswd
echo "user5:pass5" | sudo chpasswd
```

---

## ⚙️ Step 5: Initialize the NIS Database

```bash
sudo /usr/lib64/yp/ypinit -m
```

When prompted:

* Enter domain name → `mynisdomain`
* Enter server hostname → `nis-nfs-server`

This creates NIS maps under `/var/yp/mynisdomain/`.

---

## 🧩 Step 6: Start and Enable Services

```bash
sudo systemctl enable rpcbind ypserv ypxfrd
sudo systemctl start rpcbind ypserv ypxfrd
```

---

## 🧪 Step 7: Verify NIS Server

```bash
ypcat passwd
ypcat group
```

You should see the list of users and groups.

---

# ⚙️ PART 2 — NIS CLIENT CONFIGURATION

(Perform these steps on both **client1** and **client2**)

---

## 🧰 Step 1: Install Packages

```bash
sudo yum install ypbind rpcbind yp-tools -y
```

---

## ⚙️ Step 2: Set Domain Name

```bash
sudo domainname mynisdomain
echo "mynisdomain" | sudo tee /etc/sysconfig/network
```

---

## 🧾 Step 3: Configure yp.conf

Edit:

```bash
sudo nano /etc/yp.conf
```

Add the NIS domain and server:

```
domain mynisdomain server 192.168.1.10
```

---

## 🧱 Step 4: Configure nsswitch.conf

Edit `/etc/nsswitch.conf`:

```bash
sudo nano /etc/nsswitch.conf
```

Change:

```
passwd:     files nis
shadow:     files nis
group:      files nis
```

---

## ⚙️ Step 5: Start and Enable Services

```bash
sudo systemctl enable rpcbind ypbind
sudo systemctl start rpcbind ypbind
```

---

## 🧪 Step 6: Test Login

```bash
su - user1
```

✅ If successful, NIS is working (user authenticated by NIS server).

---

# ⚙️ PART 3 — NFS CONFIGURATION (SERVER)

Now let’s share a directory for all users across the LAN.

---

## 🧰 Step 1: Install NFS Packages

```bash
sudo yum install nfs-utils -y
```

---

## 🧱 Step 2: Create Shared Folder

```bash
sudo mkdir -p /srv/nfs/shared
sudo chmod 777 /srv/nfs/shared
echo "Welcome to NFS Shared Folder" | sudo tee /srv/nfs/shared/readme.txt
```

---

## ⚙️ Step 3: Edit Exports File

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
```

---

## ⚙️ Step 4: Start and Enable NFS Services

```bash
sudo systemctl enable nfs-server
sudo systemctl start nfs-server
sudo systemctl status nfs-server
```

---

## 🧪 Step 5: Verify Export

```bash
sudo exportfs -v
```

---

# ⚙️ PART 4 — NFS CLIENT CONFIGURATION

On **client1** and **client2**:

---

## 🧰 Step 1: Install NFS Utilities

```bash
sudo yum install nfs-utils -y
```

---

## ⚙️ Step 2: Create Mount Point

```bash
sudo mkdir -p /mnt/shared
```

---

## ⚙️ Step 3: Mount Remote Folder

```bash
sudo mount 192.168.1.10:/srv/nfs/shared /mnt/shared
```

---

## 🧪 Step 4: Verify

```bash
ls /mnt/shared
cat /mnt/shared/readme.txt
```

✅ You’ll see: “Welcome to NFS Shared Folder”

---

## ⚙️ Step 5: Optional — Auto Mount at Boot

Add to `/etc/fstab`:

```
192.168.1.10:/srv/nfs/shared /mnt/shared nfs defaults 0 0
```

---

# 🧾 AUTOMATION SCRIPT — `nis_nfs_centos.sh`

```bash
#!/bin/bash
# -----------------------------------------------------------
# NIS + NFS Server Setup Script for CentOS / RHEL
# -----------------------------------------------------------

set -e
echo "🚀 Installing NIS and NFS services..."

# Install required packages
sudo yum install ypserv ypbind rpcbind nfs-utils -y

# NIS Setup
echo "mynisdomain" | sudo tee /etc/sysconfig/network
sudo domainname mynisdomain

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

sudo /usr/lib64/yp/ypinit -m
sudo systemctl enable rpcbind ypserv ypxfrd
sudo systemctl start rpcbind ypserv ypxfrd

# NFS Setup
sudo mkdir -p /srv/nfs/shared
sudo chmod 777 /srv/nfs/shared
echo "Welcome to shared folder" | sudo tee /srv/nfs/shared/readme.txt
echo "/srv/nfs/shared 192.168.1.0/24(rw,sync,no_root_squash)" | sudo tee /etc/exports
sudo exportfs -ra
sudo systemctl enable nfs-server
sudo systemctl start nfs-server

echo "✅ NIS and NFS configuration completed successfully!"
```

---

# 📚 IMPORTANT CONFIGURATION FILES

| Service    | File                     | Description                  |
| ---------- | ------------------------ | ---------------------------- |
| NIS Server | `/etc/sysconfig/network` | Sets NIS domain              |
| NIS Server | `/etc/ypserv.securenets` | Defines allowed networks     |
| NIS Client | `/etc/yp.conf`           | Specifies domain and server  |
| NIS Client | `/etc/nsswitch.conf`     | Defines authentication order |
| NFS Server | `/etc/exports`           | Defines exported directories |
| NFS Client | `/etc/fstab`             | Defines auto-mounts          |

---

# 🧩 MARKDOWN REPORT (`nis_nfs_centos_demo.md`)

````markdown
# 🧩 Demonstration: NIS and NFS Configuration on CentOS / RHEL

## 🎯 Aim
To configure and demonstrate the use of **NIS** and **NFS** on CentOS, create users and groups, and demonstrate their working over LAN.

---

## 🧰 Tools Used
- CentOS / RHEL (VMs or Containers)
- Packages: `ypserv`, `ypbind`, `nfs-utils`
- LAN Connection (192.168.1.x)

---

## ⚙️ NIS Configuration (Server)
```bash
sudo yum install ypserv ypbind rpcbind -y
sudo domainname mynisdomain
sudo /usr/lib64/yp/ypinit -m
sudo systemctl enable rpcbind ypserv ypxfrd
sudo systemctl start rpcbind ypserv ypxfrd
````

### Users and Groups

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
sudo yum install ypbind rpcbind yp-tools -y
sudo domainname mynisdomain
sudo nano /etc/yp.conf
# domain mynisdomain server 192.168.1.10
sudo nano /etc/nsswitch.conf
# passwd: files nis
# group: files nis
sudo systemctl restart rpcbind ypbind
```

---

## ⚙️ NFS Configuration (Server)

```bash
sudo yum install nfs-utils -y
sudo mkdir -p /srv/nfs/shared
sudo chmod 777 /srv/nfs/shared
echo "/srv/nfs/shared 192.168.1.0/24(rw,sync,no_root_squash)" | sudo tee /etc/exports
sudo exportfs -ra
sudo systemctl enable nfs-server
sudo systemctl start nfs-server
```

---

## ⚙️ NFS Configuration (Client)

```bash
sudo yum install nfs-utils -y
sudo mkdir -p /mnt/shared
sudo mount 192.168.1.10:/srv/nfs/shared /mnt/shared
```

---

## 🧩 Important Files

| File                     | Description              |
| ------------------------ | ------------------------ |
| `/etc/sysconfig/network` | NIS domain name          |
| `/etc/ypserv.securenets` | Allowed clients          |
| `/etc/yp.conf`           | Client NIS configuration |
| `/etc/nsswitch.conf`     | Auth source order        |
| `/etc/exports`           | Shared directories       |
| `/etc/fstab`             | Auto mount for NFS       |

---

## ✅ Verification

* NIS users logged in successfully from client (`su - user1`)
* NFS shared folder `/srv/nfs/shared` mounted on clients (`/mnt/shared`)
* Read/write operations successful

---

## ✅ Conclusion

NIS provides **centralized user authentication** and management across multiple clients, while NFS allows **file sharing** between them.
Together, they enable an efficient **network-based user and resource management** system on CentOS/RHEL.

---

## 📚 References

* [RHEL NIS Configuration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/)
* [NFS Server Setup Docs](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
* [Man Pages: ypserv, exportfs, nfs-utils]

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What is NIS? | Centralized user authentication service for Linux networks. |
| What is NFS? | Network File System for sharing directories over LAN. |
| Which ports are used? | NIS: RPC (111); NFS: 2049 (TCP/UDP). |
| Server config files? | `/etc/ypserv.securenets`, `/etc/exports` |
| Client config files? | `/etc/yp.conf`, `/etc/nsswitch.conf` |
| How many users/groups? | 5 users, 2 groups |
| Shared folder path? | `/srv/nfs/shared` |
| Verify NIS user? | `ypcat passwd` or `su - user1` |
| Verify NFS mount? | `ls /mnt/shared` |
| Why use both? | NIS = Central login; NFS = Shared files between systems. |

---

Would you like me to include a **network diagram (Markdown or PNG)** showing  
🖥️ NIS/NFS Server → 👥 Clients (User Auth + Shared Folder Access)?  
It’ll look great in your practical record and viva sheet.
```
