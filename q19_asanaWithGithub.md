Excellent 🔥 — this is your **19th OSS practical**, which demonstrates integration between **Asana (Project Management)** and **GitHub (Version Control & Issue Tracking)** for managing an **open-source project**.

You’ll show how Asana helps with **planning, collaboration, Agile workflow, and progress tracking**, while GitHub handles **code management, commits, and issue tracking** — and how both work **together** to form a complete **online project management ecosystem**.

Finally, you’ll compare **Asana vs Phabricator** for your answer sheet.

---

# 🧩 PRACTICAL AIM

✅ Demonstrate the integration of **Asana + GitHub** for managing an open-source project.
✅ Show:

* Project planning & scheduling
* Product roadmap & release planning
* Task management & collaboration
* Agile & Scrum workflow
* Time tracking, cost reporting & budgeting
* Bug tracking linked to GitHub issues
  ✅ Compare Asana with Phabricator.

---

# 🧭 PART 1 — WHAT IS ASANA + GITHUB?

* **Asana** → Online project management platform used for planning, team collaboration, Agile boards, and progress tracking.
* **GitHub** → Cloud-based version control and software development platform used for code, pull requests, and issue tracking.

✅ Together:

* Developers **link GitHub commits, pull requests, and issues** directly to Asana tasks.
* Managers **track project progress** automatically from code activity.
* Everyone sees **who’s working on what, and what code has changed** — all in one place.

---

# ⚙️ PART 2 — TOOLS REQUIRED

| Tool                         | Purpose                              |
| ---------------------------- | ------------------------------------ |
| **Asana**                    | Project planning and task tracking   |
| **GitHub**                   | Source code hosting, version control |
| **Clockify/Harvest**         | Time tracking and cost management    |
| **GitHub-Asana Integration** | Links code activity to Asana tasks   |

---

# 🧩 PART 3 — DEMONSTRATION USING FOSS PROJECT

We’ll use this sample project:
📘 **“Library Management System” (Python)**
👉 GitHub: [https://github.com/mosabbir94/Library-Management-System](https://github.com/mosabbir94/Library-Management-System)

You’ll:

1. Plan and manage tasks in **Asana**
2. Track code changes and bugs using **GitHub**
3. Link both using the **Asana-GitHub integration**
4. Demonstrate Agile and team collaboration features.

---

# 🧰 PART 4 — SETUP AND CONFIGURATION

---

### ✅ Step 1: Create a New Project in Asana

1. Go to [https://asana.com](https://asana.com)
2. Sign in with Google or email
3. Create a workspace → **“Open Source Projects”**
4. Click **+ New Project** → choose **Board View (Kanban)**
5. Project name: `Library Management System`

---

### ✅ Step 2: Add Sections (Phases)

| Section         | Description                    |
| --------------- | ------------------------------ |
| 🧠 Planning     | Requirements, setup, and goals |
| 🧩 Development  | Core coding activities         |
| 🧪 Testing      | QA, bug fixing                 |
| 🐞 Bug Tracking | Link GitHub issues here        |
| 🚀 Deployment   | Final release and maintenance  |

---

### ✅ Step 3: Add Tasks & Assign Roles

Example tasks:

| Task                             | Assignee  | Section      | Due Date |
| -------------------------------- | --------- | ------------ | -------- |
| Setup Python virtual environment | Dev A     | Planning     | 10 Nov   |
| Implement book add/delete module | Dev B     | Development  | 11 Nov   |
| Fix login validation bug         | Dev C     | Bug Tracking | 12 Nov   |
| Prepare final release notes      | Team Lead | Deployment   | 15 Nov   |

Add details:

* Attach files/screenshots
* Add sub-tasks (e.g., test cases, documentation)
* Tag: `#feature`, `#bug`, `#release`

---

### ✅ Step 4: Integrate GitHub with Asana

1. Open your Asana project
2. Go to **Customize → + Add App → GitHub**
3. Click **Connect GitHub** → Authorize access
4. Choose repository (e.g., `Library-Management-System`)
5. Configure integration:

   * Auto-link Asana tasks in commit messages
   * Track pull requests & issues in Asana
   * Mention Asana task IDs in commit messages like:

     ```
     git commit -m "Fix login issue (#ASANA_TASK_URL)"
     ```

Now, whenever a developer commits or opens a pull request on GitHub, Asana updates automatically.

---

### ✅ Step 5: Agile / Scrum Workflow in Asana

* Switch to **Board View**
* Columns: `Backlog → In Progress → Code Review → Testing → Done`
* Move tasks between columns as work progresses.
* GitHub pull requests automatically move linked tasks from *In Progress* → *Review* → *Done*.

---

### ✅ Step 6: Time Tracking and Cost Reporting

Integrate **Clockify** or **Harvest**:

* Connect via “+ Add App → Clockify”
* Each team member logs time spent on each Asana task.
* Reports show total hours & cost per sprint.

Example:

| Task                | Hours | Cost (₹) |
| ------------------- | ----- | -------- |
| Book module feature | 5     | 1000     |
| Bug fix             | 2     | 400      |

---

### ✅ Step 7: Bug Tracking from GitHub

Use Asana to link GitHub issues:

* Create a section: **“Bug Tracking”**
* Add tasks:

  * “Fix issue #21 – Null pointer error”
  * “Resolve login failure – Issue #14”
* Link GitHub issue:

  * In task → Attach → **Add GitHub issue URL**
  * GitHub → Comment “Linked to Asana task: [task link]”

As bugs are closed in GitHub, Asana automatically updates task status.

---

### ✅ Step 8: Product Roadmap & Release Planning

Use **Timeline View** in Asana:

* Create milestones:

  * “Beta Release” – 12 Nov
  * “Final Release” – 15 Nov
* Link dependencies (Testing starts after Development)
* Color-code milestones for clarity

---

### ✅ Step 9: Reporting and Dashboard

In Asana:

* Go to **Dashboard tab**
* View:

  * Task completion %
  * Burndown chart
  * Active vs Completed bugs
  * Time spent per member

In GitHub:

* View commits, code frequency, and pull request trends.

---

### ✅ Step 10: Team Collaboration

* Team communicates via Asana comments
* Link GitHub commits to tasks
* Mention teammates using `@username`
* Assign ownership of bugs or features
* Discuss commits and PRs directly in Asana task threads.

---

# 🧩 PART 5 — FEATURES DEMONSTRATED

| Feature                           | Description                             |
| --------------------------------- | --------------------------------------- |
| **Project Planning & Scheduling** | Created roadmap & dependencies in Asana |
| **Product Roadmap**               | Milestones: Beta & Final release        |
| **Task Management**               | Assigned tasks & tracked progress       |
| **Agile / Scrum**                 | Board view for sprint workflow          |
| **Time Tracking**                 | Integrated Clockify for effort logging  |
| **Cost Reporting**                | Calculated developer cost/time reports  |
| **Bug Tracking**                  | Linked GitHub issues & Asana tasks      |
| **Team Collaboration**            | In-app comments & GitHub commit updates |

---

# ⚖️ PART 6 — COMPARISON: ASANA vs PHABRICATOR

| Feature         | **Asana (Online)**          | **Phabricator (Self-hosted)**           |
| --------------- | --------------------------- | --------------------------------------- |
| Hosting         | Cloud                       | Self-hosted                             |
| UI              | Modern & visual             | Developer-centric                       |
| Agile Boards    | ✅ Yes                       | ✅ Yes                                   |
| Task Management | ✅ Excellent                 | ✅ Excellent                             |
| Code Review     | ❌ External (GitHub)         | ✅ Built-in (Differential)               |
| Bug Tracking    | ✅ Via tasks & GitHub issues | ✅ Maniphest                             |
| Time Tracking   | ✅ Integrations (Clockify)   | ✅ Plugins available                     |
| Collaboration   | ✅ Comments + GitHub updates | ✅ Built-in chat (Conpherence)           |
| Reports         | ✅ Visual dashboards         | ✅ Text-based reports                    |
| Ease of Setup   | ✅ Easy                      | ❌ Complex                               |
| Cost            | Free (limited) / Paid       | Free (Open Source)                      |
| Best For        | Managers & non-dev teams    | Developers & internal engineering teams |

✅ **Summary:**

* **Asana + GitHub** → Best for **collaborative, cloud-based project management** with visual task boards and automation.
* **Phabricator** → Best for **technical teams** needing integrated code review and self-hosted control.

---

# 📘 PART 7 — MARKDOWN FILE: `asana_github_integration_demo.md`

---

```markdown
# 🧩 Demonstration: Asana with GitHub – Online Project Management Tool Integration

## 🎯 Aim
To demonstrate the use and integration of **Asana** (project management) with **GitHub** (code repository and issue tracking) for managing open-source projects.

---

## 🧰 Tools Used
- **Asana** – Task & project management  
- **GitHub** – Version control & issue tracking  
- **Clockify/Harvest** – Time tracking and cost reporting  
- **Asana-GitHub Integration App**

---

## ⚙️ Steps Performed

### 1️⃣ Project Setup
- Created Asana project: *Library Management System*
- Added sections: Planning, Development, Testing, Bugs, Deployment
- Added tasks, assigned developers, and set due dates

### 2️⃣ GitHub Integration
- Added GitHub app in Asana via “Customize → + Add App → GitHub”
- Authorized GitHub repository: `Library-Management-System`
- Linked Asana tasks to commits, PRs, and issues
- Added commit messages with task URLs

### 3️⃣ Project Planning & Scheduling
- Used Timeline view for dependencies & release milestones
- Milestones: “Beta Release” (12 Nov), “Final Release” (15 Nov)

### 4️⃣ Agile & Scrum
- Used Kanban board: Backlog → In Progress → Review → Done
- GitHub PR merges automatically update Asana tasks

### 5️⃣ Bug Tracking
- Created bug section
- Linked GitHub issues (e.g., #21, #14) to tasks
- Closed bugs in GitHub → updates reflected in Asana

### 6️⃣ Time Tracking & Cost Reporting
- Integrated Clockify for tracking hours
- Created custom fields for “Time (hrs)” and “Cost (₹)”
- Generated summary reports by user and sprint

### 7️⃣ Team Collaboration
- Used task comments for discussions
- @mentioned team members for updates
- GitHub commits and PRs reflected automatically in Asana

---

## 🧩 Key Features Demonstrated

| Feature | Description |
|----------|-------------|
| Project Planning | Task scheduling and dependencies |
| Product Roadmap | Defined milestones and release timeline |
| Task Management | Created and assigned project tasks |
| Agile / Scrum | Used Kanban board for sprint tracking |
| Bug Tracking | Linked GitHub issues for fixes |
| Time Tracking | Logged time with Clockify |
| Cost Reporting | Calculated cost based on hours |
| Collaboration | Asana comments + GitHub updates |
| Reporting | Dashboard metrics for task progress |

---

## ⚖️ Comparison: Asana vs Phabricator

| Feature | **Asana (Cloud)** | **Phabricator (Self-hosted)** |
|----------|--------------------|-------------------------------|
| Hosting | Cloud (SaaS) | Self-hosted (PHP/MySQL) |
| Code Review | ❌ External (via GitHub) | ✅ Built-in |
| Bug Tracking | ✅ Via tasks & GitHub issues | ✅ Maniphest |
| Agile Boards | ✅ Yes | ✅ Yes |
| Team Collaboration | ✅ Yes | ✅ Yes |
| Time Tracking | ✅ Integrations | ✅ Plugins |
| Reporting | ✅ Visual Dashboards | ✅ Text Reports |
| Ease of Setup | ✅ Simple | ❌ Complex |
| Cost | Free / Paid Plans | Free (Open Source) |
| Target Users | Managers, distributed teams | Developers, internal teams |

---

## ✅ Conclusion
The integration of **Asana with GitHub** provides a seamless workflow for managing open-source projects.  
- Asana handles **planning, task management, and Agile sprints**  
- GitHub manages **code, pull requests, and issues**  
Together, they deliver complete project visibility, improved collaboration, and automatic progress tracking.

Compared to **Phabricator**, this combo offers a **modern, visual, cloud-based solution** with simpler setup and real-time integration with GitHub’s development ecosystem.

---

## 📚 References
- [Asana GitHub Integration Guide](https://asana.com/apps/github)
- [Clockify Integration](https://clockify.me/integrations/asana)
- [Phabricator Documentation](https://phacility.com/phabricator/)
- [Open Source Project Used](https://github.com/mosabbir94/Library-Management-System)
```

---

# 💡 Viva / Exam Quick Recap

| Question                         | Answer                                                                        |
| -------------------------------- | ----------------------------------------------------------------------------- |
| What is Asana?                   | A cloud-based project management tool.                                        |
| Why integrate Asana with GitHub? | To connect project tasks with commits, issues, and PRs automatically.         |
| What’s Agile in Asana?           | Using Kanban boards for sprint progress tracking.                             |
| How do you track time and cost?  | With integrations like Clockify or Harvest.                                   |
| What is a product roadmap?       | A timeline for project milestones and releases.                               |
| How are bugs managed?            | Through GitHub issues linked to Asana tasks.                                  |
| Compare Asana with Phabricator.  | Asana = Visual & cloud-based; Phabricator = Developer-oriented & self-hosted. |

---

Would you like me to create a **diagram (Markdown or PNG)** showing the workflow
→ **GitHub (code)** → **Asana (tasks)** → **Clockify (time)** → **Reports (progress dashboard)**
so you can paste it in your practical report for better visualization?
