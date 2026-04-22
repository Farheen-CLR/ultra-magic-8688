# 🗂️ Online Crime File Management System

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/JDBC-000000?style=for-the-badge&logo=oracle&logoColor=white" alt="JDBC">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Socket-FF6F00?style=for-the-badge" alt="Socket">
</p>

A console-based **Online Crime File Management System** built in Java with a multi-client server architecture using Socket programming. Citizens can report crimes and missing persons, administrators can manage case files, and multiple users can connect concurrently.

## 🎯 Project Goal

Digitalize the crime reporting and case management workflow for a police/administrative office — moving from paper-based records to a networked digital system with role-based access.

## ✨ Features

### 👤 User (Citizen) Side
- 📝 **Report a Crime** — File new crime reports with details, location, and evidence notes
- 👥 **Report Missing Person** — Register missing person cases with personal information
- 🔍 **View Case Status** — Track the status of a filed report
- 🔐 **User Login / Signup** — Secure registration and authentication

### 🛡️ Admin Side
- 📂 **View All Cases** — List all crime reports with filters by status, date, location
- ✏️ **Update Case Status** — Transition cases through Filed → Investigating → Resolved → Closed
- 👮 **Assign Officers** — Link investigating officers to specific cases
- 📊 **Generate Reports** — Summary of cases by type, status, time period

### 🌐 Networking
- **Multi-Client Server** — Multiple citizens and admins can connect simultaneously
- **Socket-Based Communication** — Real-time request/response via TCP sockets
- **Thread-per-Client** — Each connection handled on its own thread

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java (JDK 8+) |
| Database | MySQL |
| Connectivity | JDBC (MySQL Connector/J) |
| Networking | Java Sockets (TCP), Multithreading |
| Interface | Console (CLI) |

## 🗄️ Database Schema

```
Users (user_id, name, email, password_hash, role)
CrimeReports (case_id, user_id, type, description, location, status, filed_at)
MissingPersons (mp_id, reporter_id, name, age, last_seen, status)
Officers (officer_id, name, badge, assigned_case_id)
```

## 🚀 Run Locally

### Prerequisites
- JDK 8 or higher
- MySQL Server 5.7+
- MySQL Connector/J JAR in classpath

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/Farheen-CLR/ultra-magic-8688.git
cd ultra-magic-8688

# 2. Create database and import schema
mysql -u root -p < schema.sql

# 3. Update DB credentials in src/config/DBConfig.java

# 4. Compile Java sources
javac -cp ".:lib/mysql-connector-j.jar" -d out src/**/*.java

# 5. Start the server
java -cp "out:lib/mysql-connector-j.jar" com.crimefile.server.Server

# 6. In another terminal, start a client
java -cp "out:lib/mysql-connector-j.jar" com.crimefile.client.Client
```

## 👩‍💻 Solo Project

This is an **individual project** demonstrating:
- Full-stack Java backend with JDBC persistence
- Socket programming with multithreaded client handling
- CLI-based UX design with role-based menu flows
- Secure password handling and session management

## 📚 Learning Outcomes

- Mastered Java **socket programming** and **multi-threading**
- Applied **JDBC** for persistent storage with MySQL
- Designed **role-based access** (citizen vs. admin) with different UI flows
- Practiced **concurrent programming** patterns in Java

## 🔗 Links

- 📁 **GitHub Repo:** [https://github.com/Farheen-CLR/ultra-magic-8688](https://github.com/Farheen-CLR/ultra-magic-8688)
- 👤 **Author:** [Farheen Ali](https://github.com/Farheen-CLR) · [LinkedIn](https://www.linkedin.com/in/farheen-ali-802898233) · [Portfolio](https://farheen-clr.github.io/portfolio/)

---

<p align="center"><i>Solo project built as part of the Masai School Full Stack curriculum — Java console application with MySQL persistence and Socket-based networking.</i></p>
