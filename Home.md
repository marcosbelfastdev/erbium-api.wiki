# Erbium API Testing Framework

## Overview
The **Erbium API Testing Framework** is a comprehensive Java-based solution for testing RESTful APIs.  
It offers a fluent, chainable interface for intuitive, maintainable, and scalable API test automation—bridging the gap between manual tools like Postman and fully automated, code-driven testing.

---

## 🚀 Key Features

### Core Capabilities
- **Workspace Abstraction** – Organize API tests into logical workspaces with collections of endpoints and environments.  
- **Collection & Endpoint Management** – Model API endpoints as first-class objects, grouped into modular collections.  
- **Postman Integration** – Import Postman collections and set up environment variables seamlessly.  
- **Chainable Fluent API** – Write expressive, readable test scenarios with fluent syntax.  
- **Dynamic Variable Replacement** – Use placeholders (e.g., `{{token}}`) automatically replaced from environment data.  
- **Custom Scripts** – Attach pre/post-processing scripts to endpoints or collections.  
- **Header Automation** – Automate header management (including authentication tokens).  
- **JUnit, TestNG & Cucumber Support** – Compatible with industry-standard testing frameworks.

### Advanced Features
- **Reusability & Modularity** – Define collections, endpoints, and environments once, reuse across tests.  
- **Extensibility** – Add custom logic, scripts, or integrations to match business needs.

---

## 🏗 Architecture

### Core Concepts
- **Workspace** – Top-level container for collections and environments.  
- **Collection** – Group of related API endpoints.  
- **Endpoint** – Represents a single API operation (method, URL, headers, body, etc.).  
- **Environment** – Key-value store for request variables.  
- **Script/Trigger** – Custom logic attached to headers, request bodies, submissions, and responses.

### Key Classes

**Core Components (`base.components.core.user`)**
- `Workspace` – Organizes tests.
- `Collection` – Groups related endpoints.
- `Endpoint` – Defines an API operation.

**Request/Response Handling**
- `RequestManager` – Executes HTTP requests.
- `Headers` – Manages request headers.
- `JsonRequest` – Handles JSON request bodies.
- `UrlEncoded` – Handles URL-encoded forms.

**Postman Integration**
- `CollectionFileImporter` – Imports Postman collection files.
- `PostmanCollectionFetcher` – Fetches collections from Postman API.

**Automation & Scripting**
- Request scripts/triggers – Automate request building.  
- `HeadersTrigger` – Automates header handling.  
- Submission scripts – Customize request execution.  
- Response scripts/triggers – Automate response parsing, variable assignments, and assertions.  
- Output configuration – Define console vs. report routing.  
- Report routers – Integrate with TestNG, Cucumber, databases, and more.

---

## 🔧 Installation & Setup

### Prerequisites
- Java 21+
- Maven 3.6+
- JUnit 5

### Maven Dependency

**Main Project**
```xml
<dependency>
  <groupId>com.erbium</groupId>
  <artifactId>erbium-api</artifactId>
  <version>0.2.0-alpha</version>
</dependency>
```

**Demo Client Repository**
```xml
<dependency>
  <groupId>com.erbium</groupId>
  <artifactId>erbium-client</artifactId>
  <version>0.2.0-alpha</version>
</dependency>
```

---

## 📖 Usage Guide

### Basic Example (with Postman import)
```java
@Test
public void test() {
    Workspace workspace = new Workspace();
    JwtTokenGenerator jwtTokenGenerator = new JwtTokenGenerator();

    workspace
        .importPostManCollection(FakeStoreApiCollection.UID, FakeStoreApiCollection.KEY, Duration.ofDays(365))
        .e$(LOGIN).select()
        .e$(GET_PRODUCTS).select()
        .e$(GET_CATEGORIES).select()
        .set("{{access-token}}", jwtTokenGenerator.generateToken())
        .set("host", "https://fakestoreapi.com")
        .set("userName", "mor_2314")
        .set("userPassword", "83r5^_")
        .e$(LOGIN)
            .qrset("token", "$.token").backToCollection()
        .selectedEndpoints(Endpoint::submit);
}
```

---

## 🆚 Comparison: With vs Without Framework

| **With Erbium Framework** | **Without Framework** |
|---------------------------|-----------------------|
| Reusable, modular test code | Duplicated, hard-to-maintain scripts |
| Fluent, readable construction | Imperative, error-prone code |
| Automated variable management | Manual substitutions |
| Postman import/export | Manual recreation |
| Built-in scripting/header automation | Ad-hoc logic |
| Easy onboarding & collaboration | Steep learning curve |

---

## 🎯 Use Cases

**When to Use**
- ✅ Automating RESTful API testing in Java  
- ✅ Leveraging existing Postman collections  
- ✅ Maintaining scalable and readable test code  
- ✅ Supporting multiple environments & dynamic data  
- ✅ Integrating API tests into CI/CD  
- ✅ Collaborative QA & Dev workflows  
- ✅ Data-driven API testing

**When NOT to Use**
- ❌ Simple one-off API calls  
- ❌ Non-Java environments  
- ❌ Non-REST APIs without extensions

---

## 🔒 Security & Best Practices

**Security**
- Store sensitive data externally.  
- Avoid hardcoding credentials.  
- Use proper authentication token handling.

**Best Practices**
- Group related endpoints into collections.  
- Reuse environments and endpoints.  
- Use descriptive names.  
- Separate environment-specific data.  
- Implement robust assertions and error handling.  
- Document custom scripts.

---

## 📝 License
Licensed under the **MIT License**. See the `LICENSE` file.

---

## 🏢 Commercial Support
*"Erbium Testing"* is a registered trademark of **Marcos Ghiraldelli**. The Github project (marcosbelfastdev) and related repositories are proof of authorship. 
Official consulting, training, and support services are provided exclusively by the author.

---

## 🔗 Additional Resources
- **Main Repository:** [GitHub - Erbium API](#)  
- **Demo Client Repository:** [GitHub - Demo Client](#)  
