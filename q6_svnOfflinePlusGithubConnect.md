Perfect 👍 — this is your **6th OSS practical**, and it focuses on **SVN (Subversion)** — both **offline (local repo)** and **online (connected to GitHub)** — simulating multiple users (Team Leader and Coders).

You’ll:
✅ Set up **SVN locally**
✅ Create and use multiple users (Leader + Coders)
✅ Perform **checkout, commit, update, merge, and diff**
✅ Then connect it to **GitHub (via git-svn)**
✅ Finally, **compare Git and SVN** in your answer sheet

Let’s make it simple and exam-ready 👇

---

# 🧩 Part 1: Bash Script — `svn_github_demo.sh`

This script simulates:

* **Team Leader** creating a local SVN repo
* **Coder1** and **Coder2** checking out copies
* Demonstrates commit, update, merge, diff
* Shows optional GitHub connection using `git-svn` bridge

---

> ⚠️ Before you run:
>
> * Ensure **SVN (Subversion)** and **git-svn** are installed.
> * Create an **empty GitHub repo** (e.g., `oss-svn-demo`) and replace its URL in the script.
> * Run this in a folder where you have write permissions.

---

```bash
#!/bin/bash
# -----------------------------------------------------------
# SVN (Subversion) Version Control Demo
# Offline + GitHub Integration via git-svn
# Team Leader + Coders workflow
# -----------------------------------------------------------

set -e

# 🔗 Replace with your GitHub repo URL (optional for git-svn)
GITHUB_REPO_URL="https://github.com/YOUR_USERNAME/oss-svn-demo.git"

# 🧹 Clean up old runs
rm -rf svn_demo_repo svn_working_leader svn_working_coder1 svn_working_coder2
mkdir svn_demo_repo

# -----------------------------
# 👑 Step 1: Team Leader - Initialize SVN repository
# -----------------------------
echo "🚀 Creating SVN repository..."
svnadmin create svn_demo_repo

# -----------------------------
# 👑 Step 2: Team Leader - Checkout working copy
# -----------------------------
echo "📦 Team Leader checking out working copy..."
svn checkout file://$(pwd)/svn_demo_repo svn_working_leader
cd svn_working_leader

echo "print('Hello from Team Leader')" > main.py
svn add main.py
svn commit -m "Initial commit by Team Leader" --username TeamLeader

cd ..

# -----------------------------
# 👨‍💻 Step 3: Coder1 - Checkout repository
# -----------------------------
echo "📦 Coder1 checking out working copy..."
svn checkout file://$(pwd)/svn_demo_repo svn_working_coder1
cd svn_working_coder1

echo "print('Feature added by Coder1')" >> main.py
svn commit -m "Feature added by Coder1" --username Coder1

cd ..

# -----------------------------
# 👩‍💻 Step 4: Coder2 - Checkout repository
# -----------------------------
echo "📦 Coder2 checking out working copy..."
svn checkout file://$(pwd)/svn_demo_repo svn_working_coder2
cd svn_working_coder2

echo "print('Feature added by Coder2')" >> main.py
svn commit -m "Feature added by Coder2" --username Coder2

cd ..

# -----------------------------
# 👑 Step 5: Team Leader - Update & Merge
# -----------------------------
cd svn_working_leader
echo "🔄 Updating repository..."
svn update

echo "🔀 Team Leader merging new changes..."
svn merge file://$(pwd)/../svn_demo_repo
svn commit -m "Merged Coder1 and Coder2 changes" --username TeamLeader

# -----------------------------
# 📄 Step 6: Diff Comparison
# -----------------------------
echo "🧩 Showing code differences..."
svn diff > diff_report.txt

echo ""
echo "✅ SVN DEMO COMPLETED SUCCESSFULLY!"
echo "📁 Repository: svn_demo_repo"
echo "📄 Diff saved in svn_working_leader/diff_report.txt"

# -----------------------------
# 🌐 Optional Step 7: Connect SVN to GitHub via git-svn
# -----------------------------
echo "🌐 Converting SVN repo to Git for GitHub sync (optional)..."
cd ..
git svn clone file://$(pwd)/svn_demo_repo svn_git_bridge
cd svn_git_bridge
git remote add origin $GITHUB_REPO_URL
git push -u origin master

echo ""
echo "✅ SVN to GitHub connection established!"
echo "🌐 View on GitHub: $GITHUB_REPO_URL"
```

---

# 🧾 Part 2: Markdown Explanation — `svn_github_demo.md`

Use this for your **record submission** or **viva answer**.

---

````markdown
# 🧩 Demonstration: SVN (Subversion) Offline + GitHub Integration

## 🎯 Aim
To demonstrate the use of **SVN (Apache Subversion)** Version Control System in offline mode and connect it to GitHub using `git-svn`.  
Simulate multiple users — Team Leader and Coders — performing branching, merging, pull, push, and diff operations.  
Also, compare SVN with Git.

---

## 🧰 Tools Used
- **SVN (Subversion)** — Centralized Version Control System  
- **git-svn Bridge** — Enables SVN to sync with GitHub  
- **GitHub** — For remote hosting  
- **CLI / VS Code** — Interface for commands

---

## 🧭 Roles
| Role | Responsibility |
|------|----------------|
| **Team Leader** | Initializes repository, merges changes |
| **Coder1** | Works on first feature |
| **Coder2** | Works on second feature |

---

## ⚙️ Steps Performed

### 1️⃣ Initialize Local Repository
```bash
svnadmin create svn_demo_repo
````

Creates a new **local SVN repository** on the machine.

---

### 2️⃣ Checkout Working Copy (Team Leader)

```bash
svn checkout file:///path/to/svn_demo_repo svn_working_leader
```

Creates a local working folder linked to the repository.

---

### 3️⃣ Add and Commit Initial File

```bash
echo "print('Hello from Team Leader')" > main.py
svn add main.py
svn commit -m "Initial commit by Team Leader"
```

---

### 4️⃣ Coders Checkout and Commit

Each coder creates their own working copy and commits:

```bash
svn checkout file:///path/to/svn_demo_repo svn_working_coder1
echo "print('Feature by Coder1')" >> main.py
svn commit -m "Feature added by Coder1"

svn checkout file:///path/to/svn_demo_repo svn_working_coder2
echo "print('Feature by Coder2')" >> main.py
svn commit -m "Feature added by Coder2"
```

---

### 5️⃣ Team Leader Updates and Merges

```bash
svn update
svn merge file:///path/to/svn_demo_repo
svn commit -m "Merged coder changes"
```

Merges both coders’ updates into the main repository.

---

### 6️⃣ View Differences (Diff)

```bash
svn diff
```

Displays differences between file versions.

---

### 7️⃣ Connect SVN to GitHub (Optional)

Using the **git-svn** bridge:

```bash
git svn clone file:///path/to/svn_demo_repo
git remote add origin https://github.com/<username>/oss-svn-demo.git
git push -u origin master
```

Pushes SVN-managed code to GitHub repository.

---

## 🧠 Observations

| Action         | Description                                 |
| -------------- | ------------------------------------------- |
| `svn checkout` | Clone repository (working copy)             |
| `svn commit`   | Submit changes to the central repo          |
| `svn update`   | Get latest changes                          |
| `svn merge`    | Combine multiple user commits               |
| `svn diff`     | Compare file versions                       |
| `git-svn`      | Connects SVN repo to GitHub for online sync |

---

## ⚖️ Comparison: Git vs SVN

| Feature       | **Git**                        | **SVN (Subversion)**              |
| ------------- | ------------------------------ | --------------------------------- |
| Type          | Distributed                    | Centralized                       |
| Offline Work  | ✅ Yes                          | ❌ No (limited)                    |
| Branching     | Fast and lightweight           | Heavy and slow                    |
| Merging       | Easy and automatic             | More complex                      |
| Repository    | Each user has full copy        | Single central server             |
| Speed         | Very fast (local)              | Slower (network-dependent)        |
| Failure Point | None (each user has full copy) | Central server failure = downtime |
| Popularity    | ⭐ Widely used (GitHub, GitLab) | Moderate (legacy enterprise)      |

---

## ✅ Conclusion

SVN (Subversion) provides a **centralized version control** model that is simple to use for small teams but limited by its need for a central server.
Using `git-svn`, SVN can also integrate with **GitHub**, bridging older systems with modern workflows.
Compared to SVN, **Git** is faster, supports offline operations, and offers easier branching and merging, making it the preferred tool for open-source collaboration.

---

## 📚 References

* [Apache Subversion Documentation](https://subversion.apache.org/)
* [Git-SVN Documentation](https://git-scm.com/docs/git-svn)
* [GitHub Docs](https://docs.github.com/)

```

---

# 🧠 Viva Quick Recap

| Question | Answer |
|-----------|---------|
| What is SVN? | Centralized version control system by Apache. |
| Can SVN work offline? | Limited — requires central server connection. |
| How to connect SVN to GitHub? | Using `git-svn` bridge. |
| Difference between Git and SVN? | Git is distributed; SVN is centralized. |
| What command shows file differences? | `svn diff` |
| What command updates the local copy? | `svn update` |

---

Would you like me to include a **simple ASCII diagram** showing how SVN’s centralized structure differs from Git’s distributed one (very useful to draw in your record book)?
```
