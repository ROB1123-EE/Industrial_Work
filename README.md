# 🛠️ Development Fundamentals Guide

> A visual reference covering **Project Setup**, **Git Workflow**, **MVC Architecture**, **Database Concepts**, **Authentication**, and **CRUD Operations**.

![Topic](https://img.shields.io/badge/Topic-Dev%20Fundamentals-blue)
![Sections](https://img.shields.io/badge/Sections-6-success)
![Docs](https://img.shields.io/badge/Type-Documentation-orange)

---

## 📑 Table of Contents

1. [Project Setup](#1️⃣-project-setup)
2. [Git Workflow](#2️⃣-git-workflow)
3. [MVC Architecture](#3️⃣-mvc-architecture)
4. [Database Concepts](#4️⃣-database-concepts)
5. [Authentication](#5️⃣-authentication)
6. [CRUD Operations](#6️⃣-crud-operations)

---

## 1️⃣ Project Setup

### 🌱 Environment

The development environment prepared for the project — ensures every developer has the same setup so the project runs consistently.

```mermaid
flowchart TD
    E[Environment Setup] --> E1[Install required software<br/>IDE, Git, Node.js, Java, Python]
    E --> E2[Set up the database]
    E --> E3[Environment variables<br/>.env file]
    E --> E4[Local development server]
    E --> E5[Build & run configuration]
    E --> E6[Operating system requirements]
```

> **Purpose:** Ensure every developer has the same setup so the project runs consistently.

### 📁 Project Structure

How the project files and folders are organized:

```
Project/
├── src/
├── components/
├── pages/
├── services/
├── models/
├── controllers/
├── database/
├── tests/
├── assets/
├── config/
├── docs/
└── README.md
```

> **Purpose:** Keep the code organized, maintainable, and easy for team members to understand.

### 📦 Dependencies

External libraries, frameworks, and packages the project relies on.

| Category | Examples |
|---|---|
| **Frontend Frameworks** | React, Angular |
| **Backend Frameworks** | Spring Boot, Express.js, Laravel |
| **Styling** | Bootstrap, Tailwind CSS |
| **Data/Networking** | MySQL Connector, Axios |

**Managed via package managers:**

![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)
![yarn](https://img.shields.io/badge/yarn-2C8EBB?style=flat&logo=yarn&logoColor=white)
![pip](https://img.shields.io/badge/pip-3776AB?style=flat&logo=python&logoColor=white)
![maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![gradle](https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white)

> **Purpose:** Reuse existing tools and reduce development time.

### 🤝 Team Workflow

How the team collaborates throughout development:

```mermaid
flowchart LR
    A[Receive task<br/>from PM] --> B[Create Git branch]
    B --> C[Develop feature]
    C --> D[Test locally]
    D --> E[Commit & push]
    E --> F[Create Pull Request]
    F --> G[Code review]
    G --> H[Merge to main]
    H --> I[QA testing]
    I --> J[Deploy to<br/>staging/production]
```

**Common tools:**

| Purpose | Tools |
|---|---|
| 🌿 Version Control | Git/GitHub or GitLab |
| 📋 Task Management | Jira or Trello |
| 💬 Communication | Slack or Microsoft Teams |

> **Purpose:** Help the team work efficiently, avoid code conflicts, and maintain software quality.

---

## 2️⃣ Git Workflow

Git Workflow is the process a development team follows to manage source code, track changes, and collaborate efficiently using Git.

### 🕓 Version Control

The system that records every change made to the source code over time.

| Purpose | Common Tools |
|---|---|
| Track code changes | Git |
| Restore previous versions if needed | GitHub |
| Allow multiple developers to work simultaneously | GitLab |
| Maintain project history | Bitbucket |

### 🌿 Branches

A branch is a separate copy of the code where developers can work without affecting the main project.

```mermaid
gitGraph
    commit id: "initial"
    branch develop
    checkout develop
    commit id: "setup"
    branch feature/login
    checkout feature/login
    commit id: "add login form"
    commit id: "add validation"
    checkout develop
    merge feature/login
    branch hotfix/payment-bug
    checkout hotfix/payment-bug
    commit id: "fix bug"
    checkout main
    merge hotfix/payment-bug
    checkout main
    merge develop
```

| Branch | Purpose |
|---|---|
| `main` / `master` | Stable production code |
| `develop` | Integration branch for ongoing development |
| `feature/*` | New features (e.g. `feature/login`) |
| `bugfix/*` | Bug fixes |
| `hotfix/*` | Urgent fixes for production |

> **Purpose:** Isolate work, reduce conflicts, and enable parallel development.

### 💾 Commits

A commit is a saved snapshot of the project's changes.

**Good commit message examples:**
```
Add user login page
Fix payment validation bug
Update database schema
```

> **Purpose:** Record changes, track who changed what and why, and support debugging/rollback.

### 🔄 Collaboration

```mermaid
flowchart TD
    C1[Pull latest code] --> C2[Create feature branch]
    C2 --> C3[Develop & test]
    C3 --> C4[Commit with clear messages]
    C4 --> C5[Push branch]
    C5 --> C6[Create PR / MR]
    C6 --> C7[Team reviews code]
    C7 --> C8{Approved?}
    C8 -->|Yes| C9[Merge into main/develop]
    C8 -->|No| C3
    C9 --> C10[Resolve conflicts if needed]
```

**Benefits:** better teamwork · code quality through review · easier conflict resolution · safer, more organized development.

---

## 3️⃣ MVC Architecture

**MVC (Model–View–Controller)** is a software design pattern that separates an application into three components to make development, testing, and maintenance easier.

```mermaid
flowchart LR
    subgraph MVC
    M[Model<br/>Data & Business Logic]
    V[View<br/>User Interface]
    Ctl[Controller<br/>Request Handler]
    end
    Ctl <--> M
    Ctl <--> V
```

| Component | Responsibilities | Example |
|---|---|---|
| 🗄️ **Model** | Interact with the database, process business rules, store/retrieve data | Fetching user information from a database |
| 🎨 **View** | Display information, receive user input, present data in a user-friendly format | Login page, dashboard, profile page |
| 🎮 **Controller** | Receive requests, process input, call the Model, return the View | Handling a login request and validating credentials |

### 🔁 Request Flow

```mermaid
sequenceDiagram
    actor User
    participant Controller
    participant Model
    participant Database

    User->>Controller: Sends request (e.g. clicks Login)
    Controller->>Model: Process request / retrieve data
    Model->>Database: Query data
    Database-->>Model: Return result
    Model-->>Controller: Return processed data
    Controller-->>View: Pass result
    View-->>User: Display response
```

### ✅ Benefits of MVC

- Separation of concerns
- Easier maintenance and testing
- Reusable components
- Better teamwork between frontend and backend developers
- Improved scalability for large applications

---

## 4️⃣ Database Concepts

Fundamental principles used to store, organize, and manage application data efficiently.

### 🔌 Database Connection

Allows an application to communicate with a database — connect to the server, execute SQL queries, and retrieve/insert/update/delete data.

**Common databases:**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)

### 📊 Tables

A table stores data in rows and columns.

| Student_ID | Name | Department |
|---|---|---|
| 101 | Rob | CSE |
| 102 | Tom | EEE |

- **Rows (Records):** Individual data entries
- **Columns (Fields):** Data attributes
- **Primary Key:** Uniquely identifies each record

> **Purpose:** Organize related data in a structured format.

### 🔗 Relationships

```mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : "has many"
    STUDENT }o--o{ COURSE : "enrolls in"
```

| Type | Description |
|---|---|
| **One-to-One (1:1)** | One record in Table A matches one record in Table B |
| **One-to-Many (1:N)** | One record in Table A can have many related records in Table B (e.g. one Department has many Students) |
| **Many-to-Many (M:N)** | Multiple records in Table A relate to multiple in Table B, via a junction table (e.g. Students ↔ Courses) |

> **Purpose:** Reduce data redundancy and maintain data integrity.

### 🔀 Migration Concept

A version-controlled way to create and modify the database schema.

**Common migration tasks:** create tables · add/remove columns · change data types · create indexes · roll back schema changes

| Benefit | Description |
|---|---|
| ⚡ Easy database updates | Apply schema changes consistently |
| 🤝 Team collaboration | No manual SQL scripts needed |
| 🌍 Consistency | Same schema across dev, test, and production |
| ↩️ Rollback support | Undo changes if an update causes issues |

---

## 5️⃣ Authentication

The process of verifying a user's identity and controlling access to application resources.

```mermaid
flowchart TD
    U[User enters credentials] --> A{Authentication<br/>Valid?}
    A -->|No| Fail[Access Denied]
    A -->|Yes| S[Create session /<br/>issue access token]
    S --> Auth{Authorization<br/>check role & permissions}
    Auth --> Access[User accesses permitted<br/>features & data]
```

### 🪪 Identity

Information that uniquely identifies a user: username, email address, employee ID, phone number.

> **Purpose:** Identify who is trying to access the system.

### 🔑 Authorization

Determines what an authenticated user is **allowed to do**.

| Role | Access |
|---|---|
| **Admin** | Full access to manage users and data |
| **Manager** | Can view reports and approve requests |
| **Employee** | Can access only their own information |

### 🛡️ Security

Common security practices:

- Password hashing (e.g. `bcrypt`)
- HTTPS encryption
- Multi-Factor Authentication (MFA)
- Secure session/token management (JWT)
- Input validation & protection against SQL Injection, XSS

### 👥 User Access

| User | Access |
|---|---|
| **Admin** | Full system access |
| **Manager** | Manage team and view reports |
| **Employee** | Access personal dashboard and assigned tasks |
| **Guest** | Limited read-only access |

---

## 6️⃣ CRUD Operations

**CRUD** represents the four basic operations performed on data in most software applications and databases.

```mermaid
flowchart LR
    C[Create ➕] --> R[Read 🔍]
    R --> U[Update ✏️]
    U --> D[Delete 🗑️]
    D -.-> C
```

| Operation | Description | Example |
|---|---|---|
| ➕ **Create** | Adding new data to the database | Register a new user, add a product |
| 🔍 **Read** | Retrieving or viewing existing data | View customer details, display product lists |
| ✏️ **Update** | Modifying existing data | Change a password, update product price |
| 🗑️ **Delete** | Removing data | Delete a customer account, remove a product |

### 💼 Business Applications

| System | CRUD Usage |
|---|---|
| 🎓 Student Management System | Add, view, update, and delete student records |
| 👔 Employee Management System | Manage employee information |
| 🛒 E-commerce System | Manage products, customers, and orders |
| 🏥 Hospital Management System | Manage patient records |
| 🏦 Banking System | Manage customer accounts and transactions |

### ✅ Benefits of CRUD

- Efficient data management
- Supports daily business operations
- Simplifies application development
- Ensures accurate and organized information
- Forms the foundation of most database-driven applications

---

## 📄 License

Feel free to use, adapt, and share this guide for educational purposes.

---

<p align="center">Made with ❤️ for developers learning the fundamentals</p>
