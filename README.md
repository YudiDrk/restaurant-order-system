# Restaurant Order Management System (Java & MySQL)

A desktop/console order management application built with **Core Java (Java 17) and **MySQL** using **JDBC**. 
This system automates user registration, order tracking, and billing calculations for a restaurant, featuring full relational database persistence.

---

## Key Features

* **User Registration:** Register and mange customer/user profiles within the system.
* **Order Registration:** Create and record restaurant orders with item details.
* **Automated Billing Calculations:** Automatically computes order **subtotals** and **final totals** accurately.
* **Full Database CRUD Operations :** Create, read, update, and delete records directly in a relational **MySQL** database using JDBC ('PreparedStatement').

---

## Tech Stack

* **Language:** Java 17
* **Database:** MySQL (managed via phpMyAdmin)
* **Database Connectivity:** JDBC (MySQL Connector/J)
* **IDE:** Intellij IDEA

---

## Database Schema

The application connects to MySQL relational database named 'restaurante_db', wich contains the **'datos'** table whith the following structure:
* **'id'** ('INT', Primary kay, Auto-increment): Unique identifier for each order record.
* **'documento'** ('VARCHAR(20)'): Customer identification document number.
* **'nombre'** ('VARCHAR(100)'): Customer full name.
* **'combo1'** ('INT'): Quantity ordered for combo1.
*  **'combo2'** ('INT'):Quantity ordered for combo2.
* **'totalapagar'** ('DOUBLE'): Calculate total amount to pay.
* **'fecha_registro'** ('TIMESTAMP'): Automatic date and time when the order was recorded .

*(The SQL script to recreate this database is included in the 'database/restaurante_db.sql' file).*


## How to Run Locally

1. **Clone the repository:**
´´´bash
git clone https://github.com
cd restaurant-order-System´´´

2. **Set up the MySQL Database:**
   * Open **phpMyAdmin** (or your preferred MySql client) and create a new database named 'restaurante_db'.
   * Import and run the 'database/restaurante_db.sql' file included in this repository.
3. **Configure Database Credentials:**
   * Open the database connection class in **Intellij IDEA** and verify that the connection URL ('jdbc:mysql://localhost:3306/restaurante_db'), 
   'USER', and 'PASSWORD' match your local mysql setup.
4. **Run the Application:**
   * Make sure the MySQL ConnectorJAR/dependency is loaded in Intellij IDEA and run the 'Main' class.

---

## Screenshots

## Application Running
![Application Running](images/captura1.png)

## Database View
![Database View](images/captura2.png)

## Future Improvements

* Refactor and expand the database schema into normalized tables ('users', 'orders', 'products').
* Migrate the backend to **Spring Boot** and **Spring Data JPA** to build a REST API.

---

## Author

**Yudi Emilia Suspe Vargas**

