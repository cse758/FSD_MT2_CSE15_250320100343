E-Commerce Management System (Backend REST API)
A beginner-friendly E-Commerce Management System REST API built with Node.js, Express.js, MongoDB, and Mongoose for MT-2 LABEXAM.

Modules Included
Module 1: Product Management (/api/products) — Create, retrieve, update, and delete products.
Module 2: Shopping Cart Management (/api/cart) — Add products to cart with product existence & stock availability checks, retrieve cart items by user (GET /api/cart/:userName), update item quantities (PUT /api/cart/:id), and remove items (DELETE /api/cart/:id).
Module 3: Order Management (/api/orders) — Place orders with product availability checks, dynamic server-side totalAmount calculation, stock reduction, cart cleanup, default status Placed, and status updates to Shipped or Delivered (PUT /api/orders/:id/status).
API Quality & Error Handling — Proper HTTP status codes (200, 201, 400, 404, 500), MongoDB ObjectId validation, and try-catch error handling.
Project Structure
Ecommerce-Management/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── productController.js
│   ├── cartController.js
│   └── orderController.js
│
├── models/
│   ├── Product.js
│   ├── Cart.js
│   └── Order.js
│
├── routes/
│   ├── productRoutes.js
│   ├── cartRoutes.js
│   └── orderRoutes.js
│
├── .env              # Excluded from Git via .gitignore
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
Prerequisites
Node.js (v18 or higher)
MongoDB (MongoDB Atlas free M0 cluster or local MongoDB Community Server)
Postman (or Thunder Client / curl)
Setup & Installation
1. Install Dependencies
npm install
2. Configure MongoDB & .env
Create a .env file in the project root:

PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@<cluster-url>/ecommerce_management?retryWrites=true&w=majority
Local MongoDB option: MONGO_URI=mongodb://127.0.0.1:27017/ecommerce_management

3. Start the Server
Development mode (auto-restarts on file changes via nodemon):
npm run dev
Production mode:
npm start
Expected console output:

MongoDB Connected: <host>
Server is running on http://localhost:5000
API Endpoints & Postman Testing Guide
Base URL: http://localhost:5000

Root Welcome Route
GET / — Returns a welcome message and available API base paths.
Module 1: Product Management (/api/products)
1. Add a New Product
POST /api/products
Body (JSON):
{
  "productName": "Wireless Mouse",
  "category": "Electronics",
  "price": 25.99,
  "stock": 50,
  "description": "Ergonomic 2.4GHz wireless optical mouse"
}
2. Get All Products
GET /api/products
Optional query filter: /api/products?category=Electronics
3. Get a Product by ID
GET /api/products/<productId>
4. Update an Existing Product
PUT /api/products/<productId>
Body (JSON):
{
  "price": 22.99,
  "stock": 45,
  "description": "Ergonomic 2.4GHz wireless optical mouse (updated)"
}
5. Delete a Product
DELETE /api/products/<productId>
Module 2: Shopping Cart Management (/api/cart)
1. Add a Product to Cart
POST /api/cart
Body (JSON):
{
  "userName": "Rahul",
  "productId": "<productId>",
  "quantity": 2
}
2. Retrieve Cart Items of a User
GET /api/cart/:userName
Example: GET http://localhost:5000/api/cart/Rahul
3. Update Product Quantity in Cart
PUT /api/cart/:id
Body (JSON):
{
  "quantity": 3
}
4. Remove an Item from Cart
DELETE /api/cart/:id
Module 3: Order Management (/api/orders)
1. Place a New Order
POST /api/orders
Checks product availability, calculates totalAmount dynamically from database product prices, sets default orderStatus to Placed, reduces product stock, and cleans up ordered items from the user's cart (uses MongoDB transactions when supported, with sequential rollback fallback).
Body (JSON):
{
  "userName": "Rahul",
  "products": [
    {
      "productId": "<productId>",
      "quantity": 2
    }
  ]
}
Tip: You can also omit "products" ({ "userName": "Rahul" }) to order all items currently in Rahul's cart.
2. Retrieve All Orders
GET /api/orders
Optional query parameters: /api/orders?userName=Rahul or /api/orders?orderStatus=Placed
3. Retrieve Order by ID
GET /api/orders/<orderId>
4. Update Order Status
PUT /api/orders/<orderId>/status
Allowed statuses: Placed, Shipped, Delivered
Body (JSON):
{
  "orderStatus": "Shipped"
}
5. Delete an Order
DELETE /api/orders/<orderId>
Note: Deleting an order does not restore product stock automatically.