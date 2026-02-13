# Product Service – Spring Boot Microservice

## Module

**Current Trends in Software Engineering (SE4010) – DevOps Lab 03**
Faculty of Computing, SLIIT

---

## 📌 Project Overview

This project demonstrates the development of a **Spring Boot RESTful microservice** with:

* CRUD REST APIs
* **Spring Data JPA** for persistence
* **H2 in-memory database** for runtime storage
* **Swagger (OpenAPI)** for interactive API documentation

The microservice manages **Product** data including **ID, name, and price**.

---

## 🛠️ Technologies Used

* Java
* Spring Boot
* Spring Web
* Spring Data JPA
* H2 Database
* Springdoc OpenAPI (Swagger UI)
* Maven

---

## 📂 Project Structure

```
src
 └─ main
     ├─ java/com/sliit/productservice
     │   ├─ controller
     │   ├─ model
     │   └─ repository
     └─ resources
         └─ application.properties
```

---

## 🚀 How to Run the Application

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/product-service.git
cd product-service
```

### 2. Run the Spring Boot application

```bash
mvn spring-boot:run
```

**OR** run `ProductServiceApplication.java` from your IDE.

The application will start on:

```
http://localhost:8080
```

---

## 🗄️ H2 Database Console

Access the H2 console:

```
http://localhost:8080/h2-console
```

Use the following configuration:

* **JDBC URL:** `jdbc:h2:mem:testdb`
* **Username:** `sa`
* **Password:** *(leave empty)*

---

## 📖 Swagger API Documentation

Open Swagger UI:

```
http://localhost:8080/swagger-ui/index.html
```

You can test:

* **POST** `/products` – Create product
* **GET** `/products` – Get all products
* **GET** `/products/{id}` – Get product by ID
* **DELETE** `/products/{id}` – Delete product

---

## ✅ Expected Learning Outcome

* Build a **Spring Boot microservice**
* Implement **RESTful CRUD APIs**
* Configure **H2 in-memory database**
* Document and test APIs using **Swagger UI**

---

## 👤 Author

**Name:** Kavindu Gayashan
**Module:** SE4010 – DevOps Lab 03
**Institution:** Sri Lanka Institute of Information Technology (SLIIT)

---
