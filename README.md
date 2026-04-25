# 🚀 Employee Management System

![Spring Boot](https://img.shields.io/badge/Spring_Boot-F27309?style=for-the-badge&logo=spring-boot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

A robust and modern full-stack web application designed to streamline employee record management. This system features a powerful **Angular** frontend and a scalable **Spring Boot** backend to handle organizational data efficiently and securely.

---

## 📌 Overview

The **Employee Management System** simplifies the complexities of maintaining employee records. By leveraging **Angular's** component-based architecture and **Spring Boot's** RESTful capabilities, it ensures a fast, responsive, and reliable user experience.

---

## ✨ Features

### 👤 Employee Administration
* **Full CRUD Support:** Add, update, delete, and view comprehensive employee records.
* **Organizational Hierarchy:** Seamlessly assign and manage positions and departments.

### 🔍 Search & Optimization
* **Live Filtering:** Instant search functionality by name, position, or department powered by Angular pipes/services.
* **Reactive UI:** Real-time data updates and dynamic validation for a smooth workflow.

### 🛡️ Data & Security
* **Hibernate Integration:** Ensures ACID properties and consistent database transactions.
* **Efficient Mapping:** Uses **ModelMapper** for clean and automated data transfer (DTOs) between layers.
* **RESTful Communication:** Secure data exchange using JSON via Angular's HttpClient.

---

## 🛠️ Technologies Used

| Layer | Technology |
| :--- | :--- |
| **Backend** | Spring Boot (Java 17+) |
| **Frontend** | Angular (TypeScript) |
| **Database** | MySQL |
| **ORM** | Hibernate (JPA) |
| **Mapping** | ModelMapper |
| **Styling** | Bootstrap 5 |
| **Alerts** | SweetAlert2 |
| **Utilities** | Lombok, MySQL Connector/J |

---

## 🏗️ Project Architecture

The project follows a modern **Full-Stack Architecture**:
1.  **Frontend (Angular):** Component-based UI that consumes REST APIs.
2.  **Controller Layer (Spring Boot):** Exposes REST endpoints for the frontend.
3.  **Service Layer:** Contains business logic and transactional boundaries.
4.  **Repository Layer:** Handles database persistence via Spring Data JPA.

---

## 🚀 Getting Started

### Prerequisites
* JDK 17 or higher
* Node.js & Angular CLI
* MySQL Server
* Maven

