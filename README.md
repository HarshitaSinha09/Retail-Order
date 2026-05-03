# 🛒 Retail Order Management System

A full-stack web application that enables customers to browse products, place orders, and track them efficiently.
Built using **Spring Boot + React + REST APIs + MySQL**.

---

## ✨ Features

### 🧾 Customer Order Management

* Browse products and view details
* Add items to cart
* Place orders easily
* Receive order confirmation

---

### 📦 Order Processing & Tracking

* Automated inventory updates on order placement
* Track order status
* Status flow: **PLACED → SHIPPED → DELIVERED**

---

### 🔐 Secure API System

* REST APIs for backend communication
* Supports authentication and authorization
* Rate limiting for better performance

---

### 🛍️ Product & Cart System

* Centralized product management (brands, categories)
* Cart functionality for adding/removing items
* Efficient order handling

---

### 🔗 External API Integration

* REST endpoints tested via Postman / Swagger

---

### 💻 Version Control & Deployment

* Code maintained using GitHub
* Organized project structure

---

## 🛠️ Tech Stack

### Frontend

* React.js
* HTML, CSS, JavaScript
* Axios

### Backend

* Spring Boot
* Spring Data JPA
* REST APIs

### Database

* MySQL

---

## 📂 Project Structure

```id="proj1"
Retail-Order/
│
├── Retail-backend/
│   ├── controller/
│   ├── service/
│   ├── model/
│   ├── repository/
│   └── config/
│
├── Retail-frontend/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── api/
```

---

## 🔑 API Endpoints

### Orders

GET /api/orders
POST /api/orders
PUT /api/orders/{id}
DELETE /api/orders/{id}

### Products

GET /api/products

### Order Status

PUT /api/orders/{id}/status

---

## 🎯 Key Highlights

* Full-stack project (Frontend + Backend)
* REST API-based architecture
* Real-world retail workflow implementation
* Clean and modular code structure

---

## 🚀 Future Improvements

* JWT Authentication (Login/Signup)
* Payment Gateway Integration
* Order history dashboard
* Deployment (Vercel + Railway)
* UI enhancements

