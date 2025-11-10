Excellent ⚙️ — this practical is an advanced one and usually appears in **Operating Systems / Open Source Software lab** exams.

The task is to:
✅ Download the Linux kernel source code (from [kernel.org](https://www.kernel.org))
✅ Modify it by adding a **custom print statement** (like `"Hello from custom kernel!"`)
✅ Compile the kernel
✅ Boot or run it (locally or inside a VM)
✅ Verify that your custom print message appears during boot

We’ll also include:

* A **bash script** to automate the setup and build
* Explanation of each step
* Required tools
* How to demonstrate the result (even if not rebooting into it)

---

# 🧩 PRACTICAL AIM

**Aim:**
To download, modify, and compile the Linux kernel source code by adding a custom print statement, and demonstrate the change after compilation.

---

# 🧠 THEORY

### 🔹 What is the Linux kernel?

The **kernel** is the core component of Linux responsible for:

* Managing hardware (CPU, memory, I/O devices)
* Process scheduling
* Memory management
* System calls and device drivers

---

### 🔹 Why compile your own kernel?

* To learn kernel internals
* To enable/disable features
* To customize boot messages or debug
* To develop kernel modules or drivers

---

### 🔹 Kernel version source location

Official site: [https://www.kernel.org/](https://www.kernel.org/)
Example version used here: **Linux 6.6 LTS**

---

# ⚙️ PART 1 — REQUIRED TOOLS

Install the necessary packages (on Ubuntu/Debian-based system):

```bash
sudo apt update
sudo apt install -y build-essential libncurses-dev bison flex libssl-dev libelf-dev wget tar bc
```

Optional (for virtualization):

```bash
sudo apt install -y qemu-system-x86 grub2
```

---

# ⚙️ PART 2 — BASH SCRIPT TO AUTOMATE EVERYTHING

Save this as **`build_kernel_demo.sh`** and make it executable.

```bash
#!/bin/bash
# -------------------------------------------------------
# Build and Modify Linux Kernel Demonstration Script
# Author: OSS Practical Demo
# -------------------------------------------------------

set -e

# Version selection
KERNEL_VERSION="6.6.1"
KERNEL_DIR="linux-$KERNEL_VERSION"

echo "🚀 Starting Kernel Build Demonstration..."
echo "Kernel version: $KERNEL_VERSION"

# Step 1: Install required packages
echo "📦 Installing dependencies..."
sudo apt update -y
sudo apt install -y build-essential libncurses-dev bison flex libssl-dev libelf-dev bc wget tar

# Step 2: Download kernel source
if [ ! -d "$KERNEL_DIR" ]; then
  echo "⬇️  Downloading Linux kernel source..."
  wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-$KERNEL_VERSION.tar.xz
  tar -xf linux-$KERNEL_VERSION.tar.xz
fi

cd $KERNEL_DIR

# Step 3: Modify the kernel source
echo "🛠️  Adding custom print statement..."
TARGET_FILE="init/main.c"
SEARCH_LINE="printk(KERN_INFO \"Linux version\""
CUSTOM_LINE="printk(KERN_INFO \"Hello from custom kernel build by OSS Lab!\\n\");"

if ! grep -q "Hello from custom kernel" $TARGET_FILE; then
  sudo sed -i "/$SEARCH_LINE/a \ \ $CUSTOM_LINE" $TARGET_FILE
else
  echo "✅ Custom print already present."
fi

# Step 4: Configure the kernel
echo "⚙️  Configuring kernel (using current config)..."
cp /boot/config-$(uname -r) .config
yes "" | make oldconfig

# Step 5: Compile the kernel (this may take time)
echo "🔨 Compiling kernel..."
make -j$(nproc)

# Step 6: Compile and install modules
echo "📦 Installing modules..."
sudo make modules_install

# Step 7: Install the kernel
echo "💾 Installing new kernel..."
sudo make install

echo "✅ Kernel compiled and installed successfully!"
echo "You can now reboot into the new kernel to see your print message."
echo ""
echo "To verify: reboot and run 'dmesg | grep Hello'"
```

---

# ⚙️ PART 3 — RUN THE SCRIPT

```bash
chmod +x build_kernel_demo.sh
./build_kernel_demo.sh
```

💡 **Estimated build time:**
~20–30 minutes depending on system specs (use a VM or lab machine).

---

# ⚙️ PART 4 — VERIFY CUSTOM PRINT MESSAGE

After reboot:

1. Select the new kernel from **GRUB boot menu** (it will appear as the latest kernel).
2. Login and check boot messages:

   ```bash
   dmesg | grep Hello
   ```

   or

   ```bash
   journalctl -k | grep Hello
   ```

✅ You should see:

```
[    0.000000] Hello from custom kernel build by OSS Lab!
```

---

# 🧩 PART 5 — FILES MODIFIED

| File                 | Path                            | Purpose                                   |
| -------------------- | ------------------------------- | ----------------------------------------- |
| `init/main.c`        | Kernel initialization source    | Added print message after “Linux version” |
| `.config`            | Kernel build configuration      | Defines enabled options                   |
| `/boot/vmlinuz-*`    | Installed compiled kernel image | Bootable kernel                           |
| `/boot/System.map-*` | Kernel symbol table             | For debugging                             |

---

# 🧩 OPTIONAL — TEST KERNEL IN QEMU (NO REBOOT NEEDED)

To run your custom kernel in a virtual machine (sandbox test):

```bash
sudo apt install -y qemu-system-x86
qemu-system-x86_64 -kernel arch/x86/boot/bzImage -append "console=ttyS0" -nographic
```

You’ll see kernel boot logs directly in the terminal:

```
Hello from custom kernel build by OSS Lab!
...
Kernel panic - not syncing: No init found.
```

✅ That’s enough proof your modified kernel message appeared.

---

# 🧠 WHY MODIFY `init/main.c`?

`init/main.c` runs during the **kernel initialization** process and contains `start_kernel()` — the entry point of the kernel.
Printing your message here ensures it appears **very early** in the boot log.

---

# ⚙️ PART 6 — CLEANUP (Optional)

```bash
make clean
sudo rm -rf /lib/modules/$(uname -r)/build
```

---

# 📘 MARKDOWN REPORT (`linux_kernel_custom_build.md`)

````markdown
# 🧩 Demonstration: Custom Linux Kernel Compilation

## 🎯 Aim
To download, modify, compile, and demonstrate a custom Linux kernel by adding a print statement.

---

## 🧠 Theory
The Linux kernel is the core of the OS responsible for resource management and device control.
Building your own kernel helps understand system internals and customization.

---

## ⚙️ Tools Required
| Tool | Purpose |
|------|----------|
| `gcc`, `make` | Compilation |
| `ncurses-dev` | Menu-based config |
| `libssl-dev` | Encryption support |
| `libelf-dev` | ELF binary linking |
| `wget`, `tar` | Download & extract source |
| `bc` | Math operations in config |

---

## 🧩 Procedure
1. Download source code from [kernel.org](https://www.kernel.org/)
   ```bash
   wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.6.1.tar.xz
   tar -xf linux-6.6.1.tar.xz
````

2. Modify `init/main.c`:

   ```c
   printk(KERN_INFO "Hello from custom kernel build by OSS Lab!\n");
   ```
3. Configure:

   ```bash
   cp /boot/config-$(uname -r) .config
   yes "" | make oldconfig
   ```
4. Compile:

   ```bash
   make -j$(nproc)
   sudo make modules_install
   sudo make install
   ```
5. Reboot → select new kernel in GRUB.
6. Verify message:

   ```bash
   dmesg | grep Hello
   ```

---

## 🧩 Output

```
[    0.000000] Hello from custom kernel build by OSS Lab!
```

---

## 🧩 Observation

* The custom message appears during boot.
* Indicates successful modification and build of the kernel.

---

## ⚙️ Files Modified

| File              | Purpose                |
| ----------------- | ---------------------- |
| `init/main.c`     | Added custom print     |
| `.config`         | Kernel configuration   |
| `/boot/vmlinuz-*` | Installed kernel image |

---

## ✅ Conclusion

Successfully downloaded, modified, compiled, and demonstrated a custom Linux kernel with a new print statement during boot.
This demonstrates kernel compilation workflow and the role of `init/main.c` in the initialization process.

---

## 📚 References

* [https://www.kernel.org/](https://www.kernel.org/)
* Linux Kernel Documentation (`Documentation/` directory)
* `make help` and `README` in kernel source

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| Where did you add the print statement? | In `init/main.c`, inside `start_kernel()` function. |
| Why this file? | It executes during kernel initialization, so prints appear during boot. |
| How do you verify kernel version? | `uname -r` |
| How to view boot messages? | `dmesg` or `journalctl -k` |
| How to know your custom kernel is running? | Check version string or custom message. |
| Command to build kernel? | `make -j$(nproc)` |
| Command to install kernel? | `sudo make modules_install && sudo make install` |
| Default kernel install path? | `/boot` |
| What is bzImage? | Compressed bootable kernel image. |
| What’s the role of GRUB? | Bootloader that loads selected kernel into memory. |

---

Would you like me to include a **second version of this script** for **CentOS/RHEL systems** (RPM-based) too — since some labs run those instead of Ubuntu?
```
