🌍 EcoBazaar – Carbon Smart Shopping Platform
EcoBazar is a carbon footprint–aware shopping assistant that helps users make eco-friendly purchasing decisions by comparing products based on their environmental impact.
EcoBazaar is a full-stack, sustainability-focused shopping platform designed to help users understand the environmental impact of their purchases. The system calculates and displays the carbon footprint of products, recommends greener alternatives, and tracks total CO₂ emissions during the shopping process.

This project showcases how modern web technologies can be used to build real-world, eco-conscious software solutions.

✨ Key Features
🛒 Smart Product System

Browse products with price and CO₂ emissions

Add new eco-products via user interface

Data stored and managed using MySQL

🌱 Carbon Impact Analysis

Shows carbon footprint for each product

Calculates total CO₂ for the shopping cart

Recommends low-emission alternatives

📦 Cart & Orders

Add or remove items from cart

Live update of total cost and carbon impact

Checkout and save order history

🔐 Role-Based Access (Extendable)

Supports User / Seller / Admin roles

JWT-based authentication architecture

🎨 Frontend UI

Responsive React interface

Clean component-based design

Easily extendable with Material UI

🛠️ Technology Stack
Frontend

React (Create React App)

Axios for API calls

Context API for state management

Backend

Java Spring Boot

Spring Web & Spring Data JPA

RESTful APIs

Database

MySQL

Hibernate / JPA ORM

📂 Project Layout
EcoBazaar/
│
├── backend/
│   ├── controller/
│   ├── entity/
│   ├── repository/
│   └── application.properties
│
├── frontend/
│   └── ecobazaar-react/
│       ├── src/
│       │   ├── components/
│       │   ├── context/
│       │   ├── services/
│       │   └── App.js
│
└── database/
    └── ecobazaar.sql

⚙️ How to Run the Project
1️⃣ Backend (Spring Boot)
cd backend
./mvnw spring-boot:run


Runs on: http://localhost:8080

2️⃣ Database (MySQL)
CREATE DATABASE ecobazaar;


Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/ecobazaar
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update

3️⃣ Frontend (React)
cd frontend/ecobazaar-react
npm install
npm start


Runs on: http://localhost:3000

🔗 Sample API Routes
Products

GET /api/products → Fetch all products

POST /api/products → Add new product

GET /api/products/eco/{carbon} → Get low-carbon suggestions

Orders

POST /api/orders → Place order

📈 Example Workflow

User browses products with carbon data

Adds items to cart

System calculates total CO₂ impact

Platform suggests greener alternatives

User checks out and order is saved
