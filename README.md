

````markdown
# E-commerce Store Database Schema

##  Project Overview
This project is the **Final Assignment (Week 8)** for the Database Management System module.  
It implements a complete relational database schema for an **E-commerce Store** using **MySQL**.

The schema supports customers, products, suppliers, categories, inventory management, and orders.

---

##  Database Details
**Database Name:** `ecommerce_store`

### 1. Customers
Stores customer information.
```sql
customer_id INT AUTO_INCREMENT PRIMARY KEY
first_name VARCHAR(100) NOT NULL
last_name VARCHAR(100) NOT NULL
email VARCHAR(255) UNIQUE NOT NULL
phone VARCHAR(30)
address TEXT
created_at DATETIME DEFAULT CURRENT_TIMESTAMP
````

### 2. Suppliers

Stores suppliers who provide products.

```sql
supplier_id INT AUTO_INCREMENT PRIMARY KEY
name VARCHAR(200) NOT NULL
contact_email VARCHAR(255)
contact_phone VARCHAR(30)
address TEXT
created_at DATETIME DEFAULT CURRENT_TIMESTAMP
```

### 3. Categories

Stores product categories.

```sql
category_id INT AUTO_INCREMENT PRIMARY KEY
name VARCHAR(100) UNIQUE NOT NULL
description TEXT
created_at DATETIME DEFAULT CURRENT_TIMESTAMP
```

### 4. Products

Stores product details.

```sql
product_id INT AUTO_INCREMENT PRIMARY KEY
sku VARCHAR(50) UNIQUE NOT NULL
name VARCHAR(255) NOT NULL
description TEXT
price DECIMAL(10,2) CHECK (price >= 0)
created_at DATETIME DEFAULT CURRENT_TIMESTAMP
active TINYINT(1) DEFAULT 1
```

### 5. Product Categories (Many-to-Many)

Links products and categories.

```sql
PRIMARY KEY (product_id, category_id)
FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE
FOREIGN KEY (category_id) REFERENCES categories(category_id) ON DELETE CASCADE
```

### 6. Inventory

Tracks stock levels for each product from suppliers.

```sql
inventory_id INT AUTO_INCREMENT PRIMARY KEY
product_id INT NOT NULL
supplier_id INT
quantity INT DEFAULT 0 CHECK (quantity >= 0)
last_restocked DATETIME
```

### 7. Orders

Stores customer orders.

```sql
order_id INT AUTO_INCREMENT PRIMARY KEY
customer_id INT NOT NULL
order_date DATETIME DEFAULT CURRENT_TIMESTAMP
status VARCHAR(50) DEFAULT 'pending'
total DECIMAL(10,2) DEFAULT 0 CHECK (total >= 0)
```

### 8. Order Items

Stores products within each order.

```sql
order_item_id INT AUTO_INCREMENT PRIMARY KEY
order_id INT NOT NULL
product_id INT NOT NULL
quantity INT CHECK (quantity > 0)
price DECIMAL(10,2) CHECK (price >= 0)
```

---

## Relationships

* **One-to-Many**

  * Customer → Orders
  * Supplier → Inventory
  * Product → Order Items

* **Many-to-Many**

  * Products ↔ Categories (via `product_categories`)

* **Cascade Rules**

  * Deleting a product deletes its category links, inventory, and order items.
  * Deleting a customer deletes their orders.
  * Supplier set to `NULL` if deleted from inventory.

---

## ▶️ How to Run

1. Open **MySQL Workbench**.
2. Load the `ecommerce_schema.sql` script.
3. Execute the script (⚡ lightning bolt).
4. Verify schema with:

   ```sql
   SHOW TABLES;
   ```

---

## Repository Contents

* `ecommerce_schema.sql` → SQL script to create database and tables.
* `README.md` → Documentation for schema design and usage.

---

## Author

* **Name:** Peter Chan
* **Course:** Database Management Systems (Final Project - Week 8)

```


