# 🧪 Erbium API – Overview

Welcome to the **Erbium API** Wiki!  
A modular, fluent testing framework for **RESTful APIs** with first-class support for **Java**, **JUnit 5**, and **Postman collections**.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **Fluent Syntax** | Build readable tests with chainable methods. |
| **Postman-Compatible** | Import/export Postman collections and environments. |
| **Dynamic Variables** | Manage test data across requests automatically. |
| **Triggers & Hooks** | Run pre- and post-request logic. |
| **JUnit 5 Integration** | Plug directly into your CI/CD pipelines. |
| **Output Routing** | Send logs to console, files, or custom reports. |

---

## 🏗 Architecture

```text
╔════════════════╗
║   Workspace    ║  – High-level container for all tests.
╚═════╤══════════╝
      │
      ▼
╔════════════════╗
║  Collection    ║  – Group of related endpoints (e.g., "Auth API").
╚═════╤══════════╝
      │
      ▼
╔════════════════╗
║   Endpoint     ║  – Defines HTTP method, URL, headers, body.
╚═════╤══════════╝
      │
      ▼
╔════════════════╗
║ Request/Response║ – Executes the request and validates results.
╚════════════════╝
