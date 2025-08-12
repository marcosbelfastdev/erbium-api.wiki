---

## **Getting-Started.md**
```markdown
# Getting Started

This page walks you through setting up the **Erbium API** framework and running your first test.

---

## Prerequisites
- **Java 21** (or compatible with your branch target)
- **Maven 3.9+**
- Internet connection to pull dependencies
- A GitHub account if you want to fork the repository

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/marcosbelfastdev/erbium-api.git
cd erbium-api
git checkout release/v0.2.0-alpha


### 2. Or clone just the erbium-client repository which contains Erbium dependency
```bash
git clone https://github.com/marcosbelfastdev/erbium-client.git
cd erbium-client
git checkout master

## First Test Example (JUnit)

@Test
void exampleLoginTest() {
    Workspace.create()
        .collection("Auth")
        .endpoint("Login")
        .post("/login")
        .body("{\"user\":\"test\",\"password\":\"pass\"}")
        .submit();

}
