Excellent ✅ — this **11th OSS practical** is about **creating RPM packages** — a key concept in Linux software management and open-source software distribution.

You’ll show that you can:
✅ Take a FOSS (Java) project or module
✅ Build and package it as an **RPM** (Red Hat / Fedora / CentOS)
✅ Understand the internal structure of an RPM (spec file, build tree)
✅ Compare **RPM packaging** vs **Debian packaging (.deb)**

Let’s go step by step so you can **perform**, **demonstrate**, and **document** this experiment clearly.

---

# 🧩 Part 1 — Background: What is an RPM?

**RPM (Red Hat Package Manager)** is a standard package format used by **Red Hat, Fedora, CentOS, openSUSE** and other RPM-based distributions.
It contains compiled binaries, metadata, dependencies, and scripts that automate installation/removal.

* File extension: `.rpm`
* Managed by tools: `rpm`, `dnf`, `yum`

---

# 🧰 Tools Needed

You can perform this experiment on:

* Fedora / CentOS / RHEL / Rocky Linux (recommended)
* Or Ubuntu/Debian using a container image like `fedora:latest` via Docker

---

# 🧭 Part 2 — Example Project: Simple Java Module

Let’s package a small **Java FOSS project** (you can pick any open-source Java utility, e.g., simple calculator, file reader, or REST API).

Here’s a simple example Java file for packaging demonstration.

**File:** `HelloJoomla.java`

```java
public class HelloJoomla {
    public static void main(String[] args) {
        System.out.println("Hello, Joomla from Java RPM Package!");
    }
}
```

Compile it:

```bash
javac HelloJoomla.java
jar cf HelloJoomla.jar HelloJoomla.class
```

✅ This generates `HelloJoomla.jar` → your binary.

---

# 🧩 Part 3 — Setup RPM Build Environment

```bash
# For Fedora/CentOS/RHEL
sudo dnf install rpm-build rpmdevtools -y

# Create build tree
rpmdev-setuptree

# Directory structure created:
# ~/rpmbuild/
# ├── BUILD
# ├── RPMS
# ├── SOURCES
# ├── SPECS
# └── SRPMS
```

---

# 🧩 Part 4 — Prepare Source and SPEC File

Move your `.jar` source file to SOURCES folder:

```bash
cp HelloJoomla.jar ~/rpmbuild/SOURCES/
```

Now create a SPEC file:

```bash
nano ~/rpmbuild/SPECS/HelloJoomla.spec
```

Paste this content 👇

---

### **HelloJoomla.spec**

```spec
Name:           HelloJoomla
Version:        1.0
Release:        1%{?dist}
Summary:        Simple Java Hello Application packaged as RPM

License:        GPL
URL:            https://github.com/example/HelloJoomla
Source0:        HelloJoomla.jar
BuildArch:      noarch
BuildRequires:  java
Requires:       java

%description
A simple Java demo project packaged as an RPM to demonstrate open-source
software packaging for practical experiments.

%prep
# No source code extraction required

%build
# No compilation needed, jar already built

%install
mkdir -p %{buildroot}/usr/local/HelloJoomla
cp %{SOURCE0} %{buildroot}/usr/local/HelloJoomla/

%files
/usr/local/HelloJoomla/HelloJoomla.jar

%changelog
* Sun Nov 10 2025 Student <student@example.com> - 1.0-1
- Initial RPM build for Java demo project
```

---

# 🧱 Part 5 — Build the RPM Package

Run:

```bash
cd ~/rpmbuild/SPECS
rpmbuild -ba HelloJoomla.spec
```

You’ll see:

```
Wrote: /home/youruser/rpmbuild/RPMS/noarch/HelloJoomla-1.0-1.noarch.rpm
```

✅ The RPM package is now built successfully!

---

# 🧩 Part 6 — Install and Test the RPM

Install it:

```bash
sudo rpm -ivh ~/rpmbuild/RPMS/noarch/HelloJoomla-1.0-1.noarch.rpm
```

Check installation:

```bash
ls /usr/local/HelloJoomla/
java -jar /usr/local/HelloJoomla/HelloJoomla.jar
```

Expected Output:

```
Hello, Joomla from Java RPM Package!
```

Uninstall:

```bash
sudo rpm -e HelloJoomla
```

---

# 🧪 Part 7 — Demonstrate in Practical Exam

Show:

1. `HelloJoomla.java` and `.jar`
2. The `SPEC` file
3. The `rpmbuild` folder structure
4. Installation and execution of the RPM
5. Output confirmation (screenshot or terminal)
6. Use `rpm -qi HelloJoomla` to display metadata

---

# 🧾 Part 8 — Markdown File: `rpm_packaging_demo.md`

---

````markdown
# 🧩 Demonstration: Creation of RPM Packages (Java Project)

## 🎯 Aim
To demonstrate the creation of an **RPM package** for a multi-module or single Java project, install and test it on a suitable Linux system, and compare **RPM vs Debian** packaging systems.

---

## 🧰 Tools Used
- **Fedora / CentOS / RHEL**
- **Java JDK**
- **rpm-build, rpmdevtools**
- **rpmbuild utility**

---

## ⚙️ Steps Performed

### 1️⃣ Setup RPM Environment
```bash
sudo dnf install rpm-build rpmdevtools -y
rpmdev-setuptree
````

Creates directory:

```
~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
```

---

### 2️⃣ Source Preparation

Created simple Java application:

```java
public class HelloJoomla {
    public static void main(String[] args) {
        System.out.println("Hello, Joomla from Java RPM Package!");
    }
}
```

Build:

```bash
javac HelloJoomla.java
jar cf HelloJoomla.jar HelloJoomla.class
cp HelloJoomla.jar ~/rpmbuild/SOURCES/
```

---

### 3️⃣ SPEC File

File: `~/rpmbuild/SPECS/HelloJoomla.spec`

```spec
Name: HelloJoomla
Version: 1.0
Release: 1%{?dist}
Summary: Simple Java Hello Application packaged as RPM
License: GPL
URL: https://github.com/example/HelloJoomla
Source0: HelloJoomla.jar
BuildArch: noarch
Requires: java

%install
mkdir -p %{buildroot}/usr/local/HelloJoomla
cp %{SOURCE0} %{buildroot}/usr/local/HelloJoomla/

%files
/usr/local/HelloJoomla/HelloJoomla.jar
```

---

### 4️⃣ Build RPM Package

```bash
rpmbuild -ba ~/rpmbuild/SPECS/HelloJoomla.spec
```

Output:

```
Wrote: /home/user/rpmbuild/RPMS/noarch/HelloJoomla-1.0-1.noarch.rpm
```

---

### 5️⃣ Install and Verify

```bash
sudo rpm -ivh ~/rpmbuild/RPMS/noarch/HelloJoomla-1.0-1.noarch.rpm
java -jar /usr/local/HelloJoomla/HelloJoomla.jar
```

Output:

```
Hello, Joomla from Java RPM Package!
```

Uninstall:

```bash
sudo rpm -e HelloJoomla
```

---

## 🧠 Observations

| Step             | Command                               | Purpose |
| ---------------- | ------------------------------------- | ------- |
| rpmdev-setuptree | Creates packaging directory structure |         |
| rpmbuild -ba     | Builds binary and source RPM          |         |
| rpm -ivh         | Installs RPM                          |         |
| rpm -e           | Uninstalls RPM                        |         |
| rpm -qi          | Displays package info                 |         |

---

## ⚖️ Comparison: RPM vs Debian Packaging

| Feature              | **RPM (Red Hat/Fedora)**             | **DEB (Debian/Ubuntu)**       |
| -------------------- | ------------------------------------ | ----------------------------- |
| File Extension       | `.rpm`                               | `.deb`                        |
| Tool                 | `rpm`, `dnf`, `yum`                  | `dpkg`, `apt`                 |
| Package Metadata     | Stored in spec file                  | Stored in control file        |
| Build Utility        | `rpmbuild`                           | `dpkg-deb`, `debuild`         |
| Script Location      | Inside spec `%pre`, `%post` sections | `postinst`, `preinst` scripts |
| Dependency Manager   | `dnf/yum`                            | `apt`                         |
| Repository Type      | YUM/DNF repositories                 | APT repositories              |
| Common Distros       | Fedora, CentOS, RHEL, openSUSE       | Debian, Ubuntu, Mint          |
| Ease of Use          | Slightly complex                     | More user-friendly            |
| Default Verification | RPM signatures                       | GPG signatures                |

✅ **Conclusion:**
RPM provides a structured and enterprise-friendly packaging system for Red Hat-based distributions, while Debian’s `.deb` format is more lightweight and simpler for Ubuntu users.

---

## ✅ Conclusion

This practical demonstrates the **creation, installation, and verification** of an RPM package for a Java application.
RPM packaging is a key part of open-source software distribution in enterprise environments.
It enforces consistency, dependency management, and reproducibility — vital for software maintenance and updates.

---

## 📚 References

* [Fedora RPM Packaging Guide](https://docs.fedoraproject.org/en-US/packaging-guidelines/)
* [RPM.org Documentation](https://rpm.org/documentation.html)
* [Debian Packaging Guide](https://www.debian.org/doc/manuals/maint-guide/)

```

---

# 🧠 Viva-Ready Quick Recap

| Question | Answer |
|-----------|---------|
| What is RPM? | Red Hat Package Manager — used for software distribution on Red Hat-based systems. |
| What is a SPEC file? | Configuration file defining build instructions for an RPM package. |
| Where are build files stored? | `~/rpmbuild` directory. |
| How do you install RPM? | `sudo rpm -ivh package.rpm` |
| Difference between RPM and DEB? | RPM for Red Hat/Fedora, DEB for Debian/Ubuntu. |
| Which tool builds RPM? | `rpmbuild` |
| Which tool installs RPM packages? | `rpm`, `dnf`, `yum` |

---

Would you like me to add an **optional section showing how to convert this RPM to a DEB** (using `alien`) — so you can demonstrate cross-platform packaging in the same practical?
```
