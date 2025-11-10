Excellent ✅ — this is your **22nd OSS practical**, and it’s on the **Content Management System (CMS) — Drupal**, one of the most powerful open-source platforms used worldwide for building and managing dynamic websites.

You’ll demonstrate how **Drupal manages website content**, **user roles**, and **core CMS features**, and finally **compare it with another CMS like Schoology or Moodle** on your answer sheet.

Below is a **complete step-by-step guide**, along with a **Docker deployment script**, **features to demonstrate**, and a **ready-to-use Markdown report** for submission.

---

# 🧩 PRACTICAL AIM

✅ Demonstrate the **use and features of Drupal CMS**.
✅ Create **users** and show how Drupal manages website content.
✅ Demonstrate the **core CMS functionalities** (content, users, menus, modules, themes).
✅ Compare **Drupal** with **Schoology/Moodle** on the answer sheet.

---

# 🧠 WHAT IS DRUPAL?

**Drupal** is a **free, open-source CMS** (Content Management System) written in PHP.
It allows you to create, manage, and organize website content easily without coding everything manually.

It’s known for:

* Robust **content creation and publishing tools**
* **User management** with granular permissions
* **Custom themes and modules**
* **Scalability** (used by Harvard, NASA, and the UN)
* **API support** and **multilingual sites**

---

# ⚙️ PART 1 — DEPLOY DRUPAL USING DOCKER

To make your demo quick and easy, we’ll run Drupal inside Docker with a MySQL database.

---

### 🐳 **Bash Script: `drupal_docker_setup.sh`**

```bash
#!/bin/bash
# -----------------------------------------------------------
# Drupal CMS Setup using Docker Compose
# -----------------------------------------------------------

set -e

echo "🚀 Starting Drupal setup..."

# Create a working directory
mkdir -p drupal_demo
cd drupal_demo

# Create docker-compose.yml
cat > docker-compose.yml <<'EOF'
version: '3.9'

services:
  drupal:
    image: drupal:10-apache
    container_name: drupal
    ports:
      - "8080:80"
    depends_on:
      - db
    volumes:
      - drupal_data:/var/www/html
    restart: always

  db:
    image: mysql:8
    container_name: drupal_db
    environment:
      MYSQL_DATABASE: drupal
      MYSQL_USER: drupal
      MYSQL_PASSWORD: drupal
      MYSQL_ROOT_PASSWORD: root
    volumes:
      - db_data:/var/lib/mysql
    restart: always

volumes:
  drupal_data:
  db_data:
EOF

echo "🐳 Starting containers..."
docker-compose up -d

echo ""
echo "✅ Drupal is running at: http://localhost:8080"
echo "🧠 Database: mysql://drupal:drupal@db/drupal"
```

---

### 🪄 Run it:

```bash
chmod +x drupal_docker_setup.sh
./drupal_docker_setup.sh
```

Then open your browser:
👉 **[http://localhost:8080](http://localhost:8080)**

---

# 🧭 PART 2 — INITIAL SETUP IN DRUPAL

### Step 1: Install Drupal

1. Open **[http://localhost:8080](http://localhost:8080)**
2. Choose language (English)
3. Choose installation profile → **Standard**
4. Database settings:

   * Database name: `drupal`
   * Username: `drupal`
   * Password: `drupal`
   * Host: `db`
5. Click **Install**

---

### Step 2: Configure Site

* Site name: `Demo CMS`
* Admin username: `admin`
* Password: `admin123`
* Email: `admin@demo.local`

---

# 🧩 PART 3 — CREATE USERS AND ASSIGN ROLES

Drupal supports **Role-Based Access Control (RBAC)**.
You can create multiple user types with specific permissions.

| Role                   | Purpose                              | Example |
| ---------------------- | ------------------------------------ | ------- |
| **Administrator**      | Full access                          | admin   |
| **Editor**             | Can edit and publish content         | editor1 |
| **Author**             | Can write content but needs approval | writer1 |
| **Authenticated User** | Logged-in visitor                    | client1 |

---

### ✅ Create Users:

1. Go to **People → Add user**
2. Add:

   * `editor1`, assign **Editor role**
   * `writer1`, assign **Author role**
   * `client1`, assign **Authenticated role**

Now you have multiple users with different permissions.

---

# 🧠 PART 4 — MANAGE CONTENT IN DRUPAL

Drupal content types are like structured templates for website posts.

### 1️⃣ Add a New Content Type

* Go to **Structure → Content types → Add content type**
* Example: `Blog Post`
* Add fields like:

  * Title
  * Body
  * Image
  * Tags

### 2️⃣ Add Content

* Go to **Content → Add content → Blog Post**
* Add a sample post:

  * Title: *Welcome to Our New Portal*
  * Body: *This is a demo CMS built using Drupal.*
  * Tags: `demo, drupal`
* Click **Save and publish**

Now, log in as **editor1** to approve and publish posts created by **writer1**.

---

# 🧱 PART 5 — DEMONSTRATE CORE FEATURES

| Feature                | Description                                     |
| ---------------------- | ----------------------------------------------- |
| **Content Management** | Add, edit, publish, and categorize content      |
| **User Management**    | Create users, roles, and permissions            |
| **Menus**              | Create site navigation menus                    |
| **Modules**            | Extend functionality (SEO, contact forms, etc.) |
| **Themes**             | Customize the look & feel                       |
| **Taxonomy**           | Categorize content (tags, topics)               |
| **Media Library**      | Manage uploaded images and files                |
| **Configuration**      | Manage site settings and performance            |
| **Reports**            | View system and usage logs                      |

---

# ⚙️ PART 6 — CUSTOMIZE SITE & ENABLE MODULES

### Enable Core Modules

Go to **Extend** and enable:

* Contact Form
* Forum
* RESTful Web Services
* Views UI
* Statistics

### Create a Simple Contact Page

* Go to **Structure → Contact Forms → Add Contact Form**
* Add form name: *Feedback Form*
* Save, then access at: `/contact`

### Change Theme

* Go to **Appearance → Install New Theme**
* Choose one (e.g., Olivero or Bartik)
* Click **Set as default**

---

# 📊 PART 7 — REPORTS & DASHBOARD

Check:

* **Reports → Recent log messages**
* **Content overview**
* **User activity**
* **Modules and updates**

These show how content, users, and site components are managed efficiently.

---

# ⚖️ PART 8 — COMPARISON: DRUPAL vs SCHOOLOGY (CMS)

| Feature         | **Drupal**                        | **Schoology**                    |
| --------------- | --------------------------------- | -------------------------------- |
| Type            | Open-source CMS                   | LMS (Learning Management System) |
| Focus           | Website & content management      | Online learning and classrooms   |
| Hosting         | Self-hosted / Cloud               | Cloud-based SaaS                 |
| Users           | Admin, Editors, Authors, Clients  | Teachers, Students, Admins       |
| Customization   | ✅ Highly customizable             | ❌ Limited customization          |
| Modules         | ✅ 40,000+ modules                 | ❌ Built-in LMS features only     |
| Roles           | ✅ Role-based access               | ✅ Teacher/Student roles          |
| Best For        | Corporate, News, Government sites | Schools, Universities            |
| Coding Required | Moderate (PHP)                    | No                               |
| Integration     | REST API, GitHub, Mail, CRM       | Google Drive, LMS tools          |
| Cost            | Free (Open Source)                | Freemium / Paid plans            |

✅ **Summary:**

* **Drupal** → CMS for content-heavy websites.
* **Schoology** → LMS designed for education and e-learning.

---

# 🧾 PART 9 — MARKDOWN REPORT (`drupal_demo.md`)

---

````markdown
# 🧩 Demonstration: Drupal – Open Source Content Management System

## 🎯 Aim
To demonstrate the use and features of **Drupal CMS**, create multiple users, and show how it manages website content.  
Also, to compare Drupal with another CMS (Schoology).

---

## 🧰 Tools Used
- **Drupal CMS (v10)**  
- **MySQL** (Database)  
- **Docker Compose** (Deployment)  
- **Web Browser (Chrome/Firefox)**  

---

## ⚙️ Setup Steps

1. Deployed Drupal using Docker:
   ```bash
   docker-compose up -d
````

Accessed via: [http://localhost:8080](http://localhost:8080)

2. Installed Drupal with database connection (MySQL).
3. Configured admin account and site settings.

---

## 🧩 Users and Roles

| User    | Role          | Permissions                    |
| ------- | ------------- | ------------------------------ |
| admin   | Administrator | Full site control              |
| editor1 | Editor        | Edit, publish content          |
| writer1 | Author        | Create content, needs approval |
| client1 | Authenticated | Read-only visitor              |

---

## 🧱 Core Features Demonstrated

| Feature          | Description                             |
| ---------------- | --------------------------------------- |
| Content Creation | Added blog posts, pages, and media      |
| User Management  | Created roles and permissions           |
| Menu Management  | Built navigation menu                   |
| Modules          | Enabled Contact Form, Views, REST       |
| Themes           | Changed and customized site theme       |
| Taxonomy         | Added tags for organizing content       |
| Reports          | Viewed system logs and content overview |

---

## 🧠 Example Content Workflow

1. **writer1** creates a blog post → “Pending Review”
2. **editor1** reviews & publishes → “Published”
3. **client1** views content on the public site

This demonstrates role-based content publishing in Drupal.

---

## ⚙️ Comparison: Drupal vs Schoology

| Feature       | **Drupal**                   | **Schoology**       |
| ------------- | ---------------------------- | ------------------- |
| Type          | CMS                          | LMS                 |
| Focus         | Website & content management | Online education    |
| Hosting       | Self / Cloud                 | Cloud only          |
| Customization | ✅ High                       | ❌ Limited           |
| User Roles    | Admin, Editor, Author        | Teacher, Student    |
| Modules       | 40,000+                      | Built-in features   |
| Best For      | Websites, blogs, portals     | Schools, e-learning |
| Price         | Free                         | Freemium            |

✅ **Summary:**
Drupal is ideal for **content-heavy or client websites**, while Schoology is best for **managing online learning environments**.

---

## ✅ Conclusion

Drupal is a **powerful, flexible open-source CMS** that allows complete control over website content, design, and user management.
Its modular structure and role-based access make it suitable for **professional, business, and institutional websites**.
Compared to Schoology, Drupal is more **customizable and versatile** for general-purpose web content management.

---

## 📚 References

* [Drupal Official Site](https://www.drupal.org/)
* [Docker Hub – Drupal Image](https://hub.docker.com/_/drupal)
* [Schoology Overview](https://www.schoology.com/)
* [Drupal Documentation](https://www.drupal.org/docs)

```

---

# 💡 Viva / Exam Quick Recap

| Question | Answer |
|-----------|---------|
| What is Drupal? | An open-source CMS built with PHP. |
| What is CMS? | A tool to create, manage, and organize web content. |
| What database does Drupal use? | MySQL (or PostgreSQL). |
| What is a module? | An extension that adds functionality to Drupal. |
| What is a theme? | Controls the visual appearance of the site. |
| What is taxonomy in Drupal? | System for categorizing content (tags/terms). |
| What are Drupal roles? | Predefined user permission sets (Admin, Editor, Author). |
| How does Drupal differ from Schoology? | Drupal is a general CMS, while Schoology is an LMS for education. |

---

Would you like me to include a **diagram (Markdown/PNG)** showing the **Drupal CMS architecture** (User → CMS Backend → Database → Frontend Output)?  
It looks great in your report or viva presentation.
```
