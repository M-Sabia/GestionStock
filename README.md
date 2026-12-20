<div align="center">

# 📦 GestionStock

### A desktop inventory management application for a school secretariat

**Final-year school project · Java · JavaFX · MySQL**

[![Java](https://img.shields.io/badge/Java-11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![JavaFX](https://img.shields.io/badge/JavaFX-11-2C2255?style=for-the-badge)](https://openjfx.io/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)

*A practical desktop application project combining user interface design, relational databases, and Java development.*

[✨ Features](#-features) · [🖼️ Screenshots](#️-screenshots) · [🛠️ Tech stack](#️-tech-stack) · [🚀 Getting started](#-getting-started)

</div>

---

## 🎯 Overview

**GestionStock** is a desktop application developed as a **final-year school project** to explore inventory management for a school secretariat.

The project brings together a **JavaFX desktop interface**, **FXML-based views**, and **MySQL database connectivity**. It demonstrates how a traditional administrative workflow can be supported by a purpose-built application instead of relying exclusively on manual records.

### 💡 Project goals

- 📋 Organize inventory-related information in one application.
- 🖥️ Provide an approachable interface for administrative staff.
- 🗄️ Work with persistent data in a relational database.
- 🧩 Integrate UI components, database access, and third-party libraries.
- 🏗️ Practice building and packaging a complete Java desktop project.

## ✨ Features

The repository showcases the following elements:

- 🔐 **Login screen** for application access.
- 🏠 **Main application window** for the stock management workflow.
- 🗃️ **MySQL integration** using JDBC through MySQL Connector/J.
- 🎨 **JavaFX + FXML interface** with CSS styling and JFoenix components.
- 🏷️ **ZXing dependency** for barcode/QR-code functionality.
- 📦 **Maven build** with configured JavaFX execution and JAR packaging plugins.

## 🖼️ Screenshots

Explore the application screenshots in the [📸 `screenshots/` directory](screenshots/).

| 🔐 Login window | 🏠 Main window |
| :---: | :---: |
| ![GestionStock - screenshot](screenshots/login.png) | ![GestionStock - screenshot](screenshots/main.png) |

## 🛠️ Tech stack

| Technology | Version / library | Role |
| :--- | :--- | :--- |
| ☕ **Java** | 11 | Core application language |
| 🖥️ **JavaFX** | 11.0.2 | Desktop user interface |
| 🧱 **FXML** | JavaFX FXML | Declarative UI layouts |
| 🎨 **JFoenix** | 9.0.9 | Material Design-inspired controls |
| 🐬 **MySQL** | Connector/J 8.0.18 | Relational database connectivity |
| 🏷️ **ZXing** | 3.4.0 | Barcode/QR-code library |
| 📦 **Apache Maven** | Maven project | Dependencies and build lifecycle |
| 🎨 **CSS** | JavaFX CSS | Interface styling |

## 🧱 Project structure

```text
GestionStock/
├── data/             # Project data and database-related resources
├── screenshots/      # Application screenshots
├── src/main/         # Application source code and resources
├── pom.xml           # Maven dependencies and build configuration
├── .gitignore
└── README.md
```

### ⚙️ Application entry points

The Maven configuration identifies:

- **JavaFX launcher:** `com.msabia.gestionstock.App`
- **Shaded JAR main class:** `com.msabia.gestionstock.Main`

These are separate build settings and should be kept consistent when changing the application's launch process.

## 🚀 Getting started

### ✅ Prerequisites

- **JDK 11**
- **Apache Maven**
- **MySQL Server** (for database-backed features)
- **Git** (optional, for cloning)

Check the installed tools:

```bash
java -version
mvn -version
```

### 📥 1. Clone the repository

```bash
git clone https://github.com/M-Sabia/GestionStock.git
cd GestionStock
```

### 🗄️ 2. Prepare the database

Inspect the files in [`data/`](data/) for the database schema or seed data and import the applicable SQL scripts into your local MySQL instance.

For example, you can create a local database with:

```sql
CREATE DATABASE gestionstock
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 🔧 3. Configure database access

Review the JDBC connection configuration in the source and adapt it to your local MySQL instance. **Do not commit real database passwords or other secrets.**

### ▶️ 4. Run the application

```bash
mvn javafx:run
```

### 📦 5. Build the project

```bash
mvn clean package
```

Maven writes build outputs to `target/`. The project configures the Maven Shade Plugin; whether the resulting JAR launches directly depends on the JavaFX runtime and target environment.

## 🧠 What I learned

This project offered hands-on experience with several parts of desktop application development:

- ☕ **Object-oriented programming:** organizing a Java application around distinct responsibilities.
- 🎛️ **Event-driven UI development:** connecting interface interactions with application behavior.
- 🗄️ **Relational databases:** working with SQL and JDBC connectivity.
- 🎨 **Interface design:** combining FXML, JavaFX controls, and CSS.
- 🔌 **Library integration:** incorporating JFoenix and ZXing through Maven.
- 🧰 **Build tooling:** managing dependencies, application entry points, and packaging.

## 👨‍💻 Author

**Miguel Sabia**  
[GitHub profile](https://github.com/M-Sabia)
