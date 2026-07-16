# 🚀 Software Development Life Cycle (SDLC)

> A complete, visual guide to the 7 phases every software project goes through — from the first client meeting to long-term maintenance.

![Status](https://img.shields.io/badge/Topic-SDLC-blue)
![Phases](https://img.shields.io/badge/Phases-7-success)
![Docs](https://img.shields.io/badge/Type-Documentation-orange)

---

## 📌 Overview

The **Software Development Life Cycle (SDLC)** is the structured process a software team follows to plan, build, test, and deliver a product. It ensures that every project moves logically from an idea to a fully working, maintained application.

```mermaid
flowchart LR
    A[1️⃣ Requirement<br/>Analysis] --> B[2️⃣ Planning]
    B --> C[3️⃣ System<br/>Design]
    C --> D[4️⃣ Development]
    D --> E[5️⃣ Testing]
    E --> F[6️⃣ Deployment]
    F --> G[7️⃣ Maintenance]
    G -.feedback loop.-> A

    style A fill:#4f8ef7,color:#fff
    style B fill:#4f8ef7,color:#fff
    style C fill:#4f8ef7,color:#fff
    style D fill:#4f8ef7,color:#fff
    style E fill:#4f8ef7,color:#fff
    style F fill:#4f8ef7,color:#fff
    style G fill:#4f8ef7,color:#fff
```

---

## 📑 Table of Contents

1. [Requirement Analysis](#1️⃣-requirement-analysis)
2. [Planning](#2️⃣-planning)
3. [System Design](#3️⃣-system-design)
4. [Development](#4️⃣-development)
5. [Testing](#5️⃣-testing)
6. [Deployment](#6️⃣-deployment)
7. [Maintenance](#7️⃣-maintenance)

---

## 1️⃣ Requirement Analysis

Every software project starts with a meeting between the **client** and the company's **analysis team**. The client explains the project goals, required features, target users, and business needs. The **Business Analyst** collects this information and prepares the **Software Requirement Specification (SRS)** document.

```mermaid
flowchart TD
    R[Requirement Analysis] --> R1[Business Requirements]
    R --> R2[User Requirements]
    R --> R3[Functional Requirements]
    R --> R4[Non-Functional Requirements]
    R --> R5[System Requirements]
```

| Type | Description | Example |
|---|---|---|
| 🎯 **Business Requirements** | Overall business goals and project objectives | Increase online sales by creating an e-commerce platform |
| 👤 **User Requirements** | What end users need from the system | Users should be able to register, log in, and reset passwords |
| ⚙️ **Functional Requirements** | What the system must *do* | Product search, order placement, payment processing, report generation |
| 🛡️ **Non-Functional Requirements** | Quality attributes of the system | Performance, security, reliability, scalability, usability |
| 💻 **System Requirements** | Technical environment and constraints | OS, database, hardware, network, APIs, software dependencies |

---

## 2️⃣ Planning

After requirements are finalized, the **Project Manager** creates a project plan — estimating the timeline, budget, required resources, and possible risks. Team members are then assigned their specific work.

```mermaid
mindmap
  root((Planning))
    Project Scope Planning
    Resource Planning
    Deadline Planning
    Cost Planning
    Risk Planning
    Communication Planning
```

| Type | Description |
|---|---|
| 🗂️ **Project Scope Planning** | Defines objectives, features, deliverables, and boundaries |
| 👥 **Resource Planning** | Determines required team members, software, hardware, and other resources |
| ⏱️ **Deadline Planning** | Creates the project timeline, milestones, and development schedule |
| 💰 **Cost Planning** | Estimates total cost — development, testing, deployment, and maintenance |
| ⚠️ **Risk Planning** | Identifies potential risks and prepares mitigation strategies |
| 💬 **Communication Planning** | Defines how information flows between client, PM, developers, testers, and stakeholders |

---

## 3️⃣ System Design

The design team prepares the overall **system architecture**, **database structure**, **UI**, and **UX**. Technical decisions such as programming languages, frameworks, and development tools are finalized here.

```mermaid
flowchart LR
    D[System Design] --> D1[Architectural Design]
    D --> D2[Database Design]
    D --> D3[User Interface Design]
    D --> D4[Component Design]
    D --> D5[Security Design]
```

| Type | Description |
|---|---|
| 🏗️ **Architectural Design** | Overall software architecture, modules, and their interactions |
| 🗄️ **Database Design** | Database structure, tables, relationships, and data storage |
| 🎨 **User Interface Design** | Wireframes, layouts, navigation, and user experience |
| 🧩 **Component Design** | Breaks the system into modules and defines their functionality |
| 🔒 **Security Design** | Authentication, authorization, encryption, backups, and other security measures |

---

## 4️⃣ Development

Developers begin implementing the project according to the design documents. **Frontend**, **backend**, **database**, and **APIs** are developed in parallel, with regular code reviews and version control ensuring quality and collaboration.

```mermaid
flowchart TD
    Dev[Development] --> Dv1[Frontend Development]
    Dev --> Dv2[Backend Development]
    Dev --> Dv3[Database Development]
    Dev --> Dv4[API Development & Integration]
    Dev --> Dv5[Version Control & Code Review]
    Dev --> Dv6[Unit Testing]
```

| Type | Description |
|---|---|
| 🖥️ **Frontend Development** | Develops the user interface (UI) that users interact with |
| ⚙️ **Backend Development** | Implements business logic, server-side functionality, and APIs |
| 🗃️ **Database Development** | Creates and manages the database, tables, queries, and relationships |
| 🔗 **API Development & Integration** | Develops and integrates APIs for cross-system/module communication |
| 🌿 **Version Control & Code Review** | Uses tools like Git to manage source code and review quality |
| ✅ **Unit Testing** | Developers test individual functions/modules before handoff to QA |

> 💡 **Tip:** This is the phase where your `git init`, feature branches, and pull requests come to life.

---

## 5️⃣ Testing

Once development is complete, the **QA team** tests every feature to ensure the software works correctly. Functional, performance, security, and usability testing are all performed, with bugs reported back to developers.

```mermaid
flowchart LR
    T[Testing] --> T1[Unit Testing]
    T --> T2[Integration Testing]
    T --> T3[System Testing]
    T --> T4[Performance Testing]
    T --> T5[Security Testing]
    T --> T6[User Acceptance Testing]
```

| Type | Description |
|---|---|
| 🔬 **Unit Testing** | Tests individual functions or modules |
| 🔄 **Integration Testing** | Verifies different modules/components work together properly |
| 🧪 **System Testing** | Tests the complete system against all requirements |
| ⚡ **Performance Testing** | Evaluates speed, responsiveness, scalability, and stability |
| 🛡️ **Security Testing** | Identifies vulnerabilities and protects against unauthorized access |
| 👍 **User Acceptance Testing (UAT)** | Client/end users confirm the software meets business needs before go-live |

---

## 6️⃣ Deployment

After successful testing and client approval, the software is **deployed to production**. The application is configured, databases are migrated if necessary, and the system becomes available to end users.

```mermaid
flowchart LR
    Dp[Deployment] --> Dp1[Production Environment Setup]
    Dp1 --> Dp2[Application Deployment]
    Dp2 --> Dp3[Database Migration]
    Dp3 --> Dp4[System Verification]
    Dp4 --> Dp5[Go-Live & Monitoring]
```

| Type | Description |
|---|---|
| 🖧 **Production Environment Setup** | Configure the production server, database, and infrastructure |
| 📦 **Application Deployment** | Upload and install the software on the production server/cloud |
| 🔁 **Database Migration** | Transfer and configure the database, including tables, data, and settings |
| ✔️ **System Verification** | Final checks to ensure the application runs correctly in production |
| 🟢 **Go-Live & Monitoring** | Software goes live; performance is continuously monitored |

---

## 7️⃣ Maintenance

Following deployment, the company continuously monitors the application. Bugs are fixed, security updates are applied, performance is improved, and new features are added based on feedback and evolving business needs.

```mermaid
flowchart TD
    M[Maintenance] --> M1[Corrective Maintenance]
    M --> M2[Adaptive Maintenance]
    M --> M3[Perfective Maintenance]
    M --> M4[Preventive Maintenance]
```

| Type | Description |
|---|---|
| 🩹 **Corrective Maintenance** | Fixes bugs and errors discovered after release |
| 🔄 **Adaptive Maintenance** | Updates software for new OS, hardware, or business changes |
| ✨ **Perfective Maintenance** | Improves performance/usability and adds new features |
| 🛡️ **Preventive Maintenance** | Refactors code, updates security, prevents future issues |

---

## 🔁 The Full Cycle at a Glance

```mermaid
graph TB
    subgraph SDLC["Software Development Life Cycle"]
    direction LR
    P1[1. Requirement<br/>Analysis] --> P2[2. Planning]
    P2 --> P3[3. System<br/>Design]
    P3 --> P4[4. Development]
    P4 --> P5[5. Testing]
    P5 --> P6[6. Deployment]
    P6 --> P7[7. Maintenance]
    end
    P7 -.->|New requirements| P1
```

---

## 📄 License

Feel free to use, adapt, and share this guide for educational purposes.

---

<p align="center">Made with ❤️ for developers learning the SDLC</p>
