Excellent 👍 — this is your **28th OSS practical**, and it’s one of the most important ones because it uses a **professional-grade online bug tracking and project management tool — JIRA (by Atlassian)**.

This practical will help you **demonstrate how Jira is used in real-world software engineering for bug tracking, project planning, and quality assurance**, and then **compare it with other open-source bug tracking tools** like **MantisBT, Bugzilla, or DoneDone**.

---

# 🧩 PRACTICAL AIM

✅ Demonstrate the **use and features of Jira** for **bug tracking and project management**.
✅ Track at least **three bugs** (real or simulated) in an **open-source project**.
✅ Compare Jira with another bug tracking tool.
✅ Explain how bug tracking improves code quality.

---

# 🧠 THEORY

### 🔹 What is Jira?

**Jira** is an **online issue tracking and project management tool** developed by **Atlassian**.
Originally designed for **bug tracking**, it is now a complete **Agile project management suite**.

It’s widely used by:

* Software development teams
* QA and Testing teams
* Agile/Scrum-based project environments

🌐 Website: [https://www.atlassian.com/software/jira](https://www.atlassian.com/software/jira)

---

# ⚙️ FEATURES OF JIRA

| Category                     | Features                                          |
| ---------------------------- | ------------------------------------------------- |
| **Bug Tracking**             | Create, assign, prioritize, and resolve bugs      |
| **Agile Project Management** | Scrum boards, Kanban boards, Sprints              |
| **Custom Workflows**         | Define bug lifecycle (To Do → In Progress → Done) |
| **Integration**              | GitHub, Bitbucket, Jenkins, Slack                 |
| **Reports & Analytics**      | Burndown charts, bug density, velocity            |
| **Notifications**            | Email and in-app notifications                    |
| **User Roles**               | Admin, Developer, Tester, Viewer                  |

---

# ⚙️ PART 1 — SETTING UP JIRA

## 🧰 Step 1: Create a Jira Account

1. Go to [https://www.atlassian.com/software/jira](https://www.atlassian.com/software/jira)
2. Click **Try for free → Jira Software (Cloud)**.
3. Sign up with your email or Google account.
4. Once your workspace is created, your project URL will look like:

   ```
   https://yourteam.atlassian.net/
   ```

---

## 🧰 Step 2: Create a New Project

1. Click **Projects → Create Project**
2. Choose template: **Bug Tracking** or **Scrum Software Project**
3. Name it: `Library Management System` (example)
4. Key: `LMS`
5. Click **Create Project**

✅ Your dashboard now shows:

* Backlog
* Board
* Issues
* Reports

---

# 🧩 PART 2 — SELECT OPEN-SOURCE PROJECT & IDENTIFY BUGS

Let’s use an open-source project as an example:

📘 **Project:** Student Management System (Python)
🔗 [https://github.com/abhay518/Student-Management-System](https://github.com/abhay518/Student-Management-System)

Download or clone it:

```bash
git clone https://github.com/abhay518/Student-Management-System.git
```

Now analyze the code or run it locally to identify bugs.

---

## 🐞 Identify Three Bugs

| Bug ID | Description                            | Type           | Severity | Fix / Action                     |
| ------ | -------------------------------------- | -------------- | -------- | -------------------------------- |
| #LMS-1 | Login form accepts empty username      | Validation Bug | High     | Add input validation in login.py |
| #LMS-2 | Wrong total fee calculation in billing | Logic Bug      | Medium   | Correct formula in fee.py        |
| #LMS-3 | Add “Search Student by ID” feature     | Enhancement    | Low      | Implement new feature in main.py |

---

# ⚙️ PART 3 — BUG TRACKING IN JIRA

---

## 🧩 Step 1: Create Issues (Bugs)

Go to your Jira project dashboard → **Create Issue**
For each bug:

| Field       | Example Value                                 |
| ----------- | --------------------------------------------- |
| Project     | Library Management System                     |
| Issue Type  | Bug                                           |
| Summary     | Login form accepts empty username             |
| Description | The form does not validate empty input fields |
| Priority    | High                                          |
| Assignee    | Developer A                                   |
| Reporter    | Tester                                        |
| Labels      | UI, Backend                                   |
| Status      | To Do                                         |

Click **Create** — repeat for all 3 bugs.

---

## 🧩 Step 2: Use Workflow

Typical Jira bug lifecycle:

```
To Do → In Progress → In Review → Done
```

As the developer works on bugs, they can **drag issues** between stages on the **Kanban Board**.

---

## 🧩 Step 3: Add Comments and Attachments

Each issue allows:

* Screenshots or code snippets
* Developer comments (e.g., “Fixed in commit xyz123”)
* Tester verification status

---

## 🧩 Step 4: Track Progress on Board

Go to **Board → Active Sprint View**
Here you can visualize:

* To Do (Pending Bugs)
* In Progress (Being fixed)
* Done (Closed)

✅ Move issues by drag-and-drop as they progress.

---

## 🧩 Step 5: Generate Reports

Go to **Reports → Issue Statistics / Burndown Chart**
You can view:

* Bugs per developer
* Average time to fix
* Remaining unresolved issues

---

# 🧩 PART 4 — HOW BUG TRACKING IMPROVES CODE QUALITY

| Aspect                     | Improvement                                |
| -------------------------- | ------------------------------------------ |
| **Transparency**           | Every issue is visible to the whole team   |
| **Accountability**         | Each bug has an assignee and deadline      |
| **Prioritization**         | Critical bugs are fixed first              |
| **Testing Feedback**       | QA testers directly report issues          |
| **Continuous Improvement** | Past data improves future releases         |
| **Documentation**          | All bugs and fixes are logged historically |

✅ Result: Fewer regressions, better maintainability, and higher customer satisfaction.

---

# ⚖️ COMPARISON: **JIRA vs MANTISBT**

| Feature          | **Jira**                           | **MantisBT (Open Source)** |
| ---------------- | ---------------------------------- | -------------------------- |
| Platform         | Cloud / On-premise                 | Self-hosted (PHP/MySQL)    |
| User Interface   | Modern, drag-and-drop              | Basic, classic             |
| Agile Support    | Built-in Scrum/Kanban              | Basic project view         |
| Reporting        | Advanced charts & dashboards       | Basic summary reports      |
| Custom Workflows | Highly flexible                    | Limited                    |
| Integrations     | GitHub, Slack, Jenkins, Confluence | GitHub (manual), email     |
| Notifications    | Real-time                          | Email-based                |
| Target Users     | Enterprise & Dev teams             | Small teams & testers      |
| Licensing        | Proprietary (Free tier available)  | Fully open-source          |

✅ **Summary:**

* **Jira** = best for **large teams**, rich UI, and Agile workflow.
* **MantisBT** = best for **lightweight bug tracking**, self-hosted, open-source.

---

# 📘 MARKDOWN REPORT FILE (`jira_demo.md`)

```markdown
# 🧩 Demonstration: Jira – Online Bug Tracking and Project Management Tool

## 🎯 Aim
To demonstrate the use and features of **Jira** for bug tracking and project management using an open-source project.  
Also, to compare Jira with another bug tracking tool and explain how bug tracking improves code quality.

---

## 🧰 Tools Used
- **Jira Cloud (Atlassian)** – Bug Tracking & Project Management
- **Open-source Project:** Student Management System (Python)
- **Web Browser**

---

## ⚙️ Steps Performed

### 1️⃣ Setup Jira Account
- Created account on [https://www.atlassian.com/software/jira](https://www.atlassian.com/software/jira)
- Created project: `Library Management System`
- Selected template: *Bug Tracking / Scrum*

---

### 2️⃣ Identified Bugs
| Bug ID | Description | Type | Severity |
|--------|--------------|------|-----------|
| #LMS-1 | Login accepts empty username | Validation | High |
| #LMS-2 | Incorrect fee calculation | Logic | Medium |
| #LMS-3 | Add search feature | Enhancement | Low |

---

### 3️⃣ Created Issues in Jira
Each bug added as an issue with:
- Summary  
- Description  
- Priority  
- Assignee  
- Status (To Do / In Progress / Done)

---

### 4️⃣ Workflow Used
```

To Do → In Progress → In Review → Done

```

Used **Kanban Board** to visualize workflow and progress.

---

### 5️⃣ Reporting
- Used **Issue Statistics** report to analyze open vs closed bugs.
- Used **Burndown Chart** for progress visualization.
- Generated weekly **Bug Summary Report**.

---

## 🧩 How Bug Tracking Improves Code Quality

| Aspect | Benefit |
|--------|----------|
| Visibility | Everyone knows what’s broken and who’s fixing it |
| Accountability | Each bug is assigned to a developer |
| Prioritization | High-impact bugs fixed first |
| Continuous Improvement | Every bug teaches developers better design |
| Documentation | History of issues helps prevent regressions |

---

## ⚖️ Comparison: Jira vs MantisBT
| Feature | Jira | MantisBT |
|----------|------|-----------|
| Type | Cloud-based | Open-source, self-hosted |
| UI | Modern, Agile-ready | Basic interface |
| Workflow | Customizable | Fixed |
| Integrations | GitHub, Slack, Jenkins | Limited |
| Reporting | Advanced dashboards | Simple summaries |
| Target User | Large/Agile Teams | Small QA Teams |

✅ **Conclusion:**  
Jira offers a **powerful, visual, and collaborative** bug tracking environment suitable for Agile and enterprise projects, while MantisBT is ideal for smaller open-source teams.

---

## ✅ Conclusion
Through Jira, we demonstrated:
- Creating and managing bug reports  
- Tracking workflow and progress  
- Generating analytical reports  
- Understanding how bug tracking enhances software quality  

**Bug tracking ensures better communication, accountability, and continuous code improvement.**

---

## 📚 References
- [Atlassian Jira Documentation](https://support.atlassian.com/jira-software-cloud/)
- [MantisBT Official Site](https://www.mantisbt.org/)
- [GitHub Open Source Project](https://github.com/abhay518/Student-Management-System)
```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question                                    | Answer                                                                         |
| ------------------------------------------- | ------------------------------------------------------------------------------ |
| What is Jira?                               | An online bug tracking and project management tool by Atlassian.               |
| What is a bug tracking tool?                | Software used to record, assign, and monitor defects in code.                  |
| Name some bug tracking tools.               | Jira, MantisBT, Bugzilla, DoneDone, YouTrack.                                  |
| What is the Jira workflow?                  | To Do → In Progress → In Review → Done.                                        |
| How does Jira help QA teams?                | Centralized bug tracking, assignment, and status tracking.                     |
| Compare Jira and MantisBT.                  | Jira is cloud-based and enterprise-grade; MantisBT is self-hosted and simpler. |
| How does bug tracking improve code quality? | Ensures visibility, accountability, prioritization, and documentation.         |
| Is Jira open source?                        | No, it’s proprietary (but offers a free tier for small teams).                 |
| Can Jira integrate with GitHub?             | Yes, for automatic issue updates.                                              |

---

Would you like me to include a **diagram (Markdown or PNG)** showing **Jira’s workflow (Bug lifecycle + team interaction)** — i.e., how **Tester → Developer → Reviewer → QA → Closed**? It’s perfect for your practical record and viva page.
    