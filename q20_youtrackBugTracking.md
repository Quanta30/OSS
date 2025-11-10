Perfect 💪 — this is your **20th OSS Practical**, and it’s about demonstrating the **Bug Tracking and Management Tool — YouTrack** by JetBrains.

This practical is extremely relevant for **software quality management** — you’ll show how to **report, assign, track, and fix bugs** in an open-source project using **YouTrack**, and then explain **how bug tracking and code reviews improve code quality**.

You’ll also **compare bug tracking and code review processes**, and mention **three real example bugs** (you can take from any open-source repo, like a small Python or Java project).

---

# 🧩 PRACTICAL AIM

✅ Demonstrate the use and features of **YouTrack** (JetBrains) for bug tracking and project management.
✅ Take a small open-source project and log at least **three bugs** or feature changes.
✅ Explain **how bug tracking differs from code review**, and how both improve software quality.

---

# 🧠 WHAT IS YOUTRACK?

**YouTrack** is an **online issue and bug tracking tool** developed by **JetBrains** (same company that makes IntelliJ IDEA, PyCharm, etc.).

It’s used by software teams to:

* Track bugs and issues
* Manage tasks & Agile workflows
* Plan releases
* Assign and prioritize work
* Integrate with GitHub, GitLab, Bitbucket, Jenkins, etc.

---

# ⚙️ PART 1 — TOOL SETUP

## 🧰 Requirements

* A **JetBrains Account** (free)
* Access to **YouTrack Cloud**: [https://www.jetbrains.com/youtrack/](https://www.jetbrains.com/youtrack/)
* A **FOSS project** (e.g., from GitHub)

Example Project:
📘 **Student Management System (Python)**
[https://github.com/abhay518/Student-Management-System](https://github.com/abhay518/Student-Management-System)

---

# 🧭 PART 2 — CREATE AND CONFIGURE YOUTRACK PROJECT

### ✅ Step 1: Create an Account

1. Go to [https://www.jetbrains.com/youtrack/](https://www.jetbrains.com/youtrack/)
2. Click **Start Free Trial → Cloud Version**
3. Sign in using Google or JetBrains ID
4. Create a workspace: `OpenSourceProjects`

---

### ✅ Step 2: Create a New Project

1. Click **Projects → New Project**
2. Project name: `Student Management System`
3. Template: **Agile Project (Scrum/Kanban)**
4. Add members:

   * Team Lead
   * Developer 1
   * Tester

---

### ✅ Step 3: Configure Project Board

* Columns: `To Do → In Progress → Testing → Done`
* Add workflows:

  * “Fix on commit” integration (optional)
  * Notifications on status change

---

# 🧩 PART 3 — DEMONSTRATION USING FOSS CODE

Take the open-source Python project and identify **three bugs** or enhancement ideas.

### Example Bugs Found:

| Bug ID | Description                                       | Bug Type          | Severity |
| ------ | ------------------------------------------------- | ----------------- | -------- |
| #1     | Login form doesn’t validate empty username        | Logic Bug         | Major    |
| #2     | Wrong calculation of total fees in billing module | Calculation Error | Critical |
| #3     | Feature request: Add “Search Student” option      | Enhancement       | Minor    |

---

### ✅ Step 4: Log Bugs in YouTrack

In YouTrack:

1. Click **Issues → New Issue**
2. Fill in details:

   * **Summary**: “Login validation error”
   * **Description**: “Login form allows blank username input without warning.”
   * **Project**: `Student Management System`
   * **Type**: Bug
   * **Priority**: Major
   * **Assignee**: Developer 1
   * **Attach Screenshot / Code snippet**
3. Repeat for all three bugs.

---

### ✅ Step 5: Assign and Track Bugs

1. Assign each issue to a developer.
2. Developer updates **status** → “In Progress”.
3. Once fixed, tester sets it to **Testing**, and then **Closed**.

Workflow Example:

```
New → In Progress → Fixed → Verified → Closed
```

---

### ✅ Step 6: View Project Board

* Switch to **Agile Board View** in YouTrack.
* Each bug/task appears as a card.
* Move bugs through workflow stages using drag-and-drop.

---

### ✅ Step 7: Reporting and Metrics

In YouTrack:

* Click **Reports → Issue Distribution** or **Cumulative Flow**
* Visualize:

  * Bugs by type (logic, syntax, UI)
  * Team workload
  * Bug fix rate
  * Resolution time

---

# 🧩 PART 4 — KEY FEATURES OF YOUTRACK

| Feature                | Description                                                          |
| ---------------------- | -------------------------------------------------------------------- |
| **Issue Tracking**     | Log, assign, and resolve bugs efficiently                            |
| **Custom Workflows**   | Define custom issue life cycles                                      |
| **Agile Boards**       | Kanban/Scrum view for sprint management                              |
| **Integration**        | Works with GitHub, GitLab, Bitbucket                                 |
| **Automation**         | Auto-assign tasks, fix-on-commit                                     |
| **Reporting**          | Issue metrics, time spent, burndown charts                           |
| **Team Collaboration** | Comments, mentions, attachments                                      |
| **Search Queries**     | Query language to filter issues (like `#Bug AND Priority: Critical`) |
| **Knowledge Base**     | Centralized wiki for documentation                                   |

---

# 🧩 PART 5 — HOW BUG TRACKING IMPROVES CODE QUALITY

| Benefit                     | Explanation                                               |
| --------------------------- | --------------------------------------------------------- |
| **Accountability**          | Each bug is tracked with an owner and deadline            |
| **Transparency**            | Team knows what’s being fixed and when                    |
| **History & Documentation** | Keeps records of old bugs and fixes                       |
| **Prioritization**          | Helps focus on high-impact issues first                   |
| **Continuous Improvement**  | Trends in bug reports show weak areas in the code         |
| **Better Testing**          | Clear reproduction steps improve QA accuracy              |
| **Collaboration**           | Developers, testers, and managers communicate efficiently |

---

# ⚖️ PART 6 — CODE REVIEW VS BUG TRACKING

| Aspect           | **Code Review**                             | **Bug Tracking**                          |
| ---------------- | ------------------------------------------- | ----------------------------------------- |
| **Focus**        | Evaluating new code changes before merging  | Tracking defects and feature requests     |
| **Goal**         | Prevent new bugs from entering the codebase | Fix existing bugs already in the codebase |
| **Performed by** | Peers or senior developers                  | Testers, developers, project managers     |
| **When used**    | During pull requests / before merge         | After testing or during use               |
| **Tool Example** | GitHub PR reviews, Gerrit, Phabricator      | YouTrack, Jira, MantisBT                  |
| **Improves**     | Code readability, maintainability           | Product stability and reliability         |
| **Output**       | Code feedback and merge approval            | Bug reports and patch tracking            |
| **Integration**  | SCM tools (Git, GitHub)                     | QA and issue management tools             |

✅ **Together:**

* Code Review → *Prevention* (before bugs occur)
* Bug Tracking → *Correction* (after bugs occur)

Both are essential for maintaining **high-quality, secure, and maintainable software**.

---

# 🧩 PART 7 — MARKDOWN REPORT FILE (`youtrack_demo.md`)

---

```markdown
# 🧩 Demonstration: YouTrack – Online Bug Tracking and Management Tool

## 🎯 Aim
To demonstrate the use and features of **YouTrack** for bug tracking and management using an open-source project, and to compare the **bug tracking process** with **code review**.

---

## 🧰 Tools Used
- **YouTrack Cloud** (JetBrains)
- **GitHub Repository** – Student Management System (Python)
- **JetBrains Account**

---

## ⚙️ Steps Performed

### 1️⃣ Setup
- Created account at [https://www.jetbrains.com/youtrack/](https://www.jetbrains.com/youtrack/)
- Created workspace: *OpenSourceProjects*
- Added project: *Student Management System*

### 2️⃣ Bug Identification
| Bug ID | Description | Type | Severity |
|--------|--------------|------|-----------|
| #1 | Login form allows empty username | Logic | Major |
| #2 | Fee total miscalculated | Calculation | Critical |
| #3 | Feature: Add Search Student option | Enhancement | Minor |

### 3️⃣ Issue Logging
- Created issues in YouTrack  
- Added title, description, attachments  
- Set type as **Bug** or **Feature Request**  
- Assigned to respective developers  

### 4️⃣ Workflow
Tracked issues through:
```

New → In Progress → Fixed → Verified → Closed

```

### 5️⃣ Agile Board
Used **Kanban View** to move issues across workflow stages visually.

### 6️⃣ Reporting
- Used **Cumulative Flow Chart** for bug tracking progress  
- Generated reports for resolved vs unresolved issues

---

## 🧠 Key Features Demonstrated

| Feature | Description |
|----------|-------------|
| Issue Management | Logged and tracked bug lifecycle |
| Agile Board | Used for workflow visualization |
| Reporting | Generated bug fix and time-tracking reports |
| Automation | Auto-assign and workflow transitions |
| Collaboration | Comments, mentions, file attachments |
| Integration | GitHub and email notifications |

---

## ⚖️ Comparison: Code Review vs Bug Tracking

| Feature | **Code Review** | **Bug Tracking** |
|----------|------------------|------------------|
| Goal | Prevent bugs in new code | Fix existing defects |
| Performed By | Developers | Testers & Developers |
| Stage | Before merging code | After deployment or testing |
| Tools | GitHub PRs, Gerrit, Phabricator | YouTrack, Jira, MantisBT |
| Benefit | Improves code style, maintainability | Improves reliability and performance |
| Output | Approved or rejected code | Resolved or open bug ticket |

✅ **Both together:**  
- Code Review = *Prevention*  
- Bug Tracking = *Correction*

---

## 🧩 How Bug Tracking Improves Quality
- Ensures **no issue is forgotten or lost**  
- Builds **accountability and traceability**  
- Enhances **team collaboration**  
- Creates **structured QA workflow**  
- Provides **metrics for process improvement**  

---

## ✅ Conclusion
YouTrack provides a **complete online bug tracking solution** with Agile boards, reporting, and automation.  
It simplifies managing bugs, enhancements, and team assignments for open-source projects.  
Combined with **code reviews**, bug tracking ensures **continuous improvement** and **high software quality**.

---

## 📚 References
- [YouTrack Documentation](https://www.jetbrains.com/help/youtrack/)
- [GitHub Repository Used](https://github.com/abhay518/Student-Management-System)
- [JetBrains YouTrack Guide](https://www.jetbrains.com/youtrack/getting-started/)
- [Phabricator Docs](https://phacility.com/phabricator/)
```

---

# 💡 Viva / Exam Quick Recap

| Question                                         | Answer                                                                       |
| ------------------------------------------------ | ---------------------------------------------------------------------------- |
| What is YouTrack?                                | A cloud-based issue and bug tracking tool by JetBrains.                      |
| What is a bug tracking system?                   | A tool to record, assign, and manage bugs throughout the software lifecycle. |
| What is a bug life cycle?                        | New → In Progress → Fixed → Verified → Closed                                |
| Who uses YouTrack?                               | Testers, developers, project managers.                                       |
| Difference between bug tracking and code review? | Code review prevents bugs; bug tracking manages and fixes them.              |
| How does bug tracking improve quality?           | By ensuring every issue is documented, tracked, and resolved efficiently.    |
| What reports does YouTrack provide?              | Issue distribution, progress flow, and time tracking.                        |

---

Would you like me to create a **visual diagram (Markdown or PNG)** showing the **Bug Lifecycle in YouTrack** (from *New → In Progress → Fixed → Verified → Closed*) and the **connection between YouTrack + GitHub + QA team**? It looks great in your record and viva slides.
