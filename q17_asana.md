Perfect 👍 — this is your **17th OSS Practical**, and it’s about demonstrating the **online project management tool — ASANA**.

This practical covers both **project management** and **software team collaboration**, applied on a **FOSS project** (like a GitHub project).

You’ll show how **Asana** helps manage open-source software development — from **planning and scheduling** to **bug tracking and Agile workflows**, and then **compare it with Phabricator** (an open-source alternative).

---

# 🧩 PRACTICAL AIM

✅ Demonstrate the use/features of **Asana** for managing software projects (FOSS).
✅ Show practical workflows for:

* Project planning & scheduling
* Product roadmap & release planning
* Task management & collaboration
* Agile/Scrum boards
* Time tracking, cost, and budgeting
* Bug tracking
  ✅ Compare **Asana vs Phabricator**.

---

# 🧭 PART 1 — WHAT IS ASANA?

**Asana** is a **web-based project management tool** designed for **task coordination**, **timeline tracking**, and **team collaboration**.
It is used by software teams to organize code projects, assign work, and track progress in Agile sprints.

---

## 🧠 Key Features of Asana

| Feature                  | Description                                                             |
| ------------------------ | ----------------------------------------------------------------------- |
| **Project Planning**     | Create and manage project milestones, deadlines, and dependencies.      |
| **Task Management**      | Assign tasks, set due dates, track completion.                          |
| **Team Collaboration**   | Add members, comment, attach files, and track progress.                 |
| **Roadmaps & Releases**  | Use timeline view to plan product releases.                             |
| **Agile & Scrum**        | Sprint boards (Kanban), backlog management, burndown tracking.          |
| **Bug Tracking**         | Create issues/bugs as tasks, assign to devs, track resolution.          |
| **Time Tracking & Cost** | Integration with tools like Harvest/Clockify for reporting and budgets. |
| **Reports & Dashboards** | Visual progress tracking, charts, and productivity stats.               |

---

# 🧩 PART 2 — DEMONSTRATION: MANAGING A FOSS PROJECT IN ASANA

Let’s use an example FOSS project:

> 🧱 **“Library Management System” (Python)**
> [https://github.com/mosabbir94/Library-Management-System](https://github.com/mosabbir94/Library-Management-System)

We’ll use Asana to plan, track, and manage this project.

---

## 🧰 Step-by-Step Setup & Demonstration

---

### ✅ Step 1: Create an Asana Account

1. Go to [https://asana.com](https://asana.com)
2. Click **“Get Started” → “Sign up with Google”** (or email)
3. Create a free workspace → name it **“FOSS Projects”**

---

### ✅ Step 2: Create a New Project

1. Click **“+ New Project” → “Blank Project”**
2. Project Name: `Library Management System`
3. Choose layout:

   * **List View** → Task list
   * **Board View** → Kanban (Agile-style)

---

### ✅ Step 3: Add Sections / Phases

Create sections for **software lifecycle stages**:

| Section        | Description                       |
| -------------- | --------------------------------- |
| 🧠 Planning    | Define project goals and features |
| 🧩 Development | Coding & module implementation    |
| 🧪 Testing     | QA, Bug Fixes                     |
| 🚀 Deployment  | Release stage                     |
| 🔄 Maintenance | Updates and support               |

---

### ✅ Step 4: Add Tasks and Assign Members

Example Tasks:

| Task                                     | Assignee | Due Date | Section     |
| ---------------------------------------- | -------- | -------- | ----------- |
| Setup Python environment                 | Dev A    | 10 Nov   | Development |
| Implement Book Add/Delete module         | Dev B    | 12 Nov   | Development |
| Fix issue #12 (Null pointer in add_book) | Dev C    | 13 Nov   | Testing     |
| Write user documentation                 | Writer   | 15 Nov   | Deployment  |

You can:

* Set **priority**
* Attach files
* Add **GitHub issue links**
* Comment and @mention teammates

---

### ✅ Step 5: Project Planning and Roadmap

Switch to **Timeline View** (Gantt chart style):

* Define **dependencies** (e.g., Testing starts after Development)
* Set **milestones** (e.g., “v1.0 Beta Release”)
* Assign start and due dates → this becomes your **Product Roadmap**

---

### ✅ Step 6: Use Agile / Scrum Board

Switch to **Board View (Kanban)**

Columns:

* 🧩 Backlog
* 🔨 In Progress
* 🧪 Testing
* ✅ Done

Move tasks across columns as work progresses.
This mimics **Scrum Sprint boards**.

---

### ✅ Step 7: Time Tracking and Budgeting

Asana integrates with **Harvest** or **Clockify**:

* Each task can log time spent (e.g., 2h 30m)
* You can set **hourly cost rates**
* Generate **cost & effort reports** for budgeting

---

### ✅ Step 8: Bug Tracking on FOSS Code

* Create a new section → “Bugs”
* Add tasks like:

  * “Fix crash when ISBN missing”
  * “Add validation for member email”
* Attach related GitHub issue links.
* Assign developers to fix them.

Asana thus doubles as a **bug tracker** for open-source projects.

---

### ✅ Step 9: Reporting & Code Quality Dashboard

Use **Dashboard view** → visualize:

* Tasks completed
* Bugs resolved
* Cost/time reports
* Sprint velocity
* Progress over weeks

---

### ✅ Step 10: Team Collaboration

Team members can:

* Comment on tasks (`@user`)
* Attach screenshots or code snippets
* Use **Inbox/Activity Feed** to follow updates
* Add **status updates** (“Sprint 1: 80% complete”)

---

# 🧩 PART 3 — HOW ASANA SUPPORTS PROJECT MANAGEMENT

| Activity               | How Asana Helps                    |
| ---------------------- | ---------------------------------- |
| **Project Planning**   | Timeline, milestones, dependencies |
| **Scheduling**         | Due dates and reminders            |
| **Product Roadmap**    | Timeline & milestone tracking      |
| **Agile/Scrum**        | Boards, sprints, backlog           |
| **Bug Tracking**       | Tasks with tags like “bug”         |
| **Team Collaboration** | Comments, mentions, file sharing   |
| **Time Tracking**      | Integration with Harvest/Clockify  |
| **Cost Reporting**     | Billing rate + logged time         |
| **Progress Tracking**  | Dashboard, charts, and reports     |

---

# ⚖️ PART 4 — COMPARISON: ASANA vs PHABRICATOR

| Feature        | **Asana (Online)**                    | **Phabricator (Self-hosted)**                       |
| -------------- | ------------------------------------- | --------------------------------------------------- |
| Type           | Cloud-based Project & Task Management | Open-source Project Management and Code Review Tool |
| Hosting        | SaaS (No setup)                       | Self-hosted (needs PHP/MySQL setup)                 |
| User Interface | Modern, drag-and-drop                 | Developer-oriented                                  |
| Agile Support  | ✅ Kanban, Scrum Boards                | ✅ Workboards                                        |
| Bug Tracking   | ✅ Tasks as issues                     | ✅ Integrated Maniphest                              |
| Code Review    | ❌ (Integrate via GitHub)              | ✅ Built-in Differential tool                        |
| Collaboration  | ✅ Comments, files, chat               | ✅ Discussions, reviews                              |
| Time Tracking  | ✅ (via integrations)                  | ✅ (extensions available)                            |
| Reporting      | ✅ Visual dashboards                   | ✅ Text-based reports                                |
| Ease of Setup  | ✅ Simple (Cloud)                      | ❌ Complex (Server-based)                            |
| Cost           | Free (limited) / Paid                 | Free (Open Source)                                  |
| Best For       | General software teams                | Developer-heavy OSS projects                        |

✅ **Summary:**

* **Asana** is perfect for **non-technical team collaboration**, planning, and Agile project tracking.
* **Phabricator** is ideal for **developer-oriented workflows**, including **code reviews and bug tracking** in self-hosted environments.

---

# 🧩 PART 5 — MARKDOWN FILE: `asana_demo.md`

---

```markdown
# 🧩 Demonstration: Asana – Online Project Management Tool

## 🎯 Aim
To demonstrate the use and features of **Asana**, an online project management tool, for planning, scheduling, task management, Agile workflows, time tracking, and bug tracking on a FOSS project.

---

## 🧰 Tools Used
- **Asana** (https://asana.com)
- **GitHub** (FOSS Project)
- **Clockify/Harvest** for time tracking (optional)

---

## 🧭 Demonstration Steps

### 1️⃣ Setup
- Signed up on Asana
- Created organization: *FOSS Projects*
- Imported open-source project: *Library Management System*

### 2️⃣ Project Planning
- Defined project phases: Planning, Development, Testing, Deployment
- Added milestones and dependencies
- Used **Timeline View** to visualize roadmap

### 3️⃣ Task Management
- Added tasks and assigned members
- Set deadlines, tags, and priorities
- Used **Board View (Kanban)** for Agile workflow

### 4️⃣ Agile & Scrum
- Created sprints with backlog and in-progress items
- Used task movement to represent sprint progress

### 5️⃣ Time Tracking and Cost
- Integrated Clockify to log hours spent
- Generated time and cost reports

### 6️⃣ Bug Tracking
- Added a “Bugs” section with FOSS code issues
- Assigned developers, set due dates
- Linked GitHub issues for context

### 7️⃣ Reporting & Dashboard
- Viewed completion metrics, charts, and workload reports
- Visualized project health in real time

---

## 🧩 Features Demonstrated

| Feature | Description |
|----------|-------------|
| Project Planning | Create milestones, timelines |
| Product Roadmap | Plan releases using Gantt charts |
| Task Management | Assign, prioritize, track tasks |
| Team Collaboration | Comments, mentions, and attachments |
| Agile & Scrum | Kanban boards and sprint management |
| Time Tracking | Integration with Clockify or Harvest |
| Cost Reporting | Estimate hours and cost |
| Bug Tracking | Track and fix issues from open-source code |
| Reports & Dashboards | Visual project progress tracking |

---

## ⚖️ Comparison: Asana vs Phabricator

| Feature | **Asana (Online)** | **Phabricator (Open Source)** |
|----------|--------------------|-------------------------------|
| Hosting | Cloud | Self-hosted |
| Task Management | ✅ Excellent | ✅ Excellent |
| Code Review | ❌ (via GitHub) | ✅ Built-in |
| Agile Boards | ✅ Yes | ✅ Yes |
| Bug Tracking | ✅ Yes | ✅ Yes (Maniphest) |
| Collaboration | ✅ Yes | ✅ Yes |
| Time Tracking | ✅ Integration | ✅ Plugins |
| Reports | ✅ Visual Dashboards | ✅ Text-based |
| Ease of Setup | ✅ Easy | ❌ Requires configuration |
| Best For | Teams and managers | Developers and maintainers |

✅ **Summary:**  
Asana is ideal for **collaborative project management**, while Phabricator provides **integrated developer tools** for **code review and bug tracking**.

---

## ✅ Conclusion
Asana provides a **comprehensive cloud-based project management environment** supporting **planning, scheduling, Agile methodology, time tracking, and bug management**.  
Its simplicity, collaboration features, and integration with GitHub make it ideal for **open-source software teams**.  
Compared to Phabricator, Asana focuses more on **usability and visual management**, while Phabricator focuses on **developer-oriented processes**.

---

## 📚 References
- [Asana Official Website](https://asana.com/)
- [Phabricator Documentation](https://phacility.com/phabricator/)
- [Clockify Integration Guide](https://clockify.me/integrations/asana)
- [Asana for Developers](https://developers.asana.com/docs/)
- [Open Source Project Used](https://github.com/mosabbir94/Library-Management-System)
```

---

# 💡 Viva / Exam Quick Recap

| Question                         | Answer                                                                                       |
| -------------------------------- | -------------------------------------------------------------------------------------------- |
| What is Asana?                   | A cloud-based project and task management tool.                                              |
| Is Asana open source?            | No, but it’s free for small teams.                                                           |
| What can you do in Asana?        | Plan, track, and manage projects using timelines and boards.                                 |
| What is a Kanban board?          | A visual task-tracking board used in Agile methodology.                                      |
| Does Asana support bug tracking? | Yes, via tasks or integrations.                                                              |
| How does Asana help Agile teams? | Provides sprints, boards, and progress visualization.                                        |
| Compare Asana and Phabricator.   | Asana is visual & team-oriented; Phabricator is developer-focused with code review features. |

---

Would you like me to add a **workflow diagram** (in Markdown or PNG-ready format) showing how **Asana integrates with GitHub and time tracking tools** (useful for your practical record visuals)?
