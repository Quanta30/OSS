Excellent 👏 — this is your **15th OSS Practical**, where you’ll demonstrate **SonarQube**, a popular **open-source project management and code quality platform**.

This practical is **highly scoring**, because SonarQube is widely used for:
✅ **Project management & quality assurance**
✅ **Bug tracking, code review, and continuous improvement**
✅ **Integration with CI/CD (like Jenkins, GitHub Actions)**
✅ **Support for Agile workflows and team collaboration**

You’ll show:

* **How to deploy SonarQube using Docker**
* **How to analyze open-source code for bugs**
* **How it fits into project management and Agile workflows**
* **Architecture of SonarQube**
* **Comparison with other tools (like Jira, Redmine, Trello)**

---

## 🧩 OVERVIEW

### 🔍 What is SonarQube?

**SonarQube** is an **open-source platform** used for **continuous inspection of code quality**.
It automatically detects:

* Bugs
* Vulnerabilities
* Code smells (bad practices)
* Duplications
* Test coverage and maintainability issues

---

## ⚙️ SonarQube Architecture

```
                 ┌───────────────────────────────────┐
                 │          SonarQube Server         │
                 │-----------------------------------│
                 │ Web UI   |  Compute Engine  | DB  │
                 └───────────────────────────────────┘
                             ▲
                             │
                 ┌───────────────────────────────────┐
                 │         SonarScanner              │
                 │  (Runs locally or in CI/CD)       │
                 │  Scans source code and sends      │
                 │  results to the SonarQube server  │
                 └───────────────────────────────────┘
                             ▲
                             │
                 ┌───────────────────────────────────┐
                 │     Source Code Repository         │
                 │  (GitHub / GitLab / Bitbucket)    │
                 └───────────────────────────────────┘
```

---

## 🐳 PART 1 — DEPLOY SONARQUBE USING DOCKER

---

### **1️⃣ Bash Script — `sonarqube_docker_setup.sh`**

This script deploys **SonarQube** with a **PostgreSQL database** automatically using Docker.

```bash
#!/bin/bash
# -----------------------------------------------------------
# SonarQube Project Management & Code Quality Tool
# Docker Deployment Script
# -----------------------------------------------------------

set -e

echo "🚀 Starting SonarQube setup using Docker..."

# Create directory
mkdir -p sonarqube_docker_demo
cd sonarqube_docker_demo

# Create docker-compose.yml
cat > docker-compose.yml <<'EOF'
version: '3.8'

services:
  sonarqube:
    image: sonarqube:lts-community
    container_name: sonarqube
    depends_on:
      - db
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar
    ports:
      - "9000:9000"
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
    restart: always

  db:
    image: postgres:13
    container_name: sonarqube_db
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
      POSTGRES_DB: sonar
    volumes:
      - postgresql_data:/var/lib/postgresql/data
    restart: always

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
  postgresql_data:
EOF

# Run Docker Compose
echo "🐳 Pulling SonarQube and PostgreSQL images..."
docker-compose up -d

echo ""
echo "✅ SonarQube is now running!"
echo "🌐 Access it at: http://localhost:9000"
echo "👤 Default login: admin / admin"
echo ""
echo "📦 To stop: docker-compose down"
```

---

### **2️⃣ Run the Script**

```bash
chmod +x sonarqube_docker_setup.sh
./sonarqube_docker_setup.sh
```

Then open your browser:
👉 [http://localhost:9000](http://localhost:9000)

Login:

```
Username: admin
Password: admin
```

You’ll be asked to reset your password.

---

## 🧭 PART 2 — USING SONARQUBE FOR PROJECT MANAGEMENT

### 1️⃣ **Create a Project**

* Go to **Projects → Create Project → Manually**
* Name: `LibraryManagementSystem`
* Choose **Local Analysis**

---

### 2️⃣ **Generate Token**

* Navigate to **My Account → Security**
* Click **Generate Token** → copy it.
* Use this token with the scanner.

---

### 3️⃣ **Install SonarScanner**

#### On Ubuntu:

```bash
sudo apt install unzip -y
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip
unzip sonar-scanner-cli-5.0.1.3006-linux.zip
sudo mv sonar-scanner-5.0.1.3006-linux /opt/sonar-scanner
export PATH=$PATH:/opt/sonar-scanner/bin
```

---

### 4️⃣ **Clone a FOSS Project**

Example: *Student Management System (Python or Java)*

```bash
git clone https://github.com/abhay518/Student-Management-System.git
cd Student-Management-System
```

---

### 5️⃣ **Analyze Code with SonarScanner**

Create a configuration file:

```bash
cat > sonar-project.properties <<'EOF'
sonar.projectKey=StudentManagementSystem
sonar.projectName=Student Management System
sonar.projectVersion=1.0
sonar.sources=.
sonar.host.url=http://localhost:9000
sonar.login=<YOUR_TOKEN_HERE>
EOF
```

Run the scan:

```bash
sonar-scanner
```

✅ Results will appear in the web dashboard under your project.

---

## 🧩 PART 3 — WHAT TO DEMONSTRATE IN PRACTICAL

| Feature                | How to Show in SonarQube                                |
| ---------------------- | ------------------------------------------------------- |
| **Project Planning**   | Use project dashboard & issues tab to plan fixes        |
| **Task Management**    | Assign issues to team members                           |
| **Product Roadmap**    | Create versions and mark release quality gates          |
| **Agile / Scrum**      | Integrate with Jenkins or GitHub CI workflows           |
| **Time Tracking**      | View technical debt & estimated fix time                |
| **Cost Reporting**     | Analyze bug severity vs estimated effort                |
| **Bug Tracking**       | Show “Bugs” and “Vulnerabilities” reports               |
| **Team Collaboration** | Comment on issues, assign owners                        |
| **Release Planning**   | Use “Quality Gate” to control when code can be released |

---

## 🧠 PART 4 — WHY SONARQUBE IS USED

| Use Case                    | Description                                    |
| --------------------------- | ---------------------------------------------- |
| **Code Quality Management** | Automatically checks for bugs, security issues |
| **CI/CD Integration**       | Works with Jenkins, GitHub, GitLab             |
| **Team Collaboration**      | Assigns issues to developers                   |
| **Agile Workflow**          | Links tasks, quality gates, and versions       |
| **Maintainability Index**   | Calculates effort to fix code issues           |
| **Visualization**           | Provides dashboards and graphs for metrics     |

---

## 🧮 Example Metrics to Show in Dashboard

| Metric                 | Description                |
| ---------------------- | -------------------------- |
| Bugs                   | Number of detected defects |
| Vulnerabilities        | Security issues            |
| Code Smells            | Maintainability issues     |
| Coverage               | Unit test coverage         |
| Duplications           | Percent of repeated code   |
| Reliability Rating     | Based on bug density       |
| Maintainability Rating | Based on technical debt    |

---

## 📘 PART 5 — Markdown Report: `sonarqube_demo.md`

---

````markdown
# 🧩 Demonstration: SonarQube – Project Management and Code Quality Tool

## 🎯 Aim
To demonstrate the use and features of **SonarQube** for managing projects, including planning, scheduling, Agile workflow, bug tracking, and code quality management.

---

## 🧰 Tools Used
- **SonarQube (LTS)**
- **PostgreSQL (Database)**
- **Docker Compose**
- **SonarScanner CLI**
- **Git (Open-source project)**

---

## ⚙️ Deployment (Docker)
```bash
docker-compose up -d
````

Access: [http://localhost:9000](http://localhost:9000)
Login: `admin / admin`

---

## 🧭 Steps Demonstrated

| Step | Action                                                |
| ---- | ----------------------------------------------------- |
| 1️⃣  | Deployed SonarQube via Docker                         |
| 2️⃣  | Created and configured a project                      |
| 3️⃣  | Scanned open-source code using SonarScanner           |
| 4️⃣  | Analyzed results: bugs, vulnerabilities, duplications |
| 5️⃣  | Assigned issues and created task workflow             |
| 6️⃣  | Demonstrated release readiness via quality gate       |
| 7️⃣  | Showed project dashboard for planning and progress    |

---

## 🧠 Key Features Demonstrated

| Feature                           | Description                          |
| --------------------------------- | ------------------------------------ |
| **Project Planning & Scheduling** | Track version-based progress         |
| **Product Roadmap**               | Quality Gate defines release stages  |
| **Task Management**               | Assign bugs and issues to developers |
| **Agile/Scrum**                   | Integrates with CI tools for sprints |
| **Time Tracking**                 | “Technical Debt” shows fix time      |
| **Cost Reporting**                | Severity-based bug prioritization    |
| **Bug Tracking**                  | Detects and lists all defects        |
| **Team Collaboration**            | Comments, assignments, notifications |

---

## 🧩 Architecture of SonarQube

```
Source Code → SonarScanner → SonarQube Server → PostgreSQL Database → Web Dashboard
```

* **SonarScanner:** Analyzes code and sends results to the server
* **Server:** Computes metrics and stores results
* **PostgreSQL:** Stores analysis data
* **Web UI:** Shows project insights, metrics, and dashboards

---

## 🧠 Example Metrics

| Metric          | Description              |
| --------------- | ------------------------ |
| Bugs            | Logic or runtime defects |
| Vulnerabilities | Security risks           |
| Code Smells     | Maintainability problems |
| Coverage        | Test coverage percentage |
| Technical Debt  | Time to fix issues       |
| Duplication     | Repeated code percentage |

---

## ⚖️ Comparison: SonarQube vs Other Project Management Tools

| Feature           | **SonarQube**                     | **Jira**                | **Redmine**    | **Trello**           |
| ----------------- | --------------------------------- | ----------------------- | -------------- | -------------------- |
| Focus             | Code Quality & Metrics            | Task & Agile Management | Issue Tracking | Visual Task Boards   |
| Open Source       | ✅ Yes                             | ❌ (Commercial)          | ✅ Yes          | ✅ Limited            |
| CI/CD Integration | ✅ Excellent                       | ✅ Partial               | ✅ Manual       | ❌ No                 |
| Agile Support     | ✅ Quality Gates & Sprints         | ✅ Full                  | ✅ Partial      | ✅ Boards             |
| Time Tracking     | ✅ Technical Debt Estimation       | ✅ Manual                | ✅ Built-in     | ❌ No                 |
| Bug Tracking      | ✅ Automatic                       | ✅ Manual                | ✅ Manual       | ❌ No                 |
| Collaboration     | ✅ Comments, Assignments           | ✅ Yes                   | ✅ Yes          | ✅ Yes                |
| Best For          | Code quality & release management | Software teams          | Issue tracking | Lightweight planning |

---

## ✅ Conclusion

SonarQube provides a **complete ecosystem** for managing code quality, detecting bugs, and aligning Agile software development with release goals.
It supports **planning, scheduling, cost tracking, and team collaboration** — making it ideal for professional project management integrated with CI/CD pipelines.

Compared to other project management tools like **Jira or Redmine**, SonarQube focuses deeply on **code quality metrics**, enabling teams to deliver **clean, reliable, and secure software**.

---

## 📚 References

* [SonarQube Official Docs](https://docs.sonarsource.com/sonarqube/latest/)
* [Docker SonarQube Image](https://hub.docker.com/_/sonarqube)
* [SonarScanner CLI](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/)
* [Redmine vs SonarQube Discussion](https://www.redmine.org/)
* [Jira Software Guide](https://www.atlassian.com/software/jira)

```

---

## 💡 Viva Quick Recap

| Question | Answer |
|-----------|---------|
| What is SonarQube? | An open-source platform for code quality and project management. |
| Which database does it use? | PostgreSQL |
| How does it detect issues? | Through static code analysis by SonarScanner. |
| What is a Quality Gate? | Rules that determine if a project is ready for release. |
| Can SonarQube integrate with CI/CD? | Yes, supports Jenkins, GitHub, GitLab CI. |
| What metrics does it show? | Bugs, Vulnerabilities, Code Smells, Duplication, Coverage. |
| SonarQube vs Jira? | Jira manages tasks and sprints; SonarQube manages code quality. |

---

Would you like me to add a **diagram of SonarQube’s CI/CD integration (with Jenkins + GitHub)** to include in your report or practical record? It visually shows how automated code analysis fits in continuous delivery pipelines.
```
