Perfect 💪 — this is your **13th OSS practical**, focused on **creating Debian (.deb) packages** using a **multi-module Python project**.

You’ll demonstrate that you can:
✅ Take or build a small open-source Python project (multi-module)
✅ Add a feature or fix a bug
✅ Create a **Debian package (.deb)** from it
✅ Install, verify, and remove it on a Debian/Ubuntu system
✅ Finally, **compare Debian packaging vs RPM packaging** on your answer sheet

Let’s go through this step-by-step — with **real commands**, a **working Python example**, and a **ready-to-submit Markdown file**.

---

# 🧩 PART 1 — Overview

**Goal:** Package a simple Python FOSS project into a `.deb` installer.

**We’ll use a sample multi-module Python project:**

```
mypkg/
├── setup.py
├── mypkg/
│   ├── __init__.py
│   ├── add.py
│   └── main.py
└── README.md
```

---

# 🧱 PART 2 — Create the Python Project

### 1️⃣ Project Files

#### File: `mypkg/add.py`

```python
def add(a, b):
    """Add two numbers."""
    return a + b
```

#### File: `mypkg/main.py`

```python
from mypkg.add import add

def main():
    print("Simple Python package for addition")
    print(f"5 + 10 = {add(5, 10)}")

if __name__ == "__main__":
    main()
```

#### File: `mypkg/__init__.py`

```python
# makes this folder a Python package
```

#### File: `README.md`

```markdown
# mypkg

Simple multi-module Python package demo for Debian packaging.
```

#### File: `setup.py`

```python
from setuptools import setup, find_packages

setup(
    name="mypkg",
    version="1.0",
    description="A simple Python package for addition (Debian packaging demo)",
    author="Student",
    author_email="student@example.com",
    packages=find_packages(),
    entry_points={
        "console_scripts": ["mypkg=mypkg.main:main"]
    },
    python_requires=">=3.6",
)
```

---

# 🧩 PART 3 — Test the Project

Install locally:

```bash
pip install .
mypkg
```

Output:

```
Simple Python package for addition
5 + 10 = 15
```

✅ Works fine → now we’ll **create a Debian (.deb)** package.

---

# 🧩 PART 4 — Setup Debian Packaging Environment

On **Ubuntu/Debian**:

```bash
sudo apt update
sudo apt install build-essential devscripts debhelper python3-all dh-python fakeroot -y
```

---

# 🧩 PART 5 — Create Debian Packaging Files

Run inside your project root (`mypkg/`):

```bash
cd mypkg
dh_make --createorig -s -y -p mypkg_1.0
```

✅ This generates a new folder: `debian/`

You’ll see:

```
debian/
├── changelog
├── compat
├── control
├── copyright
├── rules
└── source/
```

---

# 🧩 PART 6 — Edit `debian/control`

Open file:

```bash
nano debian/control
```

Replace with 👇

```
Source: mypkg
Section: python
Priority: optional
Maintainer: Student <student@example.com>
Build-Depends: debhelper-compat (= 12), python3-all, dh-python
Standards-Version: 4.5.0
Homepage: https://github.com/example/mypkg

Package: mypkg
Architecture: all
Depends: ${misc:Depends}, ${python3:Depends}
Description: Simple Python package demo for Debian packaging
 This package demonstrates Debian packaging using Python project.
 It performs addition of two numbers as an example.
```

---

# 🧩 PART 7 — Edit `debian/rules`

```bash
#!/usr/bin/make -f

%:
	dh $@ --with python3
```

Then make it executable:

```bash
chmod +x debian/rules
```

---

# 🧩 PART 8 — Update Changelog

```bash
dch --create -v 1.0-1 --package mypkg
```

Example entry:

```
mypkg (1.0-1) unstable; urgency=medium

  * Initial release - Debian packaging demo.

 -- Student <student@example.com>  Sun, 10 Nov 2025 10:00:00 +0530
```

---

# 🧩 PART 9 — Build the Debian Package

```bash
debuild -us -uc
```

✅ If successful, `.deb` files will be created **one directory above your project**:

```
../mypkg_1.0-1_all.deb
```

---

# 🧩 PART 10 — Install and Verify

### Install:

```bash
sudo dpkg -i ../mypkg_1.0-1_all.deb
```

### Run:

```bash
mypkg
```

Output:

```
Simple Python package for addition
5 + 10 = 15
```

### Verify:

```bash
dpkg -l | grep mypkg
```

### Uninstall:

```bash
sudo apt remove mypkg
```

---

# 🧾 PART 11 — Markdown File: `debian_packaging_demo.md`

---

```markdown
# 🧩 Demonstration: Debian Packaging of a Python Project

## 🎯 Aim
To demonstrate the creation of **Debian (.deb)** packages for a multi-module Python project, install and verify the package, and compare Debian and RPM packaging.

---

## 🧰 Tools Used
- **Ubuntu/Debian OS**
- **Python 3 & setuptools**
- **build-essential, devscripts, dh-python**
- **dpkg, fakeroot**

---

## ⚙️ Steps Performed

### 1️⃣ Created Python Project (Multi-module)
**Files:**
```

mypkg/
├── setup.py
├── mypkg/
│   ├── **init**.py
│   ├── add.py
│   └── main.py
└── README.md

````

### 2️⃣ Tested Locally
```bash
pip install .
mypkg
````

Output:

```
Simple Python package for addition
5 + 10 = 15
```

---

### 3️⃣ Setup Debian Packaging Environment

```bash
sudo apt install build-essential devscripts debhelper python3-all dh-python -y
```

---

### 4️⃣ Initialized Debian Package Structure

```bash
dh_make --createorig -s -y -p mypkg_1.0
```

---

### 5️⃣ Edited Control File

**debian/control**

```
Package: mypkg
Architecture: all
Depends: ${python3:Depends}, ${misc:Depends}
Description: Simple Python package for addition
 Demonstrates Debian packaging using a Python multi-module project.
```

---

### 6️⃣ Build Debian Package

```bash
debuild -us -uc
```

✅ Output:

```
dpkg-deb: building package 'mypkg' in '../mypkg_1.0-1_all.deb'
```

---

### 7️⃣ Install & Verify

```bash
sudo dpkg -i ../mypkg_1.0-1_all.deb
mypkg
```

Output:

```
Simple Python package for addition
5 + 10 = 15
```

Remove:

```bash
sudo apt remove mypkg
```

---

## 🧠 Observations

| Step      | Tool                              | Purpose |
| --------- | --------------------------------- | ------- |
| `dh_make` | Creates Debian package structure  |         |
| `debuild` | Builds .deb package               |         |
| `dpkg -i` | Installs package                  |         |
| `dpkg -r` | Removes package                   |         |
| `control` | Defines metadata and dependencies |         |
| `rules`   | Defines build steps               |         |

---

## ⚖️ Comparison: RPM vs Debian Packaging

| Feature            | **RPM (Red Hat/Fedora)**    | **Debian (.deb)**                        |
| ------------------ | --------------------------- | ---------------------------------------- |
| Extension          | `.rpm`                      | `.deb`                                   |
| Packaging Tool     | `rpmbuild`                  | `debuild` / `dpkg-deb`                   |
| Config File        | `.spec` file                | `control` file                           |
| Dependency Manager | `yum` / `dnf`               | `apt`                                    |
| Install Command    | `rpm -ivh`                  | `dpkg -i`                                |
| Script Hooks       | `%pre`, `%post`, `%install` | `preinst`, `postinst`, `prerm`, `postrm` |
| Repository         | YUM/DNF repo                | APT repo                                 |
| Distros            | RHEL, CentOS, Fedora        | Debian, Ubuntu, Mint                     |
| Ease of Packaging  | Slightly complex            | Simpler and automated                    |
| Build Utility      | `rpmbuild`                  | `debuild`, `dh_make`                     |

✅ **Summary:**

* **RPM**: Powerful, enterprise-grade (Red Hat ecosystems)
* **Debian**: Easier, user-friendly (Ubuntu/Debian systems)

---

## ✅ Conclusion

This experiment demonstrates the process of creating and installing a Debian (.deb) package for a multi-module Python application.
Debian packaging provides a straightforward build structure (`control`, `rules`, `changelog`) and integrates smoothly with APT for dependency handling.
Compared to RPM, Debian packaging is simpler but less customizable at low-level build stages.

---

## 📚 References

* [Debian Maintainer’s Guide](https://www.debian.org/doc/manuals/maint-guide/)
* [dh_make Manual](https://manpages.debian.org/dh_make)
* [Fedora RPM Packaging Guide](https://docs.fedoraproject.org/en-US/packaging-guidelines/)
* [Python Packaging Guide](https://packaging.python.org/)

```

---

# 🧠 Viva Quick Recap

| Question | Answer |
|-----------|---------|
| What is a `.deb` package? | A Debian software package format used by Ubuntu and Debian. |
| Tool to build .deb packages? | `debuild`, `dpkg-deb`, `dh_make` |
| Metadata file for Debian packages? | `debian/control` |
| Command to install .deb file? | `sudo dpkg -i package.deb` |
| Compare `.deb` and `.rpm` | `.deb` = Debian/Ubuntu, `.rpm` = Fedora/Red Hat |
| Role of `dh_make` | Creates Debian packaging structure |
| What section defines dependencies? | The `Depends:` field in `debian/control` |
| Which directory holds deb packaging files? | `/DEBIAN` inside the package |

---

Would you like me to add a **second module** (like `multiply.py`) to show *multi-module packaging* more clearly — so you can demonstrate a “feature addition” in this practical?
```
