Perfect ✅ — this is your **14th OSS practical**, and it’s the **final packaging task** — focused on creating a **Debian (.deb) package** for a **C/C++ or Java project** (multi-module), similar to your previous experiments.

You’ll demonstrate that you can:
✅ Take or modify a **FOSS project** in **C/C++ or Java**
✅ Add a feature or fix a bug
✅ Build and package it into a `.deb` file
✅ Install, verify, and remove it on Debian/Ubuntu
✅ **Compare Debian vs RPM packaging** in your answer sheet

Below, I’ll give you the full **step-by-step procedure**, **commands**, and **ready Markdown report** — all tailored for your practical file submission.

---

# 🧩 PART 1 — Overview

We’ll create a **C project** (you can easily adapt this to Java).
It’s a simple, multi-module example to demonstrate the Debian packaging process.

---

# 🧱 PART 2 — Multi-Module C Project

Let’s name it **calcplus** — a small program performing addition and subtraction.

### 📁 Folder structure

```
calcplus/
├── main.c
├── add.c
├── sub.c
├── add.h
├── sub.h
└── Makefile
```

---

### 🧮 Step 1 — Source Code

#### File: `add.h`

```c
#ifndef ADD_H
#define ADD_H

int add(int a, int b);

#endif
```

#### File: `sub.h`

```c
#ifndef SUB_H
#define SUB_H

int sub(int a, int b);

#endif
```

#### File: `add.c`

```c
#include "add.h"

int add(int a, int b) {
    return a + b;
}
```

#### File: `sub.c`

```c
#include "sub.h"

int sub(int a, int b) {
    return a - b;
}
```

#### File: `main.c`

```c
#include <stdio.h>
#include "add.h"
#include "sub.h"

int main() {
    int a = 15, b = 7;
    printf("calcplus: Simple math program in C\n");
    printf("Addition: %d + %d = %d\n", a, b, add(a, b));
    printf("Subtraction: %d - %d = %d\n", a, b, sub(a, b));
    return 0;
}
```

#### File: `Makefile`

```makefile
CC = gcc
CFLAGS = -Wall

all: calcplus

calcplus: main.o add.o sub.o
	$(CC) $(CFLAGS) -o calcplus main.o add.o sub.o

clean:
	rm -f *.o calcplus
```

---

### 🧰 Step 2 — Build and Test Locally

```bash
gcc -c add.c
gcc -c sub.c
gcc -c main.c
gcc -o calcplus main.o add.o sub.o
./calcplus
```

✅ Output:

```
calcplus: Simple math program in C
Addition: 15 + 7 = 22
Subtraction: 15 - 7 = 8
```

Now we’ll package it for Debian (.deb).

---

# 🧩 PART 3 — Setup Debian Packaging Environment

On **Ubuntu/Debian**:

```bash
sudo apt update
sudo apt install build-essential debhelper devscripts dh-make fakeroot -y
```

---

# 🧩 PART 4 — Create Debian Packaging Structure

1. Move your project to a versioned folder:

   ```bash
   mkdir ~/calcplus-1.0
   cp -r calcplus/* ~/calcplus-1.0/
   cd ~/calcplus-1.0
   ```

2. Create a `.tar.gz` source archive:

   ```bash
   tar czvf calcplus_1.0.orig.tar.gz calcplus-1.0
   ```

3. Run `dh_make`:

   ```bash
   dh_make -s -y -p calcplus_1.0
   ```

This creates a new folder: `debian/`

---

# 🧩 PART 5 — Configure Debian Control Files

### 🧾 Edit `debian/control`

```bash
nano debian/control
```

Replace with:

```
Source: calcplus
Section: utils
Priority: optional
Maintainer: Student <student@example.com>
Build-Depends: debhelper (>= 11), gcc, make
Standards-Version: 4.5.0
Homepage: https://github.com/example/calcplus

Package: calcplus
Architecture: any
Depends: ${misc:Depends}
Description: Simple multi-module calculator in C
 A small open source C project that performs addition and subtraction.
 Used to demonstrate Debian packaging (.deb creation).
```

---

### 🧾 Edit `debian/rules`

```bash
#!/usr/bin/make -f

%:
	dh $@
```

Make it executable:

```bash
chmod +x debian/rules
```

---

### 🧾 Edit `debian/changelog`

Create or update with:

```bash
dch --create -v 1.0-1 --package calcplus
```

Add entry:

```
calcplus (1.0-1) unstable; urgency=medium

  * Initial release - Debian packaging demo.

 -- Student <student@example.com>  Mon, 10 Nov 2025 12:00:00 +0530
```

---

# 🧩 PART 6 — Build the Debian Package

From the project root:

```bash
debuild -us -uc
```

✅ Output example:

```
dpkg-deb: building package 'calcplus' in '../calcplus_1.0-1_amd64.deb'
```

---

# 🧩 PART 7 — Install and Test

Install:

```bash
sudo dpkg -i ../calcplus_1.0-1_amd64.deb
```

Run:

```bash
calcplus
```

Output:

```
calcplus: Simple math program in C
Addition: 15 + 7 = 22
Subtraction: 15 - 7 = 8
```

Uninstall:

```bash
sudo apt remove calcplus
```

---

# 🧩 PART 8 — Markdown File: `debian_cpp_demo.md`

---

```markdown
# 🧩 Demonstration: Debian Packaging of a C/C++ Project

## 🎯 Aim
To demonstrate the creation of a **Debian (.deb)** package for a multi-module C project, test installation, and compare Debian and RPM packaging systems.

---

## 🧰 Tools Used
- **Ubuntu/Debian OS**
- **GCC, Make**
- **dh_make, debhelper, devscripts**

---

## ⚙️ Steps Performed

### 1️⃣ Project Structure
```

calcplus/
├── main.c
├── add.c
├── sub.c
├── add.h
├── sub.h
└── Makefile

````

---

### 2️⃣ Compilation and Test
```bash
make
./calcplus
````

✅ Output:

```
calcplus: Simple math program in C
Addition: 15 + 7 = 22
Subtraction: 15 - 7 = 8
```

---

### 3️⃣ Debian Packaging Steps

**Install tools:**

```bash
sudo apt install build-essential debhelper devscripts dh-make fakeroot -y
```

**Initialize Debian package:**

```bash
dh_make -s -y -p calcplus_1.0
```

**Edit Control File:**

```text
Package: calcplus
Architecture: any
Depends: ${misc:Depends}
Description: Simple calculator utility for Debian packaging demo
```

---

### 4️⃣ Build Debian Package

```bash
debuild -us -uc
```

✅ Output:

```
dpkg-deb: building package 'calcplus' in '../calcplus_1.0-1_amd64.deb'
```

---

### 5️⃣ Install and Verify

```bash
sudo dpkg -i ../calcplus_1.0-1_amd64.deb
calcplus
```

✅ Output:

```
calcplus: Simple math program in C
Addition: 15 + 7 = 22
Subtraction: 15 - 7 = 8
```

Remove:

```bash
sudo apt remove calcplus
```

---

## 🧠 Observations

| Step        | Command                            | Description |
| ----------- | ---------------------------------- | ----------- |
| `dh_make`   | Initialize Debian package template |             |
| `debuild`   | Build the .deb package             |             |
| `dpkg -i`   | Install Debian package             |             |
| `dpkg -r`   | Remove package                     |             |
| `control`   | Defines metadata and dependencies  |             |
| `rules`     | Build automation for package       |             |
| `changelog` | Maintainer and version log         |             |

---

## ⚖️ Comparison: RPM vs Debian Packaging

| Feature            | **RPM (Red Hat/Fedora)** | **Debian (.deb)**             |
| ------------------ | ------------------------ | ----------------------------- |
| File Extension     | `.rpm`                   | `.deb`                        |
| Build Tool         | `rpmbuild`               | `debuild`, `dh_make`          |
| Config File        | `.spec`                  | `control`                     |
| Dependency Manager | `dnf`, `yum`             | `apt`                         |
| Install Command    | `rpm -ivh`               | `dpkg -i`                     |
| Script Hooks       | `%pre`, `%post`          | `preinst`, `postinst`         |
| Distros            | RHEL, CentOS, Fedora     | Debian, Ubuntu                |
| Repository         | YUM/DNF                  | APT                           |
| Learning Curve     | Steeper                  | Easier                        |
| Automation         | Manual                   | Semi-automated with debhelper |

✅ **Conclusion:**
RPM is more enterprise-oriented and granular, while Debian packaging is simpler, automated, and ideal for developers. Both ensure reliable installation, dependency management, and version control.

---

## ✅ Conclusion

This practical demonstrates packaging a multi-module C project into a **Debian (.deb)** package, its installation, and verification.
Debian packaging is structured, clean, and integrates seamlessly with the APT ecosystem. Compared to RPM, it’s simpler but equally powerful for open-source project distribution.

---

## 📚 References

* [Debian Packaging Guide](https://www.debian.org/doc/manuals/maint-guide/)
* [dh_make Manual](https://manpages.debian.org/dh_make)
* [Fedora Packaging Guidelines](https://docs.fedoraproject.org/en-US/packaging-guidelines/)
* [GNU Make Documentation](https://www.gnu.org/software/make/)

```

---

# 🧠 Viva-Ready Quick Recap

| Question | Answer |
|-----------|---------|
| What is a Debian package? | `.deb` — format used by Debian and Ubuntu to install software. |
| Tools used to build? | `dh_make`, `debuild`, `dpkg-deb` |
| Metadata file? | `debian/control` |
| Installation command? | `sudo dpkg -i package.deb` |
| Uninstall command? | `sudo apt remove package-name` |
| RPM vs Debian difference? | RPM for Red Hat/Fedora, DEB for Debian/Ubuntu |
| What is in `rules` file? | Instructions for building the package |
| What is in `changelog`? | Version history and maintainer information |

---

Would you like me to make a **Java version** of this same Debian packaging example (using a `.jar` project instead of `.c` files) — so you can choose either version depending on your OS during the practical?
```
