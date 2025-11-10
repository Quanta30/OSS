Perfect 💯 — this is your **21st OSS Practical**, and it focuses on the **DoneDone** bug tracking and project management tool.

This one is very similar to your previous YouTrack practical — but with a simpler, **cloud-based platform** designed for small teams.

You’ll demonstrate how **DoneDone** can track, assign, and manage bugs or features in an **open-source project**, and then **compare bug tracking with code review** — explaining how both improve code quality.

---

# 🧩 PRACTICAL AIM

✅ To demonstrate the **use and features** of the **DoneDone** online bug tracking tool.
✅ To log and track **at least three bugs** in an open-source project.
✅ To compare the **code review process** with **bug tracking** and explain how they improve **software quality**.

---

# 🧠 WHAT IS DONEDONE?

**DoneDone** is an **online issue tracking and project management tool** for developers, testers, and managers.
It’s known for being:

* 🧩 Simple to use
* 🧭 Cloud-based
* 🧠 Ideal for tracking bugs, feedback, and features
* 🔗 Integrated with GitHub, Slack, and email notifications

It is used for:

* Bug tracking
* Feature request management
* Release planning
* Collaboration and reporting

👉 Website: [https://www.donedone.com/](https://www.donedone.com/)

---

# ⚙️ PART 1 — TOOL SETUP

## 🧰 Tools Required

* **DoneDone account** (free trial available)
* **GitHub** repository of an open-source project
* **Browser access** (no installation needed)

---

# 🧭 PART 2 — CREATE PROJECT & SETUP

### ✅ Step 1: Create an Account

1. Go to [https://www.donedone.com](https://www.donedone.com)
2. Click **Start Free Trial**
3. Sign up with Google or Email
4. Create your first **project**:
   Example: `Student Management System (FOSS Project)`

---

### ✅ Step 2: Create Mailboxes (optional)

DoneDone supports **feedback tracking** using shared mailboxes — you can skip this for your demo and go straight to **Projects**.

---

### ✅ Step 3: Create a Project Board

1. Inside your workspace → Click **Projects → New Project**
2. Name it: `Student Management System`
3. Set up workflow columns:

   ```
   Backlog → In Progress → In Review → Fixed → Verified → Closed
   ```

---

# 🧩 PART 3 — SELECT A FOSS PROJECT

For this demonstration, use:
📘 **Student Management System (Python)**
GitHub: [https://github.com/abhay518/Student-Management-System](https://github.com/abhay518/Student-Management-System)

Clone it if needed:

```bash
git clone https://github.com/abhay518/Student-Management-System.git
```

---

# 🧩 PART 4 — FIND AND REPORT BUGS

Examine the code (or run it) and identify **three bugs or improvements**.

| Bug ID | Description                    | Type            | Severity |
| ------ | ------------------------------ | --------------- | -------- |
| #1     | Login form accepts empty input | Logic Bug       | Major    |
| #2     | Wrong total fee calculation    | Calculation Bug | Critical |
| #3     | Add “Search Student” feature   | Enhancement     | Minor    |

---

### ✅ Step 1: Create Bug Tickets in DoneDone

1. Click **Create Issue → New Task**
2. Fill details for each bug:

   * **Title:** “Login form accepts empty username”
   * **Description:** Explain the bug & attach screenshots/code snippet
   * **Type:** Bug / Enhancement
   * **Priority:** High / Medium / Low
   * **Assignee:** Developer (e.g., `Dev A`)
   * **Due Date:** Optional
3. Click **Create Issue**

Repeat for all 3 issues.

---

### ✅ Step 2: Assign & Track Bugs

* Developer changes status: **In Progress → Fixed**
* Tester verifies → **Verified → Closed**
* Use comments for discussions and attaching test cases.

**Workflow Example:**

```
New → In Progress → Fixed → Verified → Closed
```

---

### ✅ Step 3: View Issues on Board

Click **Project Board View**

* Each bug appears as a card under its status column.
* You can drag and drop bugs as they move through the workflow.

---

### ✅ Step 4: Reporting

DoneDone auto-generates:

* Open vs Closed bug counts
* Average resolution time
* Issues by assignee
* Reports exportable as CSV or PDF

---

# 🧩 PART 5 — FEATURES OF DONEDONE

| Feature                 | Description                                      |
| ----------------------- | ------------------------------------------------ |
| **Bug Tracking**        | Log, assign, and manage issues easily            |
| **Project Management**  | Combine bug tracking with task lists             |
| **Workflow Automation** | Custom workflows with drag-and-drop              |
| **Notifications**       | Email and in-app notifications for changes       |
| **Integrations**        | GitHub, Slack, and email feedback                |
| **Reports & Metrics**   | Track fix rate, bug density, and time to resolve |
| **Simplicity**          | Very easy UI for non-technical users too         |
| **Collaboration**       | Comment threads and attachments per bug          |

---

# 🧩 PART 6 — HOW BUG TRACKING IMPROVES CODE QUALITY

| Benefit                 | Description                                        |
| ----------------------- | -------------------------------------------------- |
| **Transparency**        | Every bug is logged, visible, and assigned         |
| **Accountability**      | Each bug has an owner and a deadline               |
| **Prioritization**      | High-severity bugs are fixed first                 |
| **Continuous Feedback** | Testers and users contribute to improvements       |
| **Process Improvement** | Historical data helps detect recurring issues      |
| **Quality Assurance**   | Ensures all known bugs are resolved before release |

✅ Result: The software becomes **more reliable, maintainable, and user-friendly**.

---

# ⚖️ PART 7 — CODE REVIEW vs BUG TRACKING

| Aspect           | **Code Review**                              | **Bug Tracking**                             |
| ---------------- | -------------------------------------------- | -------------------------------------------- |
| **Purpose**      | To review and improve code before merging    | To record and fix defects after testing      |
| **Performed By** | Developers/peers                             | Testers and developers                       |
| **When Used**    | During development (pre-merge)               | After code execution (post-merge)            |
| **Goal**         | Improve code readability and maintainability | Ensure correct functionality and reliability |
| **Focus Area**   | Code structure, logic, style                 | Defects, crashes, missing features           |
| **Tools**        | GitHub PR Reviews, Gerrit, Phabricator       | DoneDone, YouTrack, Jira                     |
| **Improves**     | Code quality before integration              | Software reliability after deployment        |

✅ **Together:**

* **Code Review** prevents bugs.
* **Bug Tracking** detects and fixes bugs.
  Both are part of the **continuous improvement cycle** in software development.

---

# 🧩 PART 8 — MARKDOWN REPORT FILE (`donedone_demo.md`)

---

```markdown
# 🧩 Demonstration: DoneDone – Online Bug Tracking and Management Tool

## 🎯 Aim
To demonstrate the use and features of **DoneDone**, an online bug tracking and project management tool, using an open-source project.  
Also to compare **code review vs bug tracking** and explain how both improve software quality.

---

## 🧰 Tools Used
- **DoneDone Cloud** (https://www.donedone.com/)
- **GitHub Repository** – Student Management System (Python)
- **Web Browser**

---

## ⚙️ Steps Performed

### 1️⃣ Setup
- Created a DoneDone account  
- Created a workspace: *Open Source Projects*  
- Created a project: *Student Management System*

### 2️⃣ Bug Identification
| Bug ID | Description | Type | Severity |
|--------|--------------|------|-----------|
| #1 | Login form accepts empty username | Logic | Major |
| #2 | Wrong fee total calculation | Calculation | Critical |
| #3 | Add Search Student feature | Enhancement | Minor |

### 3️⃣ Issue Logging
- Created new issues for each bug  
- Added title, description, and screenshots  
- Set type: **Bug / Enhancement**  
- Assigned to developers  
- Status Workflow:  
  `New → In Progress → Fixed → Verified → Closed`

### 4️⃣ Board View
Used **Kanban View** to visualize issue status and workflow.

### 5️⃣ Reporting
- Viewed Open vs Closed bug reports  
- Checked developer performance and issue turnaround time

---

## 🧩 Key Features Demonstrated

| Feature | Description |
|----------|-------------|
| Bug Tracking | Create, assign, and track bugs easily |
| Workflow | Custom issue stages and priorities |
| Collaboration | Comments and attachments |
| Agile Board | Visual Kanban-style progress tracking |
| Reporting | Track open/closed issues and fix rates |
| Notifications | Automatic updates via email or Slack |
| Integrations | Works with GitHub and other tools |

---

## ⚖️ Comparison: Code Review vs Bug Tracking

| Aspect | Code Review | Bug Tracking |
|---------|--------------|--------------|
| Stage | Pre-deployment | Post-testing |
| Goal | Prevent bugs before merging | Fix bugs after testing |
| Participants | Developers | Testers + Developers |
| Tools | GitHub, Gerrit, Phabricator | DoneDone, Jira, YouTrack |
| Focus | Code quality & maintainability | Product stability & correctness |
| Improves | Design & consistency | Functionality & performance |

✅ **Together they ensure:**  
- Fewer bugs enter production  
- Faster detection and resolution of issues  
- Continuous software quality improvement

---

## 🧩 How Bug Tracking Improves Code Quality
- Each issue is documented and tracked  
- Team collaboration is streamlined  
- Improves test coverage and QA process  
- Enables prioritization of critical bugs  
- Maintains history of past issues for learning and audits  

---

## ✅ Conclusion
**DoneDone** simplifies bug tracking and project management by providing an intuitive interface, real-time collaboration, and integrations with developer tools like GitHub.  
Combined with regular **code reviews**, it helps teams build **more stable, efficient, and reliable open-source software**.

---

## 📚 References
- [DoneDone Official Website](https://www.donedone.com/)
- [GitHub Repository Used](https://github.com/abhay518/Student-Management-System)
- [JetBrains YouTrack (Comparison)](https://www.jetbrains.com/youtrack/)
- [Phabricator Docs](https://phacility.com/phabricator/)
```

---

# 💡 Viva / Exam Quick Recap

| Question                                         | Answer                                                    |
| ------------------------------------------------ | --------------------------------------------------------- |
| What is DoneDone?                                | A cloud-based bug and issue tracking tool.                |
| What is a bug tracking system?                   | A tool used to log, assign, and track software defects.   |
| Who uses DoneDone?                               | Developers, testers, and project managers.                |
| What’s the bug life cycle?                       | New → In Progress → Fixed → Verified → Closed             |
| Difference between bug tracking and code review? | Code review prevents bugs; bug tracking fixes them.       |
| How does bug tracking improve quality?           | Ensures accountability, transparency, and better testing. |
| How many bugs did you report?                    | Three: Logic bug, Calculation bug, Enhancement.           |
| Does DoneDone integrate with GitHub?             | Yes, for issue linking and commit updates.                |

---

Would you like me to include a **diagram (in Markdown or PNG)** showing the **Bug Life Cycle in DoneDone** and how it connects with **GitHub (code) → Tester (DoneDone) → Developer → QA → Closed**?
It looks great in your record or viva presentation page.
