# 📐 Project Planning & Design Guide

> A visual reference covering **Project Planning**, **Database Design**, **UI/UX Design**, **Figma**, **Wireframing**, and **Software Architecture (MVC)**.

![Topic](https://img.shields.io/badge/Topic-Planning%20%26%20Design-blue)
![Sections](https://img.shields.io/badge/Sections-6-success)
![Docs](https://img.shields.io/badge/Type-Documentation-orange)

---

## 📑 Table of Contents

1. [Project Planning](#1️⃣-project-planning)
2. [Database Design](#2️⃣-database-design)
3. [UI / UX Design](#3️⃣-ui--ux-design)
4. [Figma](#4️⃣-figma)
5. [Wireframing](#5️⃣-wireframing)
6. [Software Architecture (MVC)](#6️⃣-software-architecture-mvc)

---

## 1️⃣ Project Planning

**Project Planning** is the process of defining how a software project will be completed successfully *before any coding begins*. It identifies the objectives, scope, schedule, resources, budget, team responsibilities, and technologies.

```mermaid
flowchart TD
    P[Project Planning] --> P1[What will be built?<br/>Scope & Features]
    P --> P2[Who will build it?<br/>Team Structure]
    P --> P3[How long will it take?<br/>Timeline]
    P --> P4[Which technology<br/>will be used?]
```

### 🎯 What Will Be Built? (Scope)

**Example: Student Management System**
- Student registration
- Login system
- Dashboard
- Student list
- Add / Edit / Delete student
- Reports

### 👥 Who Will Build It? (Team Structure)

```mermaid
flowchart TD
    PM[👔 Project Manager] --> BA[📋 Business Analyst]
    PM --> UX[🎨 UI/UX Designer]
    PM --> FE[🖥️ Frontend Developer]
    PM --> BE[⚙️ Backend Developer]
    PM --> DBE[🗄️ Database Engineer]
    PM --> QA[🧪 QA Engineer]
    PM --> DO[🚀 DevOps Engineer]
```

| Role | Responsibilities |
|---|---|
| 👔 **Project Manager** | Plans, organizes, and manages the project; creates schedules, assigns tasks, monitors progress, manages risks, communicates with stakeholders |
| 📋 **Business Analyst** | Collects, analyzes, and documents client requirements; bridges the client and dev team |
| 🎨 **UI/UX Designer** | Designs the interface and user experience; creates wireframes, prototypes, and visual designs |
| 🖥️ **Frontend Developer** | Builds the client-side interface (HTML, CSS, JS, frameworks); ensures responsiveness and usability |
| ⚙️ **Backend Developer** | Builds server-side logic, APIs, database integration, authentication, and security |
| 🗄️ **Database Engineer** | Designs and manages the database structure, relationships, and performance |
| 🧪 **QA Engineer** | Tests the software, identifies bugs, ensures quality before deployment |
| 🚀 **DevOps Engineer** | Manages deployment, infrastructure, CI/CD pipelines, monitoring, and maintenance |

### ⏱️ How Long Will It Take? (Timeline)

```mermaid
gantt
    title Example Project Timeline
    dateFormat  X
    axisFormat %s
    section Phases
    Requirement Analysis   :a1, 0, 7d
    Planning                :a2, after a1, 3d
    UI/UX Design            :a3, after a2, 7d
    Development              :a4, after a3, 28d
    Testing                  :a5, after a4, 7d
    Deployment                :a6, after a5, 2d
```

| Phase | Duration | Description |
|---|---|---|
| 🔍 **Requirement Analysis** | ~1 week | Gather, analyze, and document client requirements |
| 🗂️ **Planning** | ~3 days | Schedule, resources, responsibilities, cost, risk, and tech stack |
| 🎨 **UI/UX Design** | ~1 week | Wireframes, prototypes, and interface design |
| 💻 **Development** | ~4 weeks | Build frontend, backend, database integration, and APIs |
| 🧪 **Testing** | ~1 week | Functional, integration, performance, and usability testing |
| 🚀 **Deployment** | ~2 days | Deploy, configure, and monitor the production release |

### 🧰 Which Technology Will Be Used?

| Layer | Options |
|---|---|
| **Frontend** | HTML, CSS, JavaScript, React |
| **Backend** | Laravel, Node.js, Django, Spring Boot |
| **Database** | MySQL, PostgreSQL, MongoDB |
| **Version Control** | Git & GitHub |
| **Design Tool** | Figma |
| **Cloud/Hosting** | AWS, Azure, DigitalOcean |

---

## 2️⃣ Database Design

**Database Design** is the process of organizing and structuring data so it can be stored, managed, and retrieved efficiently — the heart of every software application.

### 🔑 Primary Key

A column that **uniquely identifies** each record in a table. No duplicates, no NULLs.

| Student_ID (PK) | Name | Department |
|---|---|---|
| 101 | Rob | CSE |
| 102 | Ahmed | EEE |
| 103 | Rahim | BBA |

### 🔗 Foreign Key

A column that links one table to another by referencing the primary key of another table.

| Order_ID | Student_ID (FK) |
|---|---|
| 5001 | 101 |
| 5002 | 102 |

### 🧩 Relationship Types

```mermaid
erDiagram
    PERSON ||--|| PASSPORT : has
    TEACHER ||--o{ STUDENT : teaches
    STUDENT }o--o{ COURSE : "enrolls in"
```

| Type | Description | Example |
|---|---|---|
| **1:1 — One-to-One** | One record in Table A ↔ one record in Table B | One Person → One Passport |
| **1:N — One-to-Many** | One record in Table A ↔ many records in Table B | One Teacher → Many Students |
| **M:N — Many-to-Many** | Many records in A ↔ many records in B, via a junction table | Many Students ↔ Many Courses |

### 🗂️ Example: Junction Table

**Students**

| Student_ID | Name |
|---|---|
| 101 | Rob |
| 102 | Ahmed |

**Courses**

| Course_ID | Course Name |
|---|---|
| C101 | Database |
| C102 | Programming |

**Enrollment (Junction Table)**

| Student_ID | Course_ID |
|---|---|
| 101 | C101 |
| 101 | C102 |
| 102 | C101 |

### ✅ Advantages of Good Database Design

- Organizes data efficiently
- Reduces data redundancy
- Improves data integrity and consistency
- Speeds up data retrieval and processing
- Enhances database security
- Makes the system easier to maintain and scale
- Supports reliable relationships between data

---

## 3️⃣ UI / UX Design

UI and UX work together but serve different purposes: **UI** focuses on *appearance*, **UX** focuses on *how users interact* with the application.

```mermaid
flowchart LR
    subgraph UI["🎨 UI - User Interface"]
    U1[Buttons, icons, menus]
    U2[Colors & typography]
    U3[Page layouts]
    U4[Visual consistency]
    end
    subgraph UX["🧭 UX - User Experience"]
    X1[User flows]
    X2[Navigation]
    X3[Fewer unnecessary steps]
    X4[User satisfaction]
    end
```

### 🎨 UI (User Interface)

Focuses on look, layout, and presentation.

**Example — Student Management System:**
- Login page with username and password fields
- Blue "Login" button
- Dashboard with cards and navigation menu
- Student list displayed in a table
- Add Student form

### 🧭 UX (User Experience)

Focuses on how users *feel* while using the app.

**Example:**
- Login requires only one click
- Navigation menu is easy to find
- Students can be added in under one minute
- Search quickly finds records
- Error messages clearly explain problems

### ⚖️ Bad UI vs Good UI

| ❌ Bad UI | ✅ Good UI |
|---|---|
| Confusing navigation | Clear navigation |
| Small or unreadable text | Readable fonts |
| Too many colors | Consistent colors |
| Inconsistent button styles | Consistent button styles |
| Poor spacing | Proper spacing |
| Slow or cluttered screens | Clean layout |
| Buttons in wrong places | Easy-to-find buttons |

### 🌟 Importance of UI/UX Design

- Improves user satisfaction
- Makes applications easier to learn and use
- Reduces user errors
- Increases productivity
- Enhances accessibility
- Creates a professional appearance
- Encourages continued use

### 🍔 Real-World Example: Food Delivery App

| UI | UX |
|---|---|
| Attractive food images | Easy restaurant search |
| Green "Order Now" button | Ordering takes only a few steps |
| Modern fonts | Fast, secure payment |
| Clean home screen | Real-time order tracking |

---

## 4️⃣ Figma

**Figma** is a cloud-based UI/UX design and prototyping tool that lets designers and developers collaborate in real time.

```mermaid
mindmap
  root((Figma))
    Frames
    Components
    Auto Layout
    Icons
    Color Styles
    Typography
```

### 🖼️ Frames

The main container representing a screen or section.

**Example — Student Management System:** Login Screen · Dashboard · Student List · Add Student Page · Settings Page (each in its own Frame)

### 🧱 Components

Reusable design elements — created once, used everywhere.

**Examples:** Login Button, Navigation Bar, Sidebar, Search Box, Student Card, Footer

> **Advantages:** Saves time · Maintains design consistency · Easy to update

### 📐 Auto Layout

Automatically arranges and spaces elements — creates responsive designs that adapt as content changes.

> **Example:** If a button's text changes from "Login" to "Sign In", Auto Layout resizes the button automatically — no manual redesign needed.

### 🔣 Icons

Small graphical symbols for actions or features (Home, Profile, Search, Settings, Delete, Edit, Add).

> **Advantages:** Saves space · Improves usability · Faster navigation · Better visual appeal

### 🎨 Color Styles

| Style | Color |
|---|---|
| Primary | 🔵 Blue |
| Secondary | ⚪ White |
| Success | 🟢 Green |
| Warning | 🟠 Orange |
| Error | 🔴 Red |
| Background | ⚫ Light Gray |

### ✍️ Typography

| Element | Font Size |
|---|---|
| Main Heading | 32px |
| Subheading | 24px |
| Body Text | 16px |
| Button Text | 14px |

**Good typography practices:** readable fonts · consistent sizes · appropriate spacing · limited font families · sufficient color contrast

---

## 5️⃣ Wireframing

**Wireframing** is the process of creating a simple visual blueprint of a screen — focused on layout and structure, not colors or graphics.

```mermaid
flowchart LR
    W1[Low-Fidelity<br/>Boxes & lines] --> W2[Mid-Fidelity<br/>Labels, buttons, forms] --> W3[High-Fidelity<br/>Fonts, icons, colors]
```

### 🎯 Purpose of Wireframing

- Visualize the application's structure
- Plan the layout of each screen
- Improve communication among designers, developers, and clients
- Identify design problems early
- Save development time and cost

### 🧩 Elements of a Wireframe

Header · Navigation Menu · Sidebar · Buttons · Input Fields · Search Box · Tables · Image Placeholders · Footer

### 🎚️ Types of Wireframes

| Type | Description |
|---|---|
| **Low-Fidelity** | Simple sketch — boxes for images, lines for text, basic buttons |
| **Mid-Fidelity** | Adds spacing, labels, forms, and navigation (still no final colors) |
| **High-Fidelity** | Closely resembles the final product — fonts, icons, colors, interactivity |

### ✅ Advantages of Wireframing

- Clarifies project requirements
- Improves team communication
- Detects usability issues early
- Reduces redesign costs
- Speeds up development
- Helps clients visualize the final product

### 📋 Example: Student Management System Wireframes

```mermaid
flowchart TD
    L[Login Page<br/>Logo, Username, Password,<br/>Login button, Forgot Password] 
    D[Dashboard<br/>Sidebar, Top nav,<br/>Statistics, Recent activities]
    S[Student List<br/>Search box, Student table,<br/>Edit/Delete/Add buttons]
    A[Add Student<br/>Name, ID, Department,<br/>Email, Submit button]

    L --> D --> S --> A
```

---

## 6️⃣ Software Architecture (MVC)

**Software Architecture** is the high-level structure of a system — how components are organized, how they communicate, and how responsibilities are divided.

### 🏛️ What is MVC?

**MVC (Model–View–Controller)** separates an application into three independent components.

```mermaid
flowchart LR
    subgraph MVC["MVC Architecture"]
    M[🗄️ Model<br/>Data & Business Logic]
    V[🎨 View<br/>User Interface]
    C[🎮 Controller<br/>Request Handler]
    end
    C <--> M
    C <--> V
```

| Component | Responsibilities | Example (Student Management System) |
|---|---|---|
| 🗄️ **Model** | Connects to the database, performs CRUD, validates business rules | Store, update, delete, and retrieve student records |
| 🎨 **View** | Displays data, shows forms/buttons, receives input | Login page, Dashboard, Student List, Add Student form |
| 🎮 **Controller** | Receives requests, validates input, calls the Model, returns the View | Handles login requests and returns Dashboard or error |

### 🔁 MVC Workflow

```mermaid
sequenceDiagram
    actor User
    participant View as View (Login Page)
    participant Controller
    participant Model
    participant Database

    User->>View: Enter username & password
    View->>Controller: Submit login request
    Controller->>Model: Verify credentials
    Model->>Database: Query user data
    Database-->>Model: Return result
    Model-->>Controller: Validation result
    Controller-->>View: Return Dashboard or Error
    View-->>User: Display response
```

### ✅ Advantages of MVC

- Separates responsibilities clearly
- Makes code easier to maintain
- Supports parallel development by different teams
- Improves code reusability
- Simplifies testing and debugging
- Makes applications easier to scale

### 🛒 Example: Online Shopping Website

| Component | Contains |
|---|---|
| 🗄️ **Model** | Products, Customers, Orders, Payments |
| 🎨 **View** | Home page, Product page, Shopping cart, Checkout page |
| 🎮 **Controller** | Handles login, processes orders, manages payments, updates order status |

---

## 📄 License

Feel free to use, adapt, and share this guide for educational purposes.

---

<p align="center">Made with ❤️ for developers learning project planning & design</p>
