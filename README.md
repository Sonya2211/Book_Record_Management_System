
# 📚 Book Record Management System

A backend-driven system to manage users, books, and subscriptions. Includes issuing books, calculating fines, validating subscription status, and ensuring smooth library operations.

---

## 🚀 Features

### **User Management**

* User registration
* View all users
* Update/delete users
* Subscription tracking
* Subscription validation
* Fine calculation for overdue books

### **Book Management**

* Add new books
* View all books
* Track issued books
* Check books with fines

### **Subscription Plans**

* **3 Months**
* **6 Months**
* **12 Months**

---

# 🔗 Routes & Endpoints

---

## 👤 **Users**

### `GET /users`

Fetch all registered users.

### `POST /users`

Create a new user.

---

## 👤 **Users by ID**

### `GET /users/{id}`

Fetch user details by ID.

### `PUT /users/{id}`

Update user details.

### `DELETE /users/{id}`

Delete a user.
⚠️ User can only be deleted if:

* They have **no issued books**, and
* **No pending fines**

---

## 🪪 **Subscription Details**

### `GET /users/subscription-details/{id}`

Returns:

* Subscription type
* Expiry date
* Validity status
* Any applicable fines

---

# 📘 **Books**

### `GET /books`

Get all books.

### `POST /books`

Add a new book.

---

# 📕 **Issued Books**

### `GET /books/issued`

Get all issued books.

### `GET /books/issued/withfine`

Get all issued books with pending fines.

---

# 💰 Fine Rules

### 1️⃣ **Overdue Fine**

* If a user misses the return date:
  **Fine = ₹100**

### 2️⃣ **Overdue + Subscription Expired**

* If the user misses the return date **and** their subscription has expired:
  **Fine = ₹200**

**Example:**

* Return date: **10 October 2024**
* Returned late → **Fine: ₹100**
* Returned late + subscription expired → **Fine: ₹200**



