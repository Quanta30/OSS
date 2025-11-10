Perfect 🎯 — this is your **27th OSS Practical**, and it’s on **“Open Atrium”**, one of the most feature-rich, open-source **project management and team collaboration platforms** built on **Drupal CMS**.

You’ll demonstrate how **Open Atrium** helps in **project planning, Agile management, time tracking, bug tracking, and collaboration**, using a small **open-source project** as an example — and then **compare it with another project management tool** (e.g., **Redmine or Taiga**).

---

# 🧩 PRACTICAL AIM

✅ Demonstrate the **use and features** of **Open Atrium** for project management.
✅ Perform activities like:

* Project planning & scheduling
* Product roadmap & release planning
* Task management & team collaboration
* Agile & Scrum boards
* Time tracking, cost reporting, and budgeting
* Bug tracking using a small open-source project

✅ Compare Open Atrium with another PM tool (e.g., **Redmine** or **Taiga**) on the answer sheet.

---

# 🧠 WHAT IS OPEN ATRIUM?

**Open Atrium** is an **open-source intranet and project management tool** built on **Drupal**.
It provides an all-in-one workspace for **teams, projects, and communication**.

It combines:

* **Collaboration tools** (Wiki, Forums, Calendar, Documents)
* **Project management** (Tasks, Milestones, Agile boards)
* **Access control** (Roles and permissions per group)
* **Bug tracking** and **time tracking**

🌐 Official Site (archived community):
[https://www.openatrium.com/](https://www.openatrium.com/)

---

# ⚙️ PART 1 — DEPLOY OPEN ATRIUM (using Docker)

Since Open Atrium is based on Drupal 7, we’ll run it in a Docker container for easy setup.

---

### 🐳 Create a Docker Setup Script — `openatrium_docker.sh`

```bash
#!/bin/bash
# -----------------------------------------------------------
# Open Atrium Deployment Script using Docker
# -----------------------------------------------------------

set -e
echo "🚀 Deploying Open Atrium (Drupal-based CMS)..."

mkdir -p openatrium && cd openatrium

# Create docker-compose.yml
cat > docker-compose.yml <<'EOF'
version: '3.9'

services:
  db:
    image: mariadb:10.5
    container_name: oa_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: openatrium
      MYSQL_USER: oauser
      MYSQL_PASSWORD: oapass
    volumes:
      - db_data:/var/lib/mysql

  openatrium:
    image: drupal:7-apache
    container_name: openatrium
    depends_on:
      - db
    ports:
      - "8081:80"
    volumes:
      - openatrium_data:/var/www/html
    restart: always

volumes:
  db_data:
  openatrium_data:
EOF

echo "🐳 Starting containers..."
docker-compose up -d

echo "✅ Open Atrium is available at: http://localhost:8081"
echo "🧠 Database: oauser / oapass / openatrium"
```

---

### 🧠 Step 1: Run the Script

```bash
chmod +x openatrium_docker.sh
./openatrium_docker.sh
```

Once running, open:
👉 **[http://localhost:8081](http://localhost:8081)**

---

### 🧠 Step 2: Install Open Atrium

1. When prompted, select **Standard Installation**.
2. Enter DB details:

   * Database: `openatrium`
   * User: `oauser`
   * Password: `oapass`
   * Host: `db`
3. Click **Install**.
4. Set up the admin account:

   * Username: `admin`
   * Password: `admin123`
   * Email: `admin@demo.local`

✅ You’ll now have Open Atrium ready to use!

---

# 🧭 PART 2 — PROJECT MANAGEMENT FEATURES DEMONSTRATION

We’ll demonstrate project management using a **sample open-source project**:
📘 **Library Management System (Python)**
🔗 [https://github.com/mosabbir94/Library-Management-System](https://github.com/mosabbir94/Library-Management-System)

---

## 🧩 1️⃣ Create a New Project Space

1. Go to **Groups → Create Group → Project**
2. Name it: `Library Management System`
3. Description: “Open-source system for managing library resources.”
4. Choose **Project Template** (includes calendar, tasks, and discussions).

---

## 🧩 2️⃣ Project Planning & Scheduling

* Use the **Calendar App** to add project milestones:

  * “Requirements Phase” → 10 Nov
  * “Development Phase” → 12–15 Nov
  * “Testing Phase” → 16 Nov
  * “Deployment” → 17 Nov

Use the built-in **Milestones** feature for release planning.

---

## 🧩 3️⃣ Product Roadmap & Release Planning

* Go to **Tasks → Add Milestone**:

  * v1.0 Alpha – feature implementation
  * v1.1 Beta – bug fixes
  * v1.2 Final – stable release
* Each milestone includes task lists, members, and deadlines.

---

## 🧩 4️⃣ Task Management & Team Collaboration

* Create task lists:

  | Task                    | Assigned To | Status      | Due Date |
  | ----------------------- | ----------- | ----------- | -------- |
  | Setup database schema   | Dev A       | In Progress | 11 Nov   |
  | Implement book checkout | Dev B       | Pending     | 13 Nov   |
  | UI design and templates | Designer    | In Progress | 14 Nov   |
  | Testing API endpoints   | QA          | Pending     | 15 Nov   |

* Add discussions under **Team → Discussions** for collaborative notes.

* Use **File Upload** to share code snippets or documents.

---

## 🧩 5️⃣ Agile and Scrum Board

* Use the **Tasks → Board View**:

  * Columns: *Backlog*, *In Progress*, *Testing*, *Done*
  * Drag & drop tasks between columns to simulate **Scrum sprints**.

Each sprint can be represented as a milestone (e.g., *Sprint 1 – Core Modules*).

---

## 🧩 6️⃣ Time Tracking, Cost Reporting & Budgeting

* Enable **Time Tracking** module.
* For each task:

  * Add “Estimated Hours” and “Actual Hours.”
* Cost reporting example:

  | Task      | Hours     | Rate | Cost (₹)  |
  | --------- | --------- | ---- | --------- |
  | Setup DB  | 3         | 400  | 1200      |
  | UI Design | 4         | 500  | 2000      |
  | Testing   | 2         | 400  | 800       |
  | **Total** | **9 hrs** | —    | **₹4000** |

Export reports from the **Reports → Time Tracking** section.

---

## 🧩 7️⃣ Bug Tracking

* Go to **Tasks → Add New Task → Category: Bug**
* Example Bugs:

  | Bug ID | Description                           | Type    | Priority |
  | ------ | ------------------------------------- | ------- | -------- |
  | #101   | Login page crashes                    | Runtime | High     |
  | #102   | Fee calculation error                 | Logic   | Medium   |
  | #103   | Search function not returning results | UI      | Low      |

Assign each bug to a developer, mark status, and track progress in the Scrum board.

---

## 🧩 8️⃣ Reporting & Analytics

* **Activity Stream** → Displays all project updates (new bugs, tasks, comments).
* **Reports Dashboard** → Displays task completion rate, time spent, and cost.

---

## 🧩 9️⃣ Team Collaboration Features

* **Discussions:** Team chat and threaded comments.
* **Documents:** Upload user manuals and reference files.
* **Wiki:** Maintain internal documentation.
* **Notifications:** Email and in-app alerts for assigned tasks.

---

# ⚙️ PART 3 — FEATURES SUMMARY

| Feature                           | Description                                |
| --------------------------------- | ------------------------------------------ |
| **Project Planning & Scheduling** | Calendar, milestones, and tasks            |
| **Product Roadmap**               | Define releases and track milestones       |
| **Agile / Scrum**                 | Kanban board for task movement             |
| **Time Tracking**                 | Track time and calculate cost              |
| **Collaboration**                 | Team chat, discussions, and wikis          |
| **Bug Tracking**                  | Manage issues with status and priority     |
| **Reporting**                     | Task completion, workload, and cost charts |
| **Permissions**                   | Role-based access for users and groups     |

---

# ⚖️ COMPARISON: OPEN ATRIUM vs REDMINE

| Feature             | **Open Atrium**                  | **Redmine**             |
| ------------------- | -------------------------------- | ----------------------- |
| Platform            | Drupal (PHP)                     | Ruby on Rails           |
| Hosting             | Self-hosted                      | Self-hosted / Cloud     |
| Interface           | Modern, modular                  | Classic web UI          |
| Task Management     | ✅ Yes                            | ✅ Yes                   |
| Agile/Scrum Boards  | ✅ Built-in                       | ✅ Via plugin            |
| Time Tracking       | ✅ Yes                            | ✅ Yes                   |
| Bug Tracking        | ✅ Integrated                     | ✅ Integrated            |
| File Sharing        | ✅ Built-in                       | ✅ Built-in              |
| Collaboration Tools | ✅ Wiki, Discussions              | ✅ Wiki, Forums          |
| Role-based Access   | ✅ Advanced                       | ✅ Standard              |
| Integrations        | ✅ Drupal, Mail, Git              | ✅ Git, SVN, CI          |
| Best For            | Non-technical teams, Enterprises | Developers, Agile teams |

✅ **Summary:**

* **Open Atrium** — Best for **team collaboration + project management**.
* **Redmine** — Best for **developers + issue tracking**.

---

# 📘 MARKDOWN REPORT FILE (`openatrium_demo.md`)

````markdown
# 🧩 Demonstration: Open Atrium – Open Source Project Management Tool

## 🎯 Aim
To demonstrate the use and features of **Open Atrium** for managing projects through planning, collaboration, and tracking tools.  
Compare it with other project management tools.

---

## 🧰 Tools Used
- **Open Atrium (Drupal 7-based CMS)**
- **MariaDB (Database)**
- **Docker for deployment**
- **Browser UI**

---

## ⚙️ Steps Performed

### 1️⃣ Installation via Docker
```bash
docker-compose up -d
````

Accessed via: [http://localhost:8081](http://localhost:8081)

### 2️⃣ Project Setup

* Created group: `Library Management System`
* Added milestones and tasks
* Defined team members (Admin, Dev, QA, Designer)

### 3️⃣ Agile / Scrum Workflow

* Used Task Board: `Backlog → In Progress → Testing → Done`
* Assigned tasks per sprint

### 4️⃣ Time Tracking and Costing

| Task     | Hours | Rate | Cost (₹) |
| -------- | ----- | ---- | -------- |
| Setup DB | 3     | 400  | 1200     |
| Testing  | 2     | 400  | 800      |

### 5️⃣ Bug Tracking

| ID   | Description        | Type    | Priority |
| ---- | ------------------ | ------- | -------- |
| #101 | Login page crash   | Runtime | High     |
| #102 | Fee miscalculation | Logic   | Medium   |

### 6️⃣ Collaboration Features

* Discussions for team communication
* File sharing and Wiki for documentation
* Notification alerts for changes

---

## 🧩 Key Features Demonstrated

| Feature          | Description                        |
| ---------------- | ---------------------------------- |
| Project Planning | Milestones, calendars              |
| Agile Management | Kanban & Scrum boards              |
| Time Tracking    | Log work hours and cost            |
| Bug Tracking     | Report, assign, and track issues   |
| Collaboration    | Wiki, files, chat                  |
| Reporting        | Task completion and cost summaries |

---

## ⚖️ Comparison: Open Atrium vs Redmine

| Feature        | Open Atrium         | Redmine          |
| -------------- | ------------------- | ---------------- |
| Platform       | Drupal-based        | Ruby-based       |
| Collaboration  | ✅ Discussions, Wiki | ✅ Wiki, Forum    |
| Bug Tracking   | ✅ Built-in          | ✅ Built-in       |
| Agile Board    | ✅ Yes               | ✅ Plugin         |
| Time Tracking  | ✅ Yes               | ✅ Yes            |
| Cost Reporting | ✅ Yes               | ✅ Limited        |
| Target Users   | Teams & Enterprises | Developers & PMs |

---

## ✅ Conclusion

**Open Atrium** offers a complete open-source solution for project management, combining **task tracking, Agile workflow, bug tracking, and collaboration tools** in one platform.
It’s ideal for organizations needing centralized **communication + management**, while **Redmine** excels in **technical project tracking**.

---

## 📚 References

* [Open Atrium Documentation](https://www.openatrium.com/)
* [Redmine Official Site](https://www.redmine.org/)
* [Drupal CMS Docs](https://www.drupal.org/)

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What is Open Atrium? | An open-source Drupal-based project management and collaboration platform. |
| What are its main features? | Project planning, Agile boards, discussions, bug tracking, time tracking. |
| What database does it use? | MySQL or MariaDB. |
| Which architecture is it based on? | LAMP (Linux, Apache, MySQL, PHP). |
| How to track bugs? | Through task module (bug category). |
| What’s the difference between Open Atrium and Redmine? | Atrium is more team-collaboration focused; Redmine is developer-oriented. |
| What is Agile in Open Atrium? | Scrum/Kanban boards for iterative progress. |
| Can Open Atrium be customized? | Yes, via Drupal modules and themes. |

---

Would you like me to include a **diagram (Markdown/PNG)** showing the **Open Atrium architecture** —  
**(Users → Project Spaces → Drupal Modules → Database)** — for your record/viva diagram page?
```
