# 🛍️ Node.js Shop Application

This project is a simple **Node.js + Express + MongoDB** application that demonstrates how to build a dynamic e-commerce platform with a shopping cart, product listings, and order management.

It uses **Mongoose** to interact with a MongoDB database and **EJS** as the templating engine to render dynamic web pages.

---

## 🚀 Features

- Display a list of products from MongoDB
- View detailed information about each product
- Add or remove products from a shopping cart
- Create and view customer orders
- Follows MVC architecture (Model–View–Controller)
- Uses Mongoose for database interaction

---

## 🧠 Project Structure

project/
│
├── models/
│ └── product.js # Defines the Product schema and model
│
├── controllers/
│ └── shop.js # Contains all shop-related controller logic
│
├── routes/
│ └── shop.js # Defines all routes for the shop section
│
├── views/
│ ├── shop/
│ │ ├── index.ejs # Home page (all products)
│ │ ├── product-list.ejs# Displays list of products
│ │ ├── product-detail.ejs # Shows a single product
│ │ ├── cart.ejs # Displays items in the cart
│ │ └── orders.ejs # Displays user orders
│ └── layouts/
│ └── main-layout.ejs # Base layout for all pages
│
├── public/ # Static files (CSS, images, etc.)
│
├── app.js # Entry point that sets up Express and Mongoose
└── package.json

---

## ⚙️ How It Works

### 1. **Models**

The `Product` model defines how product data is structured and stored in MongoDB.

### 2. **Controllers**

Controller functions in `controllers/shop.js` handle:

- Fetching products (`getProducts`, `getIndex`)
- Displaying individual products (`getProduct`)
- Managing the shopping cart (`getCart`, `postCart`, `postCartDeleteProduct`)
- Handling orders (`postOrder`, `getOrders`)

Each controller communicates with the model to retrieve or modify data, then uses `res.render()` to display a view.

### 3. **Routes**

Routes in `routes/shop.js` map URLs (like `/products`, `/cart`, `/orders`) to their corresponding controller functions.

### 4. **Views**

Views (EJS templates) render dynamic HTML using data passed from controllers.

---

## 🧩 Example Flow

1. A user visits `/products`  
   → The `getProducts` controller fetches all products from MongoDB  
   → Renders `product-list.ejs` with product data.

2. A user adds a product to the cart  
   → The `postCart` controller retrieves the product and stores it in the user’s cart.

3. A user checks out  
   → The `postOrder` controller creates a new order and clears the cart.

---

## 🛠️ Technologies Used

- **Node.js** – Backend runtime
- **Express.js** – Web framework
- **MongoDB + Mongoose** – Database and ODM
- **EJS** – Template engine for dynamic HTML
- **Body-parser** – To parse incoming form data
- **Nodemon** – For automatic server restarts during development

---

## ⚡ Installation and Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/shop-app.git
   cd shop-app
   ```


Sessions, Cookies, Authentication, and CSRF Protection
Sessions

Sessions allow servers to maintain user-specific state across multiple requests.

A unique session ID is generated for each user and stored in a cookie in the client’s browser.

Session data is stored on the server (or in a database like MongoDB or Redis) to ensure persistence and security.

Cookies

Cookies are small pieces of data stored on the client’s browser and sent with every request.

They typically store the session ID or other user-related information.

Important security considerations:

httpOnly: prevents client-side JavaScript access.

secure: ensures cookies are sent only over HTTPS.

maxAge: sets an expiration time for cookies.

Authentication

Login: User credentials are verified, and a session is created to track authentication status.

Logout: The session is destroyed to end the user’s authenticated state.

Authenticated routes check the session to grant or restrict access accordingly.

CSRF (Cross-Site Request Forgery) Protection

CSRF protects applications from unauthorized actions triggered by third-party sites.

Each form includes a unique CSRF token tied to the user session.

The server validates the token upon form submission to ensure the request is legitimate.

Tokens must be generated dynamically and included in all state-changing requests.

Best Practices

Store sessions in a persistent store (e.g., MongoDB, Redis).

Use secure cookie flags (httpOnly, secure).

Include and validate CSRF tokens in all forms that modify server data.

Set session expiration to limit security risks.

Summary

Sessions and cookies work together to manage user state securely.

Authentication ensures proper access control for users.

CSRF protection safeguards forms from malicious requests.

Implementing these mechanisms collectively ensures a robust and secure web application.





Input validation

Input validation in Express.js refers to the process of checking and verifying the data that a client sends to your server before using it in your application. The goal is to ensure that the data is correct, safe, and in the expected format, which helps prevent bugs, errors, and security vulnerabilities like SQL injection, XSS, or invalid data processing.

Here’s a detailed breakdown:

Why Input Validation Matters

Security – Prevent malicious input that could lead to attacks (e.g., SQL Injection, XSS).

Data Integrity – Ensure only valid and expected data is stored in your database.

Error Prevention – Avoid runtime errors caused by unexpected data types or missing fields.

User Feedback – Helps provide meaningful error messages to users when their input is incorrect.

Types of Validation

Required Fields – Ensure certain fields are not empty.

Data Type Checks – Verify that input is of the correct type (string, number, boolean, etc.).

Format Validation – Check if input matches expected patterns (email, phone number, URL).

Length & Range Checks – Ensure strings, arrays, or numbers fall within a valid range.

Custom Rules – Any application-specific logic.