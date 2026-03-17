# Flatpay — Data Solutions Engineer Case

## Context

Flatpay provides payment terminals to small and medium-sized merchants.  
Merchant activity is largely visible through transaction volume and frequency.

Retention teams monitor merchant transaction activity to detect early signs of churn and proactively reach out to merchants who may be at risk.

In this exercise you will build a **small internal tool** that helps retention agents:

- monitor merchant activity
- identify customers at risk of churn
- log retention interactions

The goal is to demonstrate how you design and implement a **small data-powered application**.

---

# The Problem

Retention agents currently lack a simple interface that combines:

- transaction activity
- risk indicators
- retention interaction history

Your task is to design and implement a lightweight internal tool that surfaces this information.

---

# Data Available

A PostgreSQL database is provided containing the following tables.

### `dim_customer`

Customer dimension table.

Contains basic merchant metadata.

### `fct_transactions`

Fact table containing payment transactions processed by each merchant.

Each record represents a processed transaction.

---

# What You Should Build

Design a small application that allows retention agents to explore merchant activity.

The tool should support the following workflows.

---

## Customer Overview

Provide an overview of customers including key activity indicators.

Suggested metrics:

- Total transaction volume (last 90 days)
- Number of transactions (last 90 days)
- Days since last transaction

Each customer should also have a **status classification**:

- Active
- At Risk
- Inactive

The classification logic is **intentionally undefined**.  
Define rules you believe would be useful for a retention team.

Your logic should be:

- explainable
- adjustable
- grounded in the available data

---

## Customer Detail View

Allow agents to explore a single customer in more detail.

This page should include:

- full transaction history
- aggregated monthly transaction volume
- history of retention interactions

The goal is to give agents context before contacting a merchant.

---

## Retention Interaction Logging

Allow agents to log interactions with merchants.

Create functionality to store retention calls in a table such as:

```
retention_calls
```

Suggested fields:

- customer_id
- call_timestamp
- outcome
- notes

The interface should allow agents to record calls without refreshing the entire page.

---

# Starter Project

A minimal starter project is included.

```
data-solutions-engineer-project/
├── frontend/
│   └── index.html
├── backend/
│   ├── package.json
│   └── server.js
├── database/
│   ├── schema.sql
│   └── seed.sql
└── README.md
```

The project currently serves a basic page from a Node.js backend.

You are free to modify or restructure the project as needed.

---

# Technical Expectations

You may choose your preferred tools, but typical solutions include:

- **Next.js / React**
- **Node.js** API routes
- **PostgreSQL** ORM usage is optional.

We encourage solutions that emphasize:

- clear structure
- sensible abstractions
- maintainability

Avoid unnecessary complexity.

---

# Evaluation Criteria

We will evaluate submissions based on:

### Data reasoning

- sensible churn/risk classification logic
- appropriate aggregation of transaction data

### Architecture

- separation between API, UI, and data access
- maintainable project structure

### Code quality

- readability
- simplicity
- consistency

### Product thinking

- does the tool solve the retention workflow effectively?

Pixel-perfect UI is **not expected**.

---

# Time Expectation

This exercise is designed to take approximately:

**2–4 hours**

Please do not feel the need to spend extra time on this. We're not looking for perfection! Focus on demonstrating how you approach the problem rather than building a fully polished product.

---

## Database Setup

### 1. Install PostgreSQL

Ensure PostgreSQL is installed locally.

### 2. Create the database

```bash
createdb data_solutions_project
```

Windows alternative:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\createdb.exe" -U postgres data_solutions_project
```

### 3. Restore schema and seed data

```bash
psql -U postgres -d data_solutions_project -f database/seed.sql
```

Windows alternative:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres -d data_solutions_project -f database/seed.sql
```

After running this command the following tables will be populated:

- `dim_customer`
- `fct_transactions`

---

## README Requirements

Please include a short README explaining:

- Your **customer risk classification logic**
- **Architectural decisions**
- Any **trade-offs** you made

---

## Submission

Submit either:

- A **GitHub repository**, or
- A **ZIP file** containing the project

Include clear setup instructions.

Bonus points if you include a **live deployed version**.