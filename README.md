# Classic Models API – Spring Boot Implementation

**A RESTful API for the Classic Models sample database, built with Spring Boot and Spring Data JPA.**

## 📌 Overview

This project is a **Java Spring Boot REST API** based on the **Classic Models** sample database, a popular dataset for learning **SQL** and **relational database design**. It provides CRUD endpoints, relational queries, and filtering capabilities for entities like customers, orders, products, and payments.

The Classic Models dataset simulates a real-world sales environment for a fictional company selling scale models of vehicles and collectibles.

## 🗂 Entities

* **Customers** – Information about clients and their assigned sales reps
* **Employees** – Staff details, including management hierarchy
* **Offices** – Company locations worldwide
* **Orders** – Order details, statuses, and dates
* **Order Details** – Products linked to orders with quantities and prices
* **Products** – Catalog of items sold with stock levels and pricing
* **Product Lines** – Product categories
* **Payments** – Transaction records

## 🚀 Features

* **Java 17** + **Spring Boot** backend
* RESTful architecture with JSON responses
* CRUD operations for all major entities
* Pagination, sorting, and filtering support
* Relational queries using **Spring Data JPA**
* MySQL integration (easily adaptable to other RDBMS)

## 🛠 Technologies

* Java 17
* Spring Boot
* Spring Data JPA
* MySQL (or compatible database)
* Maven

## 📦 Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/classic-models-api.git
   cd classic-models-api
   ```
2. **Configure the database** in `application.properties`

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/classicmodels
   spring.datasource.username=your_user
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=none
   ```
3. **Run the application**

   ```bash
   mvn spring-boot:run
   ```
4. **Access the API**

   ```
   http://localhost:8080/api
   ```

## 📖 Example Endpoints

| Method | Endpoint               | Description                     |
| ------ | ---------------------- | ------------------------------- |
| GET    | `/customers`           | Retrieve all customers          |
| GET    | `/customers/{id}`      | Get a specific customer         |
| POST   | `/customers`           | Create a new customer           |
| PUT    | `/customers/{id}`      | Update customer details         |
| DELETE | `/customers/{id}`      | Remove a customer               |
| GET    | `/orders/{id}/details` | Get order details with products |

## 🎯 Purpose

This API is ideal for:

* Practicing **Spring Boot** API development with relational data
* Learning **SQL** and **JPA** with a realistic dataset
* Serving as a backend for frontend applications
* Demonstrating REST best practices in educational contexts

## 📜 License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

If you want, I can now **also prepare the `LICENSE` file in MIT format** so your repository is fully ready for publishing. Do you want me to do that?
