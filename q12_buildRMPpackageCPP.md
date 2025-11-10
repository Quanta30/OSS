Perfect 💪 — this is your **12th OSS Practical**, a continuation of the previous one — but this time you’ll **create an RPM package for a C/C++ project** (instead of Java).

You’ll show that you can:
✅ Pull or write a simple **C/C++ FOSS project**
✅ Add a small feature or fix a bug
✅ Package the project as an **RPM**
✅ Demonstrate how to build, install, verify, and remove it
✅ Finally, **compare RPM and Debian packaging** in your answer sheet

Below is a **complete, exam-ready setup**:

* 🧠 Step-by-step explanation
* 🐚 Working build commands and SPEC file
* 📘 Markdown file for your report submission

---

# 🧩 PART 1 — OVERVIEW

We’ll use a simple **C program** (multi-module) that prints a message and adds two numbers — representing a minimal FOSS project.

You’ll:

1. Write source code (2 files)
2. Compile it
3. Package it as RPM
4. Install and test

---

# 🧱 PART 2 — Example Project: `calcutils` (C Project)

### 🧾 Folder structure:

```
calcutils/
├── main.c
├── add.c
├── add.h
└── Makefile
```

---

### 🧮 Step 1 — Source Files

#### File: `add.h`

```c
#ifndef ADD_H
#define ADD_H

int add(int a, int b);

#endif
```

#### File: `add.c`

```c
#include "add.h"

int add(int a, int b) {
    return a + b;
}
```

#### File: `main.c`

```c
#include <stdio.h>
#include "add.h"

int main() {
    int a = 5, b = 10;
    printf("calcutils: Simple C utility for addition\n");
    printf("Result: %d + %d = %d\n", a, b, add(a, b));
    return 0;
}
```

#### File: `Makefile`

```makefile
CC = gcc
CFLAGS = -Wall

all: calcutils

calcutils: main.o add.o
	$(CC) $(CFLAGS) -o calcutils main.o add.o

clean:
	rm -f *.o calcutils
```

---

### 🛠 Step 2 — Compile and Test Locally

```bash
gcc -c add.c
gcc -c main.c
gcc -o calcutils main.o add.o
./calcutils
```

Output:

```
calcutils: Simple C utility for addition
Result: 5 + 10 = 15
```

✅ Now the source works — let’s package it.

---

# 🧩 PART 3 — Setup RPM Build Environment

On Fedora/CentOS/RHEL:

```bash
sudo dnf install rpm-build rpmdevtools gcc make -y
rpmdev-setuptree
```

This creates the build directories:

```
~/rpmbuild/
├── BUILD
├── RPMS
├── SOURCES
├── SPECS
└── SRPMS
```

---

### Step 3.1 — Create a source archive

```bash
tar czvf calcutils-1.0.tar.gz calcutils/
mv calcutils-1.0.tar.gz ~/rpmbuild/SOURCES/
```

---

### Step 3.2 — Create SPEC file

Create:
`nano ~/rpmbuild/SPECS/calcutils.spec`

Paste this 👇

---

## **calcutils.spec**

```spec
Name:           calcutils
Version:        1.0
Release:        1%{?dist}
Summary:        Simple calculator utility in C (Addition demo)
License:        GPL
URL:            https://github.com/example/calcutils
Source0:        calcutils-1.0.tar.gz
BuildRequires:  gcc, make
Requires:       glibc

%description
A simple FOSS demo program written in C that demonstrates multi-module
compilation and packaging using the RPM build system.

%prep
%setup -q

%build
make

%install
mkdir -p %{buildroot}/usr/local/bin
cp calcutils %{buildroot}/usr/local/bin/calcutils

%files
/usr/local/bin/calcutils

%changelog
* Mon Nov 10 2025 Student <student@example.com> - 1.0-1
- Initial RPM build for C project calcutils
```

---

# 🧩 PART 4 — Build the RPM Package

```bash
cd ~/rpmbuild/SPECS
rpmbuild -ba calcutils.spec
```

✅ Output example:

```
Wrote: /home/user/rpmbuild/RPMS/x86_64/calcutils-1.0-1.x86_64.rpm
```

---

# 🧩 PART 5 — Install, Test, and Remove

### Install:

```bash
sudo rpm -ivh ~/rpmbuild/RPMS/x86_64/calcutils-1.0-1.x86_64.rpm
```

### Verify:

```bash
rpm -qi calcutils
```

### Run:

```bash
calcutils
```

Output:

```
calcutils: Simple C utility for addition
Result: 5 + 10 = 15
```

### Uninstall:

```bash
sudo rpm -e calcutils
```

---

# 🧾 PART 6 — Markdown Report (`rpm_cpp_demo.md`)

---

````markdown
# 🧩 Demonstration: RPM Packaging of a C/C++ Project

## 🎯 Aim
To demonstrate the creation of **RPM packages** for a C project (multi-module) by building, packaging, and testing it on a suitable Linux distribution, and comparing RPM with Debian packaging.

---

## 🧰 Tools Used
- **Fedora / CentOS / RHEL**
- **GCC, Make**
- **rpm-build, rpmdevtools**

---

## ⚙️ Steps Performed

### 1️⃣ Create Multi-Module C Project
**Files:**
- `main.c` → main logic
- `add.c`, `add.h` → math module
- `Makefile` → compilation instructions

Compile and run:
```bash
make
./calcutils
````

Output:

```
calcutils: Simple C utility for addition
Result: 5 + 10 = 15
```

---

### 2️⃣ Setup RPM Environment

```bash
sudo dnf install rpm-build rpmdevtools gcc make -y
rpmdev-setuptree
```

Creates:

```
~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
```

---

### 3️⃣ Create Source Archive

```bash
tar czvf calcutils-1.0.tar.gz calcutils/
mv calcutils-1.0.tar.gz ~/rpmbuild/SOURCES/
```

---

### 4️⃣ Write SPEC File

**File:** `~/rpmbuild/SPECS/calcutils.spec`

```spec
Name: calcutils
Version: 1.0
Release: 1%{?dist}
Summary: Simple calculator utility in C
License: GPL
Source0: calcutils-1.0.tar.gz
BuildRequires: gcc, make
Requires: glibc

%prep
%setup -q
%build
make
%install
mkdir -p %{buildroot}/usr/local/bin
cp calcutils %{buildroot}/usr/local/bin/
%files
/usr/local/bin/calcutils
```

---

### 5️⃣ Build RPM

```bash
rpmbuild -ba calcutils.spec
```

✅ Output:

```
Wrote: /home/user/rpmbuild/RPMS/x86_64/calcutils-1.0-1.x86_64.rpm
```

---

### 6️⃣ Install and Test

```bash
sudo rpm -ivh ~/rpmbuild/RPMS/x86_64/calcutils-1.0-1.x86_64.rpm
calcutils
```

Output:

```
calcutils: Simple C utility for addition
Result: 5 + 10 = 15
```

Uninstall:

```bash
sudo rpm -e calcutils
```

---

## 🧠 Observations

| Step             | Command                                       | Purpose |
| ---------------- | --------------------------------------------- | ------- |
| rpmdev-setuptree | Creates packaging directory structure         |         |
| rpmbuild -ba     | Builds both source and binary RPMs            |         |
| rpm -ivh         | Installs RPM                                  |         |
| rpm -e           | Uninstalls RPM                                |         |
| rpm -qi          | Displays metadata (version, license, summary) |         |

---

## ⚖️ Comparison: RPM vs Debian Packaging

| Feature            | **RPM (Red Hat, Fedora)**             | **DEB (Debian, Ubuntu)**                 |
| ------------------ | ------------------------------------- | ---------------------------------------- |
| File Extension     | `.rpm`                                | `.deb`                                   |
| Build Tool         | `rpmbuild`                            | `dpkg-deb`, `debuild`                    |
| Metadata File      | `.spec` file                          | `control` file                           |
| Dependency Manager | `dnf` / `yum`                         | `apt`                                    |
| Script Sections    | `%pre`, `%post`, `%install`, `%files` | `preinst`, `postinst`, `prerm`, `postrm` |
| Common Distro      | Fedora, CentOS, RHEL                  | Debian, Ubuntu, Mint                     |
| Repository Format  | YUM/DNF repo                          | APT repo                                 |
| Complexity         | Higher                                | Simpler                                  |
| Performance        | Fast, stable                          | Easy for beginners                       |

✅ **Summary:**
RPM is used for enterprise-grade packaging on Red Hat-based distros, while `.deb` is preferred for Ubuntu/Debian for simplicity.

---

## ✅ Conclusion

This experiment demonstrates how to build and install an **RPM package** for a modular C application.
RPM ensures reliable software installation, automatic dependency resolution, and consistent version management.
While RPM is widely used in Red Hat ecosystems, Debian packaging offers simpler syntax and is more user-friendly for Ubuntu developers.

---

## 📚 References

* [Fedora RPM Packaging Guide](https://docs.fedoraproject.org/en-US/packaging-guidelines/)
* [RPM.org Documentation](https://rpm.org/documentation.html)
* [GNU Make Manual](https://www.gnu.org/software/make/manual/make.html)
* [Debian Maintainers Guide](https://www.debian.org/doc/manuals/maint-guide/)

```

---

# 🧠 Viva / Oral Exam Quick Recap

| Question | Answer |
|-----------|---------|
| What is RPM? | Red Hat Package Manager for distributing software. |
| What is a SPEC file? | Build configuration file that defines package details and installation steps. |
| Command to build RPM? | `rpmbuild -ba <spec-file>` |
| Command to install RPM? | `sudo rpm -ivh <package>.rpm` |
| Directory created by `rpmdev-setuptree`? | `~/rpmbuild/` |
| Compare `.deb` vs `.rpm`? | `.deb` for Debian/Ubuntu, `.rpm` for Fedora/Red Hat. |
| What’s in `%install` section? | Steps to copy compiled files into buildroot. |
| How to remove an RPM? | `sudo rpm -e <package>` |

---

Would you like me to add a **second module** (like subtraction or multiplication) in this same project — so you can show “multi-module packaging” in the report (more impressive for examiner)?
```
