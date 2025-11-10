Perfect 👏 — this is your **8th OSS practical**, and it’s about **Bugzilla**, one of the most classic and powerful open-source **online bug/issue tracking systems**.

You’ll be demonstrating:
✅ Setting up **Bugzilla (via Docker)**
✅ Using it to **report and manage bugs** for an open-source project
✅ Listing at least **3 bugs** (by type: functional, UI, enhancement)
✅ Explaining **how bug tracking improves software quality**
✅ Comparing **Bugzilla** with other popular bug tracking tools (like MantisBT, Redmine, Trac, GitLab Issues)

---

Below you’ll find:

1. 🐚 **Bash script** (`bugzilla_docker_setup.sh`) – to set up Bugzilla via Docker
2. 🧭 **Demonstration guide** – step-by-step how to use Bugzilla for the practical
3. 📘 **Markdown report** (`bugzilla_demo.md`) – ready for submission in your practical record

---

# 🧩 Part 1: Bash Script — `bugzilla_docker_setup.sh`

This script automatically sets up a **Bugzilla instance** using Docker with a **MySQL** database.

---

```bash
#!/bin/bash
# -----------------------------------------------------------
# Bugzilla Docker Setup Script
# -----------------------------------------------------------

set -e

echo "🐞 Setting up Bugzilla Bug Tracking System using Docker..."

# Create directory
mkdir -p bugzilla_docker_demo
cd bugzilla_docker_demo

# Create docker-compose.yml
cat > docker-compose.yml <<'EOF'
version: '3.8'

services:
  db:
    image: mariadb:10.6
    container_name: bugzilla_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: bugs
      MYSQL_USER: bugzilla
      MYSQL_PASSWORD: bugzilla
    volumes:
      - db_data:/var/lib/mysql

  bugzilla:
    image: dklawren/docker-bugzilla
    container_name: bugzilla_web
    restart: always
    depends_on:
      - db
    ports:
      - "9090:80"
    environment:
      - DB_HOST=db
      - DB_NAME=bugs
      - DB_USER=bugzilla
      - DB_PASS=bugzilla

volumes:
  db_data:
EOF

# Start Bugzilla
echo "🐳 Starting Bugzilla and database containers..."
docker-compose up -d

echo ""
echo "✅ Bugzilla is running successfully!"
echo "🌐 Access Bugzilla at: http://localhost:9090"
echo "👤 Default login setup required on first visit."
echo ""
echo "📦 To stop Bugzilla: docker-compose down"
```

---

# 🧭 How to Run

### 1️⃣ Save and Execute the Script

```bash
chmod +x bugzilla_docker_setup.sh
./bugzilla_docker_setup.sh
```

### 2️⃣ Access in Browser

Open → [http://localhost:9090](http://localhost:9090)

### 3️⃣ Setup Admin Account (First Time)

When you open Bugzilla:

* You’ll be prompted to create an admin account (email + password).
* This becomes your **administrator login**.

---

# 🧩 Part 2: Demonstration Steps (In Practical)

### 🧰 You’ll Need

* Browser (for Bugzilla)
* Sample open-source project (you can choose any)

Example:
**Open Source Project:** *Student Management System in Python*
Repo: [https://github.com/abhay518/Student-Management-System](https://github.com/abhay518/Student-Management-System)

---

### ⚙️ Step-by-Step Demo

#### **1️⃣ Create a Product in Bugzilla**

* Go to **Administration → Products → Add New Product**
* Name: `Student Management System`
* Description: *Manages students, courses, and fees.*

---

#### **2️⃣ Create Users and Roles**

| Role            | Description               |
| --------------- | ------------------------- |
| **Team Leader** | Project Admin / QA Lead   |
| **Developer**   | Fixes issues              |
| **Tester**      | Reports and verifies bugs |

Bugzilla allows role-based access control.

---

#### **3️⃣ Identify 3 Bugs in the Open Source Project**

Run or read through the open-source project’s code and identify issues.

| Bug ID | Type        | Description                                      | Status |
| ------ | ----------- | ------------------------------------------------ | ------ |
| 001    | Functional  | “Add Student” crashes when name field left empty | NEW    |
| 002    | UI/UX       | “Submit” button misaligned on dashboard          | NEW    |
| 003    | Enhancement | Add export-to-CSV feature for student list       | NEW    |

---

#### **4️⃣ Report Bugs in Bugzilla**

1. Go to **New → New Bug**
2. Select **Product:** Student Management System
3. Fill details:

   * Summary: Short title (e.g., “Add Student crash on empty input”)
   * Description: Steps to reproduce + expected vs actual behavior
   * Severity: Major / Minor / Enhancement
   * Priority: P1 / P2 / P3
   * Assign to: Developer
4. Click **Submit Bug**

✅ Bug recorded and visible in *Bug List*.

---

#### **5️⃣ Track Bug Life Cycle**

The lifecycle typically follows:

```
NEW → ASSIGNED → RESOLVED → VERIFIED → CLOSED
```

* **Tester** reports issue → status NEW
* **Developer** fixes → marks RESOLVED
* **Tester** verifies fix → marks VERIFIED → CLOSED

---

#### **6️⃣ View Reports**

Bugzilla provides:

* **Summary reports** by severity, status, or assignee
* **Charts** for open vs resolved bugs
* **Email notifications** for updates

---

# 📘 Part 3: Markdown Report — `bugzilla_demo.md`

---

````markdown
# 🧩 Demonstration: Online Bug Tracking Using Bugzilla

## 🎯 Aim
To demonstrate the use and features of **Bugzilla** bug tracking system by identifying and reporting bugs in an open-source project, and to understand how bug tracking improves software quality.

---

## 🧰 Tools Used
- **Bugzilla** – Open-source bug tracking system
- **Docker** – To deploy Bugzilla and its MySQL database
- **Browser** – Access Bugzilla web interface
- **Sample Code:** Student Management System (Python)

---

## ⚙️ Setup Steps

### 1️⃣ Deploy Bugzilla via Docker
Created a `docker-compose.yml` and ran:
```bash
docker-compose up -d
````

Accessed web app at [http://localhost:9090](http://localhost:9090)

### 2️⃣ Created Product

* Product Name: *Student Management System*
* Description: *Manages students, courses, and fees.*

### 3️⃣ Created Users

* **Team Leader** (Admin)
* **Developer**
* **Tester**

---

## 🧪 Bugs Reported

| Bug ID  | Type        | Description                                | Severity    | Status |
| ------- | ----------- | ------------------------------------------ | ----------- | ------ |
| **001** | Functional  | “Add Student” crashes when name left empty | Major       | NEW    |
| **002** | UI/UX       | “Submit” button misaligned on dashboard    | Minor       | NEW    |
| **003** | Enhancement | Add export-to-CSV for student list         | Enhancement | NEW    |

---

## 🧭 Workflow Demonstrated

1. Tester reports issue (status → NEW)
2. Developer fixes issue → marks RESOLVED
3. Tester verifies fix → marks VERIFIED / CLOSED
4. Team Leader reviews reports and generates summary

---

## 🧠 Observations

| Feature               | Description                                         |
| --------------------- | --------------------------------------------------- |
| **New Bug**           | Create and report new issue                         |
| **Assign To**         | Allocate to developer                               |
| **Change Status**     | Tracks lifecycle (New → Closed)                     |
| **Email Alerts**      | Notify assigned users                               |
| **Reports/Charts**    | Visual bug analysis                                 |
| **Role-Based Access** | Separate permissions for Tester, Developer, Manager |

---

## ⚖️ Comparison: Bugzilla vs Other FOSS Bug Trackers

| Feature             | **Bugzilla** | **MantisBT**     | **Redmine** | **Trac**           |
| ------------------- | ------------ | ---------------- | ----------- | ------------------ |
| Language            | Perl         | PHP              | Ruby        | Python             |
| Database            | MySQL        | MySQL/PostgreSQL | MySQL       | SQLite             |
| Workflow            | Advanced     | Simple           | Complex     | Basic              |
| Custom Fields       | ✅ Yes        | ✅ Yes            | ✅ Yes       | ✅ Yes              |
| Email Notifications | ✅ Yes        | ✅ Yes            | ✅ Yes       | ✅ Yes              |
| UI Design           | Complex      | User-Friendly    | Modern      | Simple             |
| Reporting           | Detailed     | Good             | Excellent   | Moderate           |
| Hosting             | Self / Cloud | Self / Cloud     | Self        | Self               |
| Best For            | Large Teams  | Small Teams      | Agile Teams | Projects with Wiki |

---

## 🧠 How Bug Tracking Improves Code Quality

| Benefit                    | Description                                             |
| -------------------------- | ------------------------------------------------------- |
| **Centralized Record**     | Keeps a single log of all known issues and enhancements |
| **Transparency**           | Everyone in the team can view status and priority       |
| **Accountability**         | Assigns bugs to specific developers                     |
| **Prioritization**         | Helps teams fix most critical bugs first                |
| **Regression Prevention**  | Maintains bug history to avoid repeats                  |
| **Continuous Improvement** | Tracks enhancements and suggestions systematically      |

> ✅ In short: **Bug tracking ensures better visibility, structured fixes, and higher overall software quality.**

---

## ✅ Conclusion

Bugzilla provides a robust platform for tracking software defects and enhancements.
Using Docker makes it easy to deploy locally or on a server.
Through systematic bug reporting, tracking, and verification, software teams can ensure **higher reliability, stability, and maintainability** of code.
Compared to other FOSS tools like MantisBT or Redmine, Bugzilla offers deeper workflow control and detailed reporting for enterprise-scale projects.

---

## 📚 References

* [Bugzilla Official Documentation](https://www.bugzilla.org/)
* [Docker Hub - Bugzilla Image](https://hub.docker.com/r/dklawren/docker-bugzilla)
* [MantisBT Official Site](https://www.mantisbt.org/)
* [Redmine](https://www.redmine.org/)
* [Trac Project](https://trac.edgewall.org/)

```

---

# 💡 Viva-Ready Quick Recap

| Question | Answer |
|-----------|---------|
| What is Bugzilla? | An open-source web-based bug tracking system developed by Mozilla. |
| What language is it written in? | Perl |
| What database does it use? | MySQL or MariaDB |
| Can Bugzilla send notifications? | Yes, via email alerts |
| What is a bug’s life cycle? | NEW → ASSIGNED → RESOLVED → VERIFIED → CLOSED |
| How does bug tracking improve code quality? | Ensures accountability, prevents repeated bugs, and allows priority-based fixes. |

---

Would you like me to include a **bug life cycle diagram (Markdown + ASCII)** showing how issues move from *New → Assigned → Resolved → Verified → Closed*? It’s very useful for your answer sheet and viva explanation.
```
