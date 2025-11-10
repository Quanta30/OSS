Perfect 👍 — this **10th OSS practical** focuses on **Joomla CMS (Content Management System)**.

You’ll demonstrate that you can:
✅ Deploy Joomla locally (using Docker)
✅ Create users (Admin, Editor, Client)
✅ Show how Joomla manages websites dynamically
✅ Implement & explain Joomla’s **core features**
✅ Compare **Joomla vs Moodle vs Schoology** (for answer sheet)

Below you’ll find everything you need:

1. 🐚 A **Docker setup script** → automatic Joomla + MySQL container deployment
2. 🧭 **Step-by-step practical guide** → setup, configuration, and CMS feature demonstration
3. 📘 **Markdown report (`joomla_demo.md`)** → ready for your answer sheet

---

## 🧩 Part 1 — Bash Script: `joomla_docker_setup.sh`

This script automatically deploys **Joomla CMS** with a **MySQL database** in Docker.
You’ll use it for your practical demo.

---

```bash
#!/bin/bash
# -----------------------------------------------------------
# Joomla CMS Docker Deployment Script
# -----------------------------------------------------------

set -e

echo "🚀 Setting up Joomla CMS using Docker..."

# Create directory
mkdir -p joomla_docker_demo
cd joomla_docker_demo

# Create docker-compose.yml
cat > docker-compose.yml <<'EOF'
version: '3.8'

services:
  joomla_db:
    image: mysql:5.7
    container_name: joomla_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: joomla
      MYSQL_USER: joomla
      MYSQL_PASSWORD: joomla
    volumes:
      - db_data:/var/lib/mysql

  joomla_web:
    image: joomla:latest
    container_name: joomla_web
    restart: always
    depends_on:
      - joomla_db
    ports:
      - "8081:80"
    environment:
      JOOMLA_DB_HOST: joomla_db
      JOOMLA_DB_USER: joomla
      JOOMLA_DB_PASSWORD: joomla
      JOOMLA_DB_NAME: joomla
    volumes:
      - joomla_data:/var/www/html

volumes:
  db_data:
  joomla_data:
EOF

# Start containers
echo "🐳 Pulling images and starting Joomla..."
docker-compose up -d

echo ""
echo "✅ Joomla is now running!"
echo "🌐 Access at: http://localhost:8081"
echo "🧩 MySQL Database: joomla_db"
echo "👤 DB User: joomla | Password: joomla"
echo ""
echo "📦 To stop Joomla: docker-compose down"
```

---

## 🧭 Part 2 — Step-by-Step Demonstration Guide

---

### 🪟 Step 1: Run Joomla CMS

```bash
chmod +x joomla_docker_setup.sh
./joomla_docker_setup.sh
```

Then open your browser → [http://localhost:8081](http://localhost:8081)

---

### 🧰 Step 2: Joomla Installation Wizard

When Joomla starts, follow the on-screen setup:

1. **Site Name:** My Demo CMS
2. **Admin Email:** [admin@example.com](mailto:admin@example.com)
3. **Username:** admin
4. **Password:** root
5. **Database Host:** joomla_db
6. **Database User:** joomla
7. **Database Password:** joomla
8. **Database Name:** joomla
9. Click **Install Joomla**

✅ After installation → Click **Administrator Login**

Go to:
[http://localhost:8081/administrator](http://localhost:8081/administrator)
Login using admin credentials.

---

### 👥 Step 3: Create Users

In Joomla Admin Panel:

1. Navigate to **Users → Manage → Add New User**
2. Add roles:

   * **Editor:** can modify content
   * **Author:** can write new articles
   * **Client:** has frontend access only

| Role                         | Description              |
| ---------------------------- | ------------------------ |
| **Super User (Admin)**       | Full control of the site |
| **Editor**                   | Edits existing content   |
| **Author**                   | Creates new articles     |
| **Registered User (Client)** | Views restricted content |

You can demonstrate how access changes depending on user roles.

---

### 🌐 Step 4: Create a Website Section

**Create a New Article:**

* Go to: *Content → Articles → Add New Article*
* Title: “Welcome to My Demo Site”
* Content: “This is a Joomla CMS site created using Docker.”
* Save and publish.

**Create a Menu:**

* Go to: *Menus → Main Menu → Add New Menu Item*
* Type: “Single Article”
* Select the article you created.
* Save.

✅ Now visit: [http://localhost:8081](http://localhost:8081)
You’ll see your new web page live!

---

### ⚙️ Step 5: Demonstrate Joomla Core Features

| Core Feature               | Description                                            |
| -------------------------- | ------------------------------------------------------ |
| **User Management**        | Role-based access for Admin, Editor, Client            |
| **Content Management**     | Articles, categories, tags, menus                      |
| **Extensions & Plugins**   | Add features like galleries, contact forms, SEO        |
| **Template Management**    | Control design and layout via templates                |
| **Media Manager**          | Upload and manage images/files                         |
| **Multi-language Support** | Built-in multilingual website capability               |
| **Menu System**            | Easily create navigation and hierarchical menus        |
| **Front-end Editing**      | Editors can modify content directly from the front end |

---

### 💡 Step 6: Show Practical Management Example

You can demonstrate how Joomla manages a client’s website:

| Client Task           | Joomla Feature Used         |
| --------------------- | --------------------------- |
| Update homepage text  | Front-end Editor            |
| Add new blog post     | Content → Add New Article   |
| Add team member login | Users → Add New User        |
| Install image slider  | Extensions → Install Plugin |
| Change website theme  | Templates → Styles          |

---

### 🧠 Step 7: Compare Joomla with Moodle and Schoology

| Feature           | **Joomla**                      | **Moodle**                       | **Schoology**                 |
| ----------------- | ------------------------------- | -------------------------------- | ----------------------------- |
| Purpose           | General CMS (websites, portals) | LMS (Learning Management System) | LMS (K-12, higher ed)         |
| Written In        | PHP                             | PHP                              | PHP                           |
| Database          | MySQL, PostgreSQL               | MySQL                            | MySQL                         |
| User Roles        | Admin, Editor, Author, Client   | Admin, Teacher, Student          | Admin, Instructor, Student    |
| Plugins           | 7000+ extensions                | 2000+ modules                    | Limited third-party           |
| Website Creation  | ✅ Yes                           | ❌ No (course-based)              | ❌ No                          |
| Course Management | ❌ No                            | ✅ Yes                            | ✅ Yes                         |
| Best Used For     | Websites, business portals      | e-learning sites                 | Classroom collaboration       |
| UI Complexity     | Medium                          | Medium                           | Simple (focused on education) |

✅ **Conclusion:**

* **Joomla** → Best for general websites (client portals, news, business).
* **Moodle / Schoology** → Focused on e-learning, courses, and grading.

---

## 📘 Part 3 — Markdown File (`joomla_demo.md`)

---

````markdown
# 🧩 Demonstration: Joomla CMS (Content Management System)

## 🎯 Aim
To demonstrate the installation and features of **Joomla CMS** using Docker, create users, manage website content, and compare Joomla with other CMS platforms like Moodle and Schoology.

---

## 🧰 Tools Used
- **Joomla (PHP CMS)**
- **Docker + Docker Compose**
- **MySQL Database**
- **Web Browser** (Frontend & Admin Panel)

---

## ⚙️ Setup Procedure

### 1️⃣ Deploy Joomla via Docker
```bash
docker-compose up -d
````

Access the web app at: [http://localhost:8081](http://localhost:8081)

### 2️⃣ Configure Joomla

* Site Name: *My Demo CMS*
* Admin Username: *admin*
* Password: *root*
* DB Host: *joomla_db*
* DB User: *joomla*
* DB Password: *joomla*

---

## 👥 3️⃣ Create Users and Roles

| Role           | Description                  |
| -------------- | ---------------------------- |
| **Super User** | Full access, site management |
| **Editor**     | Modify existing content      |
| **Author**     | Add new articles             |
| **Client**     | Restricted view access       |

Created users:

* `editor_user`
* `author_user`
* `client_user`

---

## 🧩 4️⃣ Demonstrate Joomla Features

| Feature                  | Description                           |
| ------------------------ | ------------------------------------- |
| **User Management**      | Create and assign different roles     |
| **Content Management**   | Add, edit, and publish articles       |
| **Menu Management**      | Organize navigation structure         |
| **Template System**      | Customize layout and design           |
| **Extensions**           | Add plugins and modules easily        |
| **Media Manager**        | Upload and organize images/files      |
| **Multilingual Support** | Create websites in multiple languages |

---

## 🌐 5️⃣ Joomla Managing a Client Website

| Task              | Joomla Feature              |
| ----------------- | --------------------------- |
| Create homepage   | Article + Menu Item         |
| Add team login    | User Manager                |
| Change site theme | Template Manager            |
| Add photo gallery | Extensions → Install Plugin |

---

## 🧠 6️⃣ Comparison: Joomla vs Moodle vs Schoology

| Feature           | **Joomla**              | **Moodle**              | **Schoology**           |
| ----------------- | ----------------------- | ----------------------- | ----------------------- |
| Category          | CMS                     | LMS                     | LMS                     |
| Use Case          | Websites, portals       | Online courses          | Classroom collaboration |
| Language          | PHP                     | PHP                     | PHP                     |
| Database          | MySQL/PostgreSQL        | MySQL                   | MySQL                   |
| User Roles        | Admin, Editor, Client   | Admin, Teacher, Student | Instructor, Student     |
| Plugin System     | 7000+                   | 2000+                   | Limited                 |
| Course Management | ❌                       | ✅                       | ✅                       |
| Website Creation  | ✅                       | ❌                       | ❌                       |
| Focus             | General content         | Learning content        | K-12 learning           |
| Best For          | Businesses, communities | Schools, universities   | K-12 teachers/students  |

---

## 💡 7️⃣ How Joomla Works

* Joomla stores content, users, and configuration in **MySQL**.
* The admin interface controls **articles, menus, and templates**.
* Frontend dynamically fetches content via **PHP rendering engine**.
* Access control determines what each role can see/do.

---

## ✅ Conclusion

Joomla is a powerful open-source **content management system** ideal for creating websites and managing digital content for clients.
It supports user roles, menus, themes, plugins, and templates out of the box.
Compared to Moodle and Schoology (which are learning management systems), Joomla focuses on **content and website management**, not course delivery.

---

## 📚 References

* [Official Joomla Site](https://www.joomla.org/)
* [Joomla Docker Hub Image](https://hub.docker.com/_/joomla)
* [Moodle](https://moodle.org/)
* [Schoology](https://www.schoology.com/)

```

---

## 🧠 Viva-Ready Quick Recap

| Question | Answer |
|-----------|---------|
| What is Joomla? | An open-source Content Management System written in PHP. |
| What is a CMS? | Software for creating and managing digital web content. |
| Database used by Joomla? | MySQL / PostgreSQL |
| Joomla vs Moodle? | Joomla is for content management, Moodle is for learning management. |
| What is Joomla’s admin URL? | `/administrator` |
| Default Joomla port in this setup? | 8081 |
| Can Joomla manage multiple users? | Yes, with role-based access control. |

---

Would you like me to add a **diagram of Joomla architecture** (CMS layers: User Interface → Extensions → Core → Database) in Markdown so you can include it in your report? It looks great in practical records.
```
