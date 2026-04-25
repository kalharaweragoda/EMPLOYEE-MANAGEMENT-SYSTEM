# 🚀 Employee Management System

![Spring Boot](https://img.shields.io/badge/Spring_Boot-F27309?style=for-the-badge&logo=spring-boot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

A robust and modern web application designed to streamline employee record management. This system provides a seamless interface for HR and administrators to handle organizational data efficiently and securely.

---

## 📌 Overview

The **Employee Management System** simplifies the complexities of maintaining employee data. Built with a high-performance **Spring Boot** backend and a reliable **MySQL** database, it ensures data integrity while providing an intuitive user experience.

---

## ✨ Features

### 👤 Employee Administration
* **Full CRUD Support:** Add, update, delete, and view comprehensive employee records.
* **Organizational Hierarchy:** Assign and manage positions and departments effectively.

### 🔍 Search & Optimization
* **Live Filtering:** Instantly find employees by name, position, or department using real-time search.
* **Dynamic UI:** Fast and responsive user interface powered by JavaScript Fetch API.

### 🛡️ Data & Security
* **Hibernate Integration:** Ensures ACID properties and consistent database transactions.
* **Efficient Mapping:** Uses **ModelMapper** for clean and automated data transfer between layers.
* **Data Integrity:** Robust constraints to prevent data corruption and ensure reliability.

---

## 🛠️ Technologies Used

| Layer | Technology |
| :--- | :--- |
| **Backend** | Spring Boot |
| **Database** | MySQL |
| **ORM** | Hibernate (JPA) |
| **Mapping** | ModelMapper |
| **Frontend** | Vanilla JavaScript (Fetch API) |
| **Styling** | Bootstrap 5 |
| **Alerts** | SweetAlert2 |
| **Utilities** | Lombok, MySQL Connector/J |

---

## 🏗️ Project Architecture

The project follows a standard **N-Tier Architecture**:
1.  **Controller Layer:** Handles HTTP requests and API endpoints.
2.  **Service Layer:** Contains business logic and validation.
3.  **Repository Layer:** Interacts with the MySQL database using JPA.
4.  **Frontend Layer:** Responsive UI communicating via RESTful APIs.

---

## 🚀 Getting Started

### Prerequisites
* JDK 17 or higher
* MySQL Server
* Maven

