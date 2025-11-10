Perfect 👏 — this is your **next OSS practical** (related to code review systems), and it’s an important one because it connects **Version Control + Collaboration + Quality Control** in open-source software workflows.

You’ll demonstrate **code review using “Review Board”** — a specialized tool for reviewing commits and pull requests — and optionally integrate it with **Tuleap (project management platform)** or **Gitea (lightweight Git service)**.

Let’s go through:
✅ What code review tools do
✅ How to set up Review Board (with Docker or locally)
✅ Integration with Gitea (simpler than Tuleap)
✅ Demonstration of review workflow
✅ Comparison and explanation

---

# 🧩 PRACTICAL AIM

✅ To demonstrate the use and features of **Review Board** as a **code review tool** integrated with a version control system (**Gitea** or **Tuleap**).
✅ To understand how code review improves **software quality**, **team collaboration**, and **project maintainability**.

---

# 🧠 THEORY

### 🔹 What is Code Review?

**Code review** is the process of **examining source code** by other developers before merging it into the main branch.
It ensures:

* Code quality and readability
* Fewer bugs
* Consistent style
* Knowledge sharing among team members

---

### 🔹 What is Review Board?

**Review Board** is an **open-source web-based code review tool** that integrates with Git, SVN, Mercurial, and Perforce.

✅ Key features:

* Review diffs and commits visually
* Inline commenting on code
* Integration with Git and GitHub/Gitea
* Role-based access (reviewer, submitter, admin)
* Status tracking (Open → Submitted → Approved → Closed)

🌐 Website: [https://www.reviewboard.org](https://www.reviewboard.org)

---

### 🔹 What is Tuleap / Gitea?

* **Tuleap** → open-source **project management + code review + DevOps** suite
* **Gitea** → lightweight, self-hosted **Git repository + collaboration tool**

We’ll use **Gitea** (simpler and docker-ready).

---

# ⚙️ SETUP OVERVIEW

We’ll use **Docker** to run both Review Board and Gitea containers.

| Service      | Purpose                   | Port |
| ------------ | ------------------------- | ---- |
| Review Board | Code Review Platform      | 8080 |
| Gitea        | Git Hosting (like GitHub) | 3000 |

---

# 🧰 PREREQUISITES

Install Docker & Docker Compose:

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
sudo systemctl enable docker
sudo systemctl start docker
```

---

# ⚙️ STEP 1 — CREATE DOCKER COMPOSE SETUP

Create a folder:

```bash
mkdir reviewboard-setup && cd reviewboard-setup
```

Create a file: `docker-compose.yml`

```yaml
version: '3.9'

services:
  gitea:
    image: gitea/gitea:1.21
    container_name: gitea
    restart: always
    environment:
      - USER_UID=1000
      - USER_GID=1000
    ports:
      - "3000:3000"
      - "222:22"
    volumes:
      - ./gitea:/data

  reviewboard:
    image: beanbag/reviewboard:latest
    container_name: reviewboard
    depends_on:
      - gitea
    restart: always
    ports:
      - "8080:8080"
    environment:
      DATABASE_TYPE=sqlite
      SITE_ROOT=http://localhost:8080/
```

Start the containers:

```bash
docker-compose up -d
```

---

# 🧩 STEP 2 — ACCESS WEB INTERFACES

| Service          | URL                                            |
| ---------------- | ---------------------------------------------- |
| **Gitea**        | [http://localhost:3000](http://localhost:3000) |
| **Review Board** | [http://localhost:8080](http://localhost:8080) |

---

# 🧭 STEP 3 — INITIAL SETUP

## 🧱 Gitea Setup (Git Server)

1. Open **[http://localhost:3000](http://localhost:3000)**
2. Configure:

   * Database: SQLite
   * Application URL: `http://localhost:3000/`
   * SSH Port: 222
3. Create an admin user:
   Username: `admin`
   Password: `admin123`
4. Create a new repository: `demo-project`

Clone it locally:

```bash
git clone http://localhost:3000/admin/demo-project.git
cd demo-project
```

Add a simple file:

```bash
echo "print('Hello, Review Board!')" > main.py
git add .
git commit -m "Initial commit"
git push origin master
```

---

## 🧱 Review Board Setup

1. Open **[http://localhost:8080](http://localhost:8080)**
2. Register admin:

   * Username: `admin`
   * Password: `admin123`
3. Login and go to **Admin → Add Repository**
4. Choose **Git** as repository type

   * Path: `http://gitea:3000/admin/demo-project.git`
   * Use credentials if required
   * Save

✅ Your Review Board is now linked with your Gitea repo.

---

# 🧩 STEP 4 — DEMONSTRATE CODE REVIEW WORKFLOW

Let’s simulate a **developer and reviewer scenario**.

---

## 👩‍💻 Developer makes a change

```bash
echo "# Added function" >> main.py
git add main.py
git commit -m "Added new function for data handling"
```

Now, instead of directly pushing to `master`, the developer creates a **Review Request** using `rbt` (Review Board Tool).

---

### Install RBTools (CLI client):

```bash
pip install RBTools
```

Configure Review Board URL:

```bash
rbt setup-repo
# Enter URL: http://localhost:8080
```

Create a review request:

```bash
rbt post -m "Request code review for data handling function"
```

✅ This creates a **review entry** on Review Board’s web UI.

---

## 👨‍💼 Reviewer Logs In

1. Open **[http://localhost:8080](http://localhost:8080)**
2. Navigate to **Dashboard → Incoming Reviews**
3. Click the submitted review
4. Review code diffs (highlighted changes)
5. Add **inline comments** (e.g., “Please optimize loop.”)
6. Approve or mark as “Ship It!” (Approved)

---

## 🧩 After Approval

Developer merges changes:

```bash
git push origin master
```

✅ The code has passed review and been merged safely.

---

# ⚙️ STEP 5 — INTEGRATION WITH TULEAP (Optional Advanced Setup)

Tuleap also provides Git repository management and code review via Gerrit.
If you’re using Tuleap instead of Gitea:

* Use Tuleap’s trial cloud at [https://www.tuleap.org/](https://www.tuleap.org/)
* Create a project → Enable “Git + Agile Dashboard + Code Review” modules
* Upload your repo or import from GitHub
* Tuleap automatically provides pull request and code review workflows
* Integrate Jenkins for continuous build testing

---

# 🧩 FEATURES OF REVIEW BOARD

| Feature                 | Description                                 |
| ----------------------- | ------------------------------------------- |
| **Web-Based Reviews**   | Review code in browser                      |
| **Inline Comments**     | Comment directly on code lines              |
| **Diff Viewer**         | Compare revisions visually                  |
| **Integrations**        | Git, SVN, Mercurial, Perforce               |
| **Email Notifications** | Alerts on new reviews and comments          |
| **Approval Workflow**   | Submit → Review → Approve → Close           |
| **Automation**          | Supports pre-commit and post-commit reviews |

---

# ⚖️ COMPARISON: REVIEW BOARD vs GITEA CODE REVIEW vs TULEAP

| Feature         | **Review Board**              | **Gitea (Built-in)**      | **Tuleap**            |
| --------------- | ----------------------------- | ------------------------- | --------------------- |
| Hosting         | Self-hosted / Docker          | Self-hosted / Lightweight | Cloud / Enterprise    |
| Language        | Python (Django)               | Go                        | PHP                   |
| Code Review     | Dedicated review workflow     | Pull Request reviews      | Git + Agile review    |
| Inline Comments | ✅ Yes                         | ✅ Yes                     | ✅ Yes                 |
| Workflow        | Submit → Review → Approve     | PR-based                  | Integrated with Agile |
| Integrations    | Git, SVN, etc.                | Git only                  | Git + Jenkins + CI/CD |
| UI              | Professional review interface | Simple                    | Enterprise-grade      |
| Ideal For       | Code review teams             | Small projects            | DevOps teams          |

✅ Summary:

* **Review Board** = Best for formal code reviews.
* **Gitea** = Lightweight Git hosting + basic PR review.
* **Tuleap** = Enterprise-grade DevOps management.

---

# 🧠 HOW CODE REVIEW IMPROVES QUALITY

| Benefit               | Description                                |
| --------------------- | ------------------------------------------ |
| **Error Prevention**  | Early detection of logic or syntax errors  |
| **Knowledge Sharing** | Improves understanding across team members |
| **Consistency**       | Ensures adherence to coding standards      |
| **Maintainability**   | Cleaner, more readable code                |
| **Reduced Bugs**      | Fewer runtime errors due to early feedback |
| **Documentation**     | Review comments serve as design references |

✅ **Result:** Higher-quality, more reliable, maintainable software.

---

# 📘 MARKDOWN REPORT FILE (`reviewboard_gitea_demo.md`)

````markdown
# 🧩 Demonstration: Code Review using Review Board with Gitea Integration

## 🎯 Aim
To demonstrate the use and features of **Review Board** as a code review tool, integrated with **Gitea** for version control and project management.

---

## 🧰 Tools Used
- **Review Board (Docker)**
- **Gitea (Docker)**
- **RBTools (CLI)**
- **Docker Compose**

---

## ⚙️ Steps Performed

### 1️⃣ Setup Environment
```bash
docker-compose up -d
````

* Review Board → [http://localhost:8080](http://localhost:8080)
* Gitea → [http://localhost:3000](http://localhost:3000)

---

### 2️⃣ Repository Creation (Gitea)

* Created repo `demo-project`
* Pushed sample Python file `main.py`

---

### 3️⃣ Configure Review Board

* Added repository (Git)
* Path: `http://gitea:3000/admin/demo-project.git`
* Connected successfully.

---

### 4️⃣ Submit Code for Review

```bash
rbt post -m "Request code review for new function"
```

* Created review request visible in UI.
* Reviewer added inline comments.
* Developer revised code and re-submitted.

---

### 5️⃣ Review Workflow

```
Draft → Under Review → Ship It (Approved) → Submitted
```

---

## 🧩 Key Features Demonstrated

| Feature           | Description                            |
| ----------------- | -------------------------------------- |
| Code Diffs        | Side-by-side visual comparison         |
| Inline Comments   | Reviewers added feedback directly      |
| RBTools           | Automated review submission from CLI   |
| Gitea Integration | Repo synchronization with Review Board |
| Approval          | “Ship It” button confirms code quality |

---

## ⚖️ Comparison

| Feature     | Review Board              | Gitea         | Tuleap               |
| ----------- | ------------------------- | ------------- | -------------------- |
| Code Review | ✅ Dedicated               | ✅ Basic PRs   | ✅ Agile Integrated   |
| Workflow    | Submit → Review → Approve | PR Merge      | Pull Request + Scrum |
| Setup       | Docker simple             | Docker simple | Cloud setup          |
| Ideal For   | Formal code reviews       | Small teams   | Enterprises          |

---

## 🧠 Benefits of Code Review

* Detects bugs early
* Improves readability and consistency
* Promotes collaboration
* Builds team accountability
* Ensures better maintainability

---

## ✅ Conclusion

**Review Board integrated with Gitea** provides a full open-source solution for **peer review and version control**.
It enhances code quality, encourages collaboration, and prevents faulty code from entering production.

---

## 📚 References

* [Review Board Official Site](https://www.reviewboard.org/)
* [Gitea Documentation](https://docs.gitea.io/)
* [Tuleap Community](https://www.tuleap.org/)

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What is Review Board? | A web-based open-source code review tool. |
| What is Gitea? | A self-hosted Git service for repositories and PRs. |
| Why use Docker here? | For easy setup of isolated environments. |
| What is RBTools? | CLI tool for submitting code reviews to Review Board. |
| Workflow of code review? | Submit → Review → Comment → Approve → Merge. |
| Difference between Review Board and Gitea reviews? | Review Board is formal and detailed; Gitea is simpler via PRs. |
| How does code review improve code quality? | Detects bugs early, ensures consistency, improves readability. |
| What’s Tuleap used for? | Integrated DevOps management (Agile + Git + Reviews). |
| Port for Review Board? | 8080 |
| Port for Gitea? | 3000 |

---

Would you like me to include a **diagram** (in Markdown or PNG) showing the **Review Board + Gitea integration architecture** —  
Developer → Git (Gitea) → Review Board → Reviewer → Approve → Merge?  

It looks excellent in your record/viva submission.
```
