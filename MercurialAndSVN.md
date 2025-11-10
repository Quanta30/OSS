Perfect 👍 — here’s a complete, ready-to-submit **Markdown theory file** you can include in your OSS practical record or viva notes.

It covers everything you’d need: introduction, workflow, advantages, disadvantages, and **Mercurial vs SVN comparison** — all formatted neatly in Markdown.

---

# 🧾 **Mercurial (hg) and SVN (Subversion) — Theory Notes**

## 🧩 **1. Introduction to Version Control Systems (VCS)**

A **Version Control System (VCS)** is software that helps developers manage changes to source code over time.
It allows multiple people to collaborate, track revisions, and revert to earlier versions when needed.

There are two main types of VCS:

* **Centralized VCS (CVCS):** Single central repository (e.g., SVN)
* **Distributed VCS (DVCS):** Each user has a full copy of the repository (e.g., Mercurial, Git)

---

## 🐍 **2. Mercurial (hg)**

### 🧠 Overview

**Mercurial** is a **distributed version control system** (DVCS) written in **Python**.
It allows every user to have a **complete copy** of the repository with its full history, enabling offline development and easy collaboration.

### ⚙️ Key Features

| Feature                        | Description                                        |
| ------------------------------ | -------------------------------------------------- |
| **Distributed Model**          | Every user has a local copy of the full repository |
| **Fast and Lightweight**       | Optimized for performance even with large projects |
| **Easy Branching and Merging** | Simplifies concurrent development                  |
| **Cross-platform**             | Works on Windows, Linux, macOS                     |
| **Simple Command Syntax**      | Intuitive and user-friendly commands               |
| **Written in Python**          | Easy to customize and extend                       |

### 🧩 Common Commands

| Command                  | Description                             |
| ------------------------ | --------------------------------------- |
| `hg init`                | Initialize new repository               |
| `hg clone`               | Create a copy of an existing repository |
| `hg add`                 | Add new files to tracking               |
| `hg commit -m "message"` | Record changes to the repository        |
| `hg pull`                | Fetch changes from another repository   |
| `hg push`                | Send changes to another repository      |
| `hg merge`               | Combine changes from different branches |
| `hg diff`                | Show differences between versions       |
| `hg log`                 | Display commit history                  |

---

### ⚙️ Workflow of Mercurial

1. **Initialization** – Team leader initializes repository with `hg init`.
2. **Cloning** – Each developer clones the repository using `hg clone`.
3. **Committing** – Developers modify code and commit locally.
4. **Pulling and Merging** – Team leader pulls changes from developers’ repos and merges them.
5. **Pushing** – Final version is pushed to a shared location if needed.

---

### ✅ Advantages of Mercurial

* Works **offline** (no need for a server connection).
* **Fast and scalable** for large codebases.
* **Simple branching and merging** system.
* **Cross-platform** and written in Python.
* Each developer has a **complete backup** of the repository.

### ⚠️ Limitations

* Smaller ecosystem compared to Git.
* GUI tools and integrations are fewer.
* Harder to manage for non-technical users compared to centralized models.

---

## 🧱 **3. Apache Subversion (SVN)**

### 🧠 Overview

**Subversion (SVN)** is a **centralized version control system (CVCS)** developed by the Apache Software Foundation.
It uses a **single central repository** that stores all project files and revision history.
Developers check out code, make changes, and commit them back to the central server.

### ⚙️ Key Features

| Feature                    | Description                                  |
| -------------------------- | -------------------------------------------- |
| **Centralized Repository** | All developers connect to one central server |
| **Revision Tracking**      | Maintains version numbers for all commits    |
| **Atomic Commits**         | Ensures integrity of commits                 |
| **Access Control**         | Centralized permission management            |
| **Simple to Learn**        | Straightforward workflow for small teams     |

### 🧩 Common Commands

| Command                   | Description                        |
| ------------------------- | ---------------------------------- |
| `svn checkout <repo_url>` | Get working copy of repository     |
| `svn add <file>`          | Add file to version control        |
| `svn commit -m "message"` | Save changes to central repository |
| `svn update`              | Get latest updates from server     |
| `svn status`              | Show modified files                |
| `svn log`                 | Show commit history                |
| `svn diff`                | Show differences between versions  |

---

### ⚙️ Workflow of SVN

1. **Checkout** – Developer downloads the working copy from the central repo.
2. **Modify** – Developer edits files locally.
3. **Commit** – Developer commits changes to central server.
4. **Update** – Everyone updates to get the latest version.

---

### ✅ Advantages of SVN

* Simple centralized model — easy for beginners.
* Easy to manage access control and user permissions.
* Proven stability, used in enterprise environments.

### ⚠️ Limitations

* Requires **constant network access** to the central server.
* **Single point of failure** (if the server fails, no one can commit).
* **Branching and merging** are slower and more complex.
* Limited offline functionality.

---

## ⚖️ **4. Comparison: Mercurial vs SVN**

| Feature              | **Mercurial (hg)**              | **SVN (Subversion)**           |
| -------------------- | ------------------------------- | ------------------------------ |
| Type                 | Distributed                     | Centralized                    |
| Offline Work         | ✅ Yes                           | ❌ No                           |
| Repository Structure | Each user has full copy         | Single central server          |
| Branching            | Fast and lightweight            | Slower and heavier             |
| Merging              | Simple and automatic            | Complex and manual             |
| Speed                | Very fast                       | Slower (network-dependent)     |
| Network Dependency   | Optional                        | Required                       |
| Suitable For         | Open-source & distributed teams | Small teams or corporate setup |
| Example Projects     | Mozilla, Python                 | Apache, KDE, OpenOffice        |

---

## 🧩 **5. Key Differences (Summary)**

| Aspect            | **Mercurial**              | **SVN**                     |
| ----------------- | -------------------------- | --------------------------- |
| Development Model | Peer-to-peer (distributed) | Client-server (centralized) |
| Commit History    | Local to each repo         | Stored centrally            |
| Collaboration     | Easy merging and sharing   | Centralized commits         |
| Offline Editing   | Supported                  | Not supported               |
| Learning Curve    | Moderate                   | Easy                        |

---

## 🧠 **6. Real-world Analogy**

| System        | Analogy                                                                          |
| ------------- | -------------------------------------------------------------------------------- |
| **SVN**       | Like working on a shared Google Doc — all changes saved in one central file.     |
| **Mercurial** | Like each team member having their own copy of the document, syncing when ready. |

---

## ✅ **7. Conclusion**

* **Mercurial** is a **distributed version control system**, allowing independent and offline development with fast operations and simple merging.
* **SVN** is a **centralized version control system**, easier to manage for small teams but limited by its dependence on a central server.
* In modern software projects, **Mercurial** (and Git) are preferred for flexibility and distributed collaboration, whereas **SVN** is still used in enterprise or legacy environments.

---

## 📚 **References**

* [Mercurial Official Documentation](https://www.mercurial-scm.org/)
* [Apache Subversion Official Site](https://subversion.apache.org/)
* NPTEL Course: *Introduction to Open Source Software*

---

Would you like me to add a small **diagram (ASCII-based)** that visually shows the difference between **Centralized SVN** and **Distributed Mercurial**? It’s very helpful to draw in your record book.
