# Ecommers Full Stack Project Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Backend (Spring Boot)](#backend-spring-boot)
3. [Database (MySQL)](#database-mysql)
4. [Frontend (React + Vite)](#frontend-react--vite)
5. [How to Run the Project](#how-to-run-the-project)
6. [API Endpoints](#api-endpoints)
7. [Project Structure](#project-structure)
8. [Screenshots](#screenshots)

---

## Project Overview
This is a full-stack e-commerce application built with **Spring Boot** (backend), **MySQL** (database), and **React** (frontend). The application allows users to view products, add them to a cart, and checkout. Admins can add, update, and delete products, including uploading product images.

---

## Backend (Spring Boot)
- **Framework:** Spring Boot 3.4.10
- **Language:** Java 21
- **Build Tool:** Maven
- **Main Features:**
  - RESTful API for product management
  - Image upload and storage (as BLOB in DB)
  - CORS configuration for frontend integration
  - JPA/Hibernate for ORM

### Key Files
- `EcommersApplication.java`: Main entry point
- `controller/ProductController.java`: Handles all product-related API endpoints
- `model/Product.java`: Entity representing a product (id, name, price, image)
- `repository/ProductRepository.java`: JPA repository for Product
- `config/CorsConfig.java`: CORS settings for cross-origin requests
- `application.properties`: DB and server configuration

---

## Database (MySQL)
- **DB Name:** `ecommers_db`
- **User:** `root`
- **Password:** `pavan`
- **Connection URL:** `jdbc:mysql://localhost:3306/ecommers_db`
- **Dialect:** MySQL8Dialect
- **Schema Management:** `spring.jpa.hibernate.ddl-auto=update` (auto-creates/updates tables)

### Product Table Structure
| Field  | Type         | Description         |
|--------|--------------|--------------------|
| id     | BIGINT (PK)  | Product ID         |
| name   | VARCHAR      | Product name       |
| price  | DOUBLE       | Product price      |
| image  | BLOB         | Product image data |

---

## Frontend (React + Vite)
- **Framework:** React 19 + Vite
- **Main Features:**
  - Product listing and details
  - Add to cart, cart management, and checkout
  - Admin panel for product CRUD and image upload
  - Uses Fetch API to communicate with backend
- **Key Files:**
  - `src/App.jsx`: Main shop and cart logic
  - `src/Admin.jsx`: Admin dashboard for product management
  - `public/`, `assets/`: Static files and images

---

## How to Run the Project

### 1. Database Setup
- Install MySQL and create the database:
  ```sql
  CREATE DATABASE ecommers_db;
  ```
- Update username/password in `src/main/resources/application.properties` if needed.

### 2. Backend (Spring Boot)
- Open a terminal in the project root.
- Build and run the backend:
  ```sh
  ./mvnw spring-boot:run
  ```
  or on Windows:
  ```sh
  mvnw.cmd spring-boot:run
  ```
- The backend will start on [http://localhost:8080](http://localhost:8080)

### 3. Frontend (React)
- Open a terminal in the `Frontend` folder.
- Install dependencies:
  ```sh
  npm install
  ```
- Start the frontend:
  ```sh
  npm run dev
  ```
- The frontend will start on [http://localhost:5173](http://localhost:5173)

---

## API Endpoints

### Product APIs
- `GET    /api/products` — List all products
- `GET    /api/products/{id}` — Get product by ID
- `POST   /api/products` — Create product (multipart/form-data: name, price, image)
- `PUT    /api/products/{id}` — Update product (multipart/form-data: name, price, image)
- `DELETE /api/products/{id}` — Delete product

### Checkout API
- `POST /api/checkout` — Place an order (cart items as JSON)

---

## Project Structure

```
Ecommers/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/com/ecommersbypavan/ecommers/
│   │   │   ├── EcommersApplication.java
│   │   │   ├── controller/ProductController.java
│   │   │   ├── model/Product.java
│   │   │   ├── repository/ProductRepository.java
│   │   │   └── config/
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── Frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── Admin.jsx
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── ...
└── ...
```

---

## Screenshots
> _Add screenshots of the UI and API responses here for better clarity._

---

## Notes
- Make sure MySQL is running before starting the backend.
- CORS is enabled for frontend-backend communication.
- Images are stored as BLOBs in the database and sent as Base64 strings to the frontend.
- For production, update DB credentials and security settings.

---



# Some feactures created by Ai