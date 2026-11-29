# PearlMart Inventory Management System

> CMPS310 Software Engineering – Fall 2026 | Group 4 – Milestone 2

PearlMart is a medium-sized retail store. This project replaces its manual record keeping with an automated inventory management system that supports warehouse and billing-counter activities as one consistent system.

- **Milestone 1** covered requirements analysis (DFDs, use cases), object-oriented design (class diagram) and Scrum-based project management.
- **Milestone 2** covers the design and implementation of a working Java/JavaFX prototype for two use cases: **UC04 – Add Goods** and **UC13 – Process Sale**. Both use cases share one inventory, so a sale reduces the same stock that Add Goods increases. The milestone also includes constraints and non-functional requirements, test cases, two design patterns (Observer and Builder) and Scrum-based project management.

---

## Team Members

| # | Student Name     | QUID      | GitHub Username   | Scrum Role    |
|---|------------------|-----------|-------------------|---------------|
| 1 | Shimaa Mohamed   | 202212290 | shimaa-sm2212290  | Scrum Master  |
| 2 | Shaima Al-Sayadi | 202204874 | SAshouq           | Product Owner |
| 3 | Shouq Al-Mannai  | 202402316 | Shaima104         | Developer     |

> Note: all members also act as Developers and contribute to and review substantive work.

---

## Project Links

| Item | Link |
|------|------|
| Group Repository | https://github.com/shimaa-sm2212290/team-B52-G4 |

---

## Product Goal

Give PearlMart one consistent, automated inventory system: goods that are added are immediately available for sale, and every sale updates the stock and the inventory movements, so employees no longer keep manual records.

---

## What the Prototype Does

| Screen | What it does |
|--------|--------------|
| **Add Goods (UC04)** | Adds a new item or increases the stock of an existing item, with validation and a confirmation step. |
| **Process Sale (UC13)** | Starts a sale, adds items, requests the total (with discount and tax), confirms or cancels the sale and issues a receipt. |
| **Inventory** | Shows the shared stock and the inventory movements (ADD and SALE). It refreshes automatically after every change. |

The prototype starts with 1,000 sample items.

---

## Design Patterns

| Pattern | Category | Where it is used |
|---------|----------|------------------|
| **Observer** | Behavioral | `InventoryContainer` notifies the Inventory tab whenever the stock changes. |
| **Builder** | Creational | `ItemInfo.Builder` creates an item step by step (seven attributes, two optional). |

---

## Sprint Plan

| Milestone | Sprint | Start Date | End Date | Sprint Goal |
|-----------|--------|-----------|----------|-------------|
| Milestone 1 | Sprint 1 | 28-Sep-2026 | 11-Oct-2026 | DFDs + Use Cases |
| Milestone 1 | Sprint 2 | 12-Oct-2026 | 18-Oct-2026 | Use case specifications + Class diagram |
| Milestone 2 | Sprint 1 | 8-Nov-2026 | 20-Nov-2026 | Task1 & Task 2 |
| Milestone 2 | Sprint 2 | 21-Nov-2026 |29-Nov-2026 | Task 3 & Task 4 & Task5 & Task 6 |

---

## Workflow

1. Create or pick a GitHub Issue (with acceptance criteria, one assignee, and type/priority/phase labels).
2. Create a branch linked to the issue.
3. Open a Pull Request linked to the issue.
4. A teammate reviews the PR.
5. Merge into `main` after approval.

Board columns: **Todo → In Progress → In Review → Done**

---

## Repository Structure

```
.
├── README.md
├── Milestone-1/
│   ├── Report (Word document)
│   ├── VPP source files (Visual Paradigm)
│   └── Scrum evidence (screenshots / exported views)
└── Milestone-2/
    ├── Report (Word document)
    ├── PearlMart (Eclipse project: Java/JavaFX source code)
    ├── VPP source files (Visual Paradigm)
    └── Scrum evidence (screenshots / exported views)
```

---

## How to Run the Prototype

1. Open the `PearlMart` folder as a project in Eclipse.
2. Add the JavaFX SDK to the project's modulepath/classpath.
3. Run `Main.java` with the JavaFX VM arguments for the SDK on your computer.

---

## Tools

- Java and JavaFX (Eclipse)
- GitHub (Issues, Projects, Pull Requests)
- Visual Paradigm (class, sequence and pattern diagrams)
- Microsoft Word (report)
