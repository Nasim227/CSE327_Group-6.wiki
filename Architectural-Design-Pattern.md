---

## **Architecture Pattern Selection**

To complete our project, we studied four common software architecture patterns before deciding which one best fits our website. The four patterns are **MVC**, **ECB**, **CQRS**, and **Layered Hybrid**.

---

### **1. MVC (Model–View–Controller)**

**Idea:**
MVC divides an application into three main parts:

* **Model:** Handles the data and database logic.
* **View:** Manages the user interface and displays data to users.
* **Controller:** Connects the Model and View, processes user inputs, and returns responses.

This structure makes the code cleaner, easier to manage, and more organized. Laravel — the framework we are using — is built around the MVC pattern, so it naturally supports this structure.

---

### **2. ECB (Entity–Control–Boundary)**

**Idea:**
The ECB pattern divides the system into three parts:

* Mainly used for **system modeling** or desktop applications, not web apps.
* Doesn’t fit Laravel’s structure; requires manual setup.
* Adds unnecessary complexity for small projects..
* This pattern is common in **object-oriented system design** and focuses more on system interactions than web presentation.

---

### **3. CQRS (Command Query Responsibility Segregation)**

**Idea:**
CQRS separates how data is **read** and how it is **written**.

* **Command:** Handles operations that modify data (like add, update, delete).
* **Query:** Handles operations that read or retrieve data.
**Why Not Use:**
* Designed for **large-scale, high-traffic systems**.
* Adds complexity with separate models/databases for read and write.
* Overkill for a small-to-medium e-commerce website.

---

### **4. Layered Hybrid Architecture**

**Idea:**
This pattern combines **Layered Architecture** with **MVC**. It separates the system into multiple layers such as presentation, business logic, and data access.
It’s often used in **large-scale enterprise systems** 
**Why Not Use:**
* Suitable for **large enterprise systems** with multiple teams.
* Adds extra layers and complexity for a small project.
* Slows down development without providing significant benefits for our scale.
---

## **Why We Chose MVC**
* Laravel is **natively built** on the MVC pattern.
* It provides a **clean separation** between data, business logic, and presentation.
* It’s **simple**, **easy to understand**, and **ideal for small to medium projects** like our e-commerce website.
* It ensures the code is **organized, maintainable, and scalable** if we expand later.

---


### **Final Decision**

> After analyzing ECB, CQRS, and Layered Hybrid, we decided to use **MVC**.
> Since our e-commerce website is small-to-medium scale, MVC provides **simplicity, maintainability, and full Laravel compatibility**, while the other patterns would add unnecessary complexity.

---
