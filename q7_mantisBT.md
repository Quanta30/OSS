Excellent 🔥 — this is your **7th OSS practical**, and it’s an **online bug tracking / issue tracking demonstration using MantisBT**.

You’ll show that you can:
✅ Set up **Mantis Bug Tracker (MantisBT)** using Docker
✅ Use it to **report, track, and manage bugs** for a sample open-source project
✅ Identify and classify **3 bugs** (like feature request, UI issue, or logic error)
✅ Compare **MantisBT** with other FOSS bug tracking tools (like Bugzilla, Redmine, Trac, GitLab Issues, etc.)

Let’s make your practical perfect and presentation-ready.

---

## 🧩 OVERVIEW

We’ll provide you with:

1. 🐚 A **Bash Script (`mantis_docker_setup.sh`)** to automatically deploy MantisBT via Docker
2. 📘 A **Markdown Report (`mantis_demo.md`)** — ready for submission
3. 🪲 **Guided steps** on how to simulate finding and reporting bugs in an open-source project

---

# 🐚 Part 1: Bash Script — `mantis_docker_setup.sh`

This script:

* Sets up **MantisBT** and **MySQL** containers
* Automatically runs the Mantis web app
* Displays the URL to access it

---

```bash
#!/bin/bash
# -----------------------------------------------------------
# Mantis Bug Tracker (MantisBT) Docker Setup Script
# -----------------------------------------------------------

set -e

echo "🚀 Starting Mantis Bug Tracker setup using Docker..."

# Create project directory
mkdir -p mantis_docker_demo
cd mantis_docker_demo

# Create docker-compose.yml file
cat > docker-compose.yml <<'EOF'
version: '3.8'

services:
  db:
    image: mysql:5.7
    container_name: mantis_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mantisbt
      MYSQL_USER: mantis
      MYSQL_PASSWORD: mantis
    volumes:
      - db_data:/var/lib/mysql

  mantisbt:
    image: vimagick/mantisbt
    container_name: mantis_web
    restart: always
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      - MANTISBT_DB_HOST=db
      - MANTISBT_DB_USER=mantis
      - MANTISBT_DB_PASSWORD=mantis
      - MANTISBT_DB_NAME=mantisbt

volumes:
  db_data:
EOF

# Start containers
echo "🐳 Pulling images and starting containers..."
docker-compose up -d

echo ""
echo "✅ MantisBT is now running!"
echo "🌐 Access it at: http://localhost:8080"
echo "👤 Default login: administrator / root"
echo ""
echo "📦 To stop MantisBT: docker-compose down"
```

---

# 🧭 How to Run the App

### 1️⃣ Save and Run the Script

```bash
chmod +x mantis_docker_setup.sh
./mantis_docker_setup.sh
```

### 2️⃣ Open Your Browser

Go to → [http://localhost:8080](http://localhost:8080)

### 3️⃣ Login

**Username:** `administrator`
**Password:** `root`

### 4️⃣ Create a Project

* Go to *Manage → Manage Projects → Create New Project*
* Example: `Library Management System`

### 5️⃣ Create User Accounts

* *Team Leader*, *Coder1*, *Tester1*
* Assign roles appropriately (Developer, Reporter, Manager)

---

# 🧠 Part 2: Demonstration Steps

### Step 1: Choose an Open Source Project

Take any small project from GitHub, for example:
**“Library Management System in Python”**
([https://github.com/mosabbir94/Library-Management-System](https://github.com/mosabbir94/Library-Management-System))

Clone it locally:

```bash
git clone https://github.com/mosabbir94/Library-Management-System.git
```

Open and run the project to observe behavior.

---

### Step 2: Identify 3 Bugs or Issues

| Bug ID | Type           | Description                                        | Status |
| ------ | -------------- | -------------------------------------------------- | ------ |
| 001    | Functional Bug | “Add Book” button crashes when ISBN field is empty | Open   |
| 002    | UI/UX Issue    | Text fields overflow window on small screens       | Open   |
| 003    | Enhancement    | Add search feature for book by author              | Open   |

> 💡 You can easily show these in the MantisBT interface — report each as a new issue.

---

### Step 3: Report Bugs in Mantis

For each bug:

1. Click **“Report Issue”**
2. Select project (e.g. *Library Management System*)
3. Fill:

   * *Category:* UI / Function / Enhancement
   * *Summary:* Short title (e.g., “Add book crash”)
   * *Description:* Detailed steps to reproduce
   * *Severity:* Minor / Major / Enhancement
   * *Priority:* High / Medium / Low
   * *Assign To:* Developer
4. Click **Submit Issue**

✅ The bug is now recorded in the system.

---

### Step 4: Workflow Simulation

1. **Tester reports** bugs.
2. **Developer** marks bug *Acknowledged → In Progress → Resolved.*
3. **Tester** verifies fix → marks *Closed.*

---

### Step 5: Generate Reports

Go to: *Summary → View Issues / View Statistics*
You can show graphs and stats for your practical demonstration.

---

# 📘 Part 3: Markdown Explanation File — `mantis_demo.md`

---

````markdown
# 🧩 Demonstration: Online Bug Tracking Using MantisBT

## 🎯 Aim
To demonstrate the use of an **online bug tracking system (MantisBT)** for managing and tracking bugs in an open-source project.  
Find three bugs in a project, classify them, and compare FOSS bug tracking tools.

---

## 🧰 Tools Used
- **Mantis Bug Tracker (MantisBT)** – Open-source web-based bug tracker  
- **Docker** – For containerized setup  
- **MySQL** – Backend database  
- **Open Source Project:** Library Management System (Python)

---

## ⚙️ Steps Performed

### 1️⃣ Setup Using Docker
Created `docker-compose.yml` file and executed:
```bash
docker-compose up -d
````

Accessed the web app at [http://localhost:8080](http://localhost:8080)

---

### 2️⃣ Created Project and Users

* Project: *Library Management System*
* Users: *Team Leader, Coder1, Tester1*
* Roles: Developer, Manager, Reporter

---

### 3️⃣ Reported Bugs

| Bug ID  | Type        | Description                                      | Status |
| ------- | ----------- | ------------------------------------------------ | ------ |
| **001** | Functional  | App crashes when “Add Book” clicked without ISBN | Open   |
| **002** | UI/UX       | Layout misaligned on smaller windows             | Open   |
| **003** | Enhancement | Add search-by-author feature                     | Open   |

---

### 4️⃣ Demonstrated Workflow

1. **Tester** reports bugs.
2. **Developer** marks *Acknowledged → Resolved.*
3. **Tester** verifies and marks *Closed.*
4. **Team Leader** reviews all issues.

---

### 5️⃣ View Reports

Mantis provides:

* Graphical bug statistics
* Severity, status, and priority charts
* Assigned developer dashboards

---

## 🧠 Observations

| Function          | Description                                 |
| ----------------- | ------------------------------------------- |
| **Report Issue**  | Submit new bug or feature request           |
| **Assign To**     | Delegate issue to developer                 |
| **Change Status** | Progress tracking (new → resolved → closed) |
| **Summary Tab**   | Shows statistics and project health         |
| **Attachments**   | Add screenshots or logs for clarity         |

---

## ⚖️ Comparison: MantisBT vs Other FOSS Bug Tracking Tools

| Feature                | **MantisBT**          | **Bugzilla** | **Redmine** | **Trac**           | **GitLab Issues**    |
| ---------------------- | --------------------- | ------------ | ----------- | ------------------ | -------------------- |
| Type                   | Web-based             | Web-based    | Web-based   | Web-based          | Integrated with Git  |
| License                | GPL                   | MPL          | GPL         | BSD                | Proprietary (hosted) |
| Language               | PHP                   | Perl         | Ruby        | Python             | Ruby                 |
| Database               | MySQL/PostgreSQL      | MySQL        | MySQL       | SQLite             | PostgreSQL           |
| UI Simplicity          | ✅ Easy                | Medium       | Medium      | Simple             | Modern               |
| Email Notifications    | ✅ Yes                 | ✅ Yes        | ✅ Yes       | ✅ Yes              | ✅ Yes                |
| Workflow Customization | ✅ Yes                 | ✅ Yes        | ✅ Yes       | Limited            | ✅ Yes                |
| Integration            | Moderate              | High         | High        | Moderate           | Excellent            |
| Best For               | Small to Medium Teams | Enterprises  | Agile Teams | Projects with Trac | DevOps Teams         |

---

## ✅ Conclusion

MantisBT provides an intuitive, web-based bug tracking system that supports role-based access, detailed issue tracking, and collaboration among testers and developers.
By containerizing it with Docker, setup becomes quick and consistent.
Among FOSS tools, MantisBT stands out for its **simplicity**, **performance**, and **ease of use** for educational and small-scale projects.

---

## 📚 References

* [Official MantisBT Site](https://www.mantisbt.org/)
* [MantisBT Docker Image (vimagick)](https://hub.docker.com/r/vimagick/mantisbt)
* [Bugzilla Official](https://www.bugzilla.org/)
* [Redmine Project](https://www.redmine.org/)
* [Trac Project](https://trac.edgewall.org/)

```

---

# 💡 Viva-Ready Quick Recap

| Question | Answer |
|-----------|---------|
| What is MantisBT? | Open-source web-based bug tracking tool written in PHP. |
| What backend does it use? | MySQL / PostgreSQL. |
| How do you report a bug? | Use the “Report Issue” option and fill details. |
| What are bug statuses? | New → Acknowledged → Resolved → Closed. |
| Can MantisBT run in Docker? | Yes, using Docker Compose with MySQL container. |
| Compare Mantis and Bugzilla. | Mantis is simpler; Bugzilla has more enterprise features. |

---

Would you like me to include a **diagram (visual bug life cycle)** in Markdown that you can paste into your report or draw in your practical book (e.g., *New → Assigned → In Progress → Resolved → Verified → Closed*)?
```
