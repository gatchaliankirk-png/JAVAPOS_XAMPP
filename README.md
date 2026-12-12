Complete Step-by-Step Tutorial: Java POS System Using XAMPP, NetBeans, and MySQL

This tutorial will guide you through installing, configuring, creating, and operating a Java Point of Sale (POS) System using:

- XAMPP – runs your local database server and provides phpMyAdmin.
- NetBeans IDE – where you write and run your Java POS program.
- MySQL/MariaDB – stores your products, sales, inventory, users, and transactions.
- Java Swing – creates the POS screens, buttons, forms, and cashier interface.
- JDBC Connector – connects Java to your database.

We will create a simple retail POS system suitable for a grocery store, mini-mart, or small business.

Cara Membuat Form Transaksi dengan Java | Download Source Code PHP dan Java - Denny id

Step-by-step tutorial on how-to develop the Java Desktop Graphical User Interface (GUI) applications using NetBeans IDE with database

Set up and work with MySQL on Windows with XAMPP

Part 1: Understand how the three programs work together

Before installation, understand their responsibilities.

NETBEANS + JAVA SWING

POS screens, cashier, products, buttons and reports

JDBC CONNECTOR

Java communicates with the database

MYSQL / MARIADB DATABASE

Stores products, users, sales and inventory

XAMPP CONTROL PANEL

Starts and manages the local database server and Apache/phpMyAdmin

Important: XAMPP's Apache server is not required to run a Java Swing desktop POS. You mainly need its database service. Also, current XAMPP packages commonly include MariaDB rather than Oracle MySQL. MariaDB works with MySQL-compatible JDBC connections for this tutorial.

apachefriends.org

+1

Part 2: Download and install the required software

Step 1: Install Java JDK

How to Install JDK in 2026 (Windows, macOS, Linux) | ExamClouds

examclouds.com (https://www.examclouds.com/java/ocpjp8/install-jdk-guide?utm_source=chatgpt.com)

1. Open Oracle Java Downloads (https://www.oracle.com/java/technologies/downloads/?utm_source=chatgpt.com).
2. Download a JDK version supported by your NetBeans version.
3. Select Windows x64 installer.
4. Run the downloaded installer.
5. Click Next until installation finishes.

Check installation:

1. Open Command Prompt.
2. Type:

bash

java -version

3. Press Enter.

You should see your installed Java version.

Step 2: Install NetBeans IDE

Apache NetBeans 26 IDE Released | Altus Intel

altusintel.com (https://www.altusintel.com/public-yycm7w/?utm_source=chatgpt.com)

1. Visit Apache NetBeans Downloads (https://netbeans.apache.org/front/main/download/?utm_source=chatgpt.com).
2. Download NetBeans.
3. Install and open the program.
4. Confirm that NetBeans recognizes your JDK.

If it does not recognize Java, configure the JDK installation path in the NetBeans settings.

Step 3: Install XAMPP

Tutorial install XAMPP, Paket Lengkap SQL dan MySQL pada Win...

dqlab.id (https://dqlab.id/tutorial-install-xampp-paket-lengkap-sql-dan-mysql-pada-windows?utm_source=chatgpt.com)

1. Visit Official XAMPP website (https://www.apachefriends.org/?utm_source=chatgpt.com).
2. Download XAMPP for Windows.
3. Run the installer.
4. Select Apache, MySQL, PHP, and phpMyAdmin components.
5. Choose the installation folder, preferably:

text

C:\xampp

6. Finish installation.
7. Open XAMPP Control Panel.

Start the database

- Click Start beside MySQL.
- Click Start beside Apache if you want to use phpMyAdmin.

Expected resultBoth services should show as running.

Note: If the database service is named MySQL in XAMPP, it may actually be MariaDB.

Step 4: Open phpMyAdmin

Open your browser and enter:

Open phpMyAdmin (http://localhost/phpmyadmin/?utm_source=chatgpt.com)

You should see the database management interface.

This is where you will create and manage your POS database.

Part 3: Create the Java POS Database in phpMyAdmin

Now we will create the database that stores all POS information.

Step 5: Create a database

1. Open phpMyAdmin.
2. Click New on the left side.
3. Enter the database name:

text

java_pos

4. Select utf8mb4_general_ci if a collation option appears.
5. Click Create.

Your database should now appear on the left side.

Step 6: Create the database tables

Click the java_pos database.

Select the SQL tab.

Copy and paste this SQL code:

sql

CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL,
    status VARCHAR(20) DEFAULT 'ACTIVE'
);

CREATE TABLE categories (
    category_id INT AUTO_INCREMENT PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL
);

CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    barcode VARCHAR(50) UNIQUE,
    product_name VARCHAR(150) NOT NULL,
    category_id INT,
    cost_price DECIMAL(12,2) DEFAULT 0,
    selling_price DECIMAL(12,2) NOT NULL,
    stock INT DEFAULT 0,
    reorder_level INT DEFAULT 5,
    FOREIGN KEY (category_id)
        REFERENCES categories(category_id)
);

CREATE TABLE sales (
    sale_id INT AUTO_INCREMENT PRIMARY KEY,
    receipt_number VARCHAR(50) UNIQUE,
    user_id INT,
    sale_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    subtotal DECIMAL(12,2) NOT NULL,
    discount DECIMAL(12,2) DEFAULT 0,
    total DECIMAL(12,2) NOT NULL,
    cash_received DECIMAL(12,2) NOT NULL,
    change_amount DECIMAL(12,2) NOT NULL,
    FOREIGN KEY (user_id)
        REFERENCES users(user_id)
);

CREATE TABLE sale_items (
    item_id INT AUTO_INCREMENT PRIMARY KEY,
    sale_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(12,2) NOT NULL,
    line_total DECIMAL(12,2) NOT NULL,
    FOREIGN KEY (sale_id)
        REFERENCES sales(sale_id),
    FOREIGN KEY (product_id)
        REFERENCES products(product_id)
);

CREATE TABLE stock_movements (
    movement_id INT AUTO_INCREMENT PRIMARY KEY,
    product_id INT NOT NULL,
    movement_type VARCHAR(20) NOT NULL,
    quantity INT NOT NULL,
    movement_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    remarks VARCHAR(255),
    FOREIGN KEY (product_id)
        REFERENCES products(product_id)
);

Click Go.

Simple PHP MySQL CRUD Application | BH

bishrulhaq.com (https://bishrulhaq.com/posts/simple-php-crud-application?utm_source=chatgpt.com)

You should now have six tables:

Table | Purpose
users | Stores cashier and administrator accounts
categories | Stores product categories
products | Stores product information and stock
sales | Stores completed transactions
sale_items | Stores products included in each sale
stock_movements | Records stock changes

Step 7: Insert sample data

Still inside the SQL tab, execute:

sql

INSERT INTO users
(username, password, role)
VALUES
('admin', 'CHANGE_THIS_PASSWORD', 'ADMIN'),
('cashier1', 'CHANGE_THIS_PASSWORD', 'CASHIER');

INSERT INTO categories (category_name)
VALUES
('Food'),
('Drinks'),
('Household');

INSERT INTO products
(barcode, product_name, category_id,
 cost_price, selling_price, stock, reorder_level)
VALUES
('10001', 'Rice 1kg', 1, 50, 65, 100, 10),
('10002', 'Milk', 2, 25, 35, 50, 10),
('10003', 'Bread', 1, 10, 15, 80, 10),
('10004', 'Coffee', 2, 8, 12, 200, 20);

Database readyYou now have sample products and accounts to test the POS.

Important: These sample passwords are placeholders, not secure login credentials. In the actual Java application, use password hashing such as BCrypt, and replace the placeholders with properly hashed passwords.

Part 4: Create your Java POS Project in NetBeans

Step 8: Create a new Java project

How to Use NetBeans 12 in CSCI 1226 Labs

cs.smu.ca (https://cs.smu.ca/~myoung/csci1226/Labs/UsingNetBeans12.html?utm_source=chatgpt.com)

1. Open NetBeans.
2. Click File.
3. Click New Project.
4. Select Java with Ant or Java.
5. Select Java Application.
6. Click Next.
7. Enter project name:

text

JavaPOS

8. Select your project location.
9. Create the main class.
10. Click Finish.

Your project is now created.

Step 9: Create your Java POS packages

Inside the Source Packages folder, create these packages:

text

javapos
│
├── config
│   └── DatabaseConnection.java
│
├── login
│   └── LoginForm.java
│
├── dashboard
│   └── Dashboard.java
│
├── products
│   └── ProductForm.java
│
├── sales
│   └── SalesForm.java
│
├── inventory
│   └── InventoryForm.java
│
├── reports
│   └── ReportsForm.java
│
└── main
    └── Main.java

This organization makes your program easier to maintain.

Step 10: Add MySQL Connector/J

Java needs a JDBC driver to communicate with your XAMPP database.

java - Setting classpath in NetBeans - Stack Overflow

stackoverflow.com (https://stackoverflow.com/questions/57886755/setting-classpath-in-netbeans?utm_source=chatgpt.com)

1. Visit MySQL Connector/J download (https://dev.mysql.com/downloads/connector/j/?utm_source=chatgpt.com).
2. Download the Platform Independent ZIP package.
3. Extract the ZIP file.
4. Find the file named similar to:

text

mysql-connector-j-9.x.x.jar

5. Return to NetBeans.
6. Right-click your JavaPOS project.
7. Select Properties.
8. Select Libraries.
9. Click Add JAR/Folder.
10. Choose the Connector/J JAR file.
11. Click OK.

You have now added the JDBC driver.

The official NetBeans documentation also explains registering database connections and using JDBC drivers.

netbeans.apache.org

+1

Part 5: Connect Java to XAMPP MySQL

Step 11: Create DatabaseConnection.java

Open the config package.

Create a new Java class called:

text

DatabaseConnection

Enter this code:

java


package config;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseConnection {

    private static final String URL =
        "jdbc:mysql://localhost:3306/java_pos";

    private static final String USER = "root";

    private static final String PASSWORD = "";

    public static Connection getConnection()
            throws SQLException {

        return DriverManager.getConnection(
            URL, USER, PASSWORD
        );
    }
}


This example assumes your XAMPP database account is root with an empty password. If you configured a password, enter it instead.

Step 12: Test the database connection

Create a class called TestConnection.

java

import config.DatabaseConnection;
import java.sql.Connection;

public class TestConnection {

    public static void main(String[] args) {

        try (Connection con =
                DatabaseConnection.getConnection()) {

            System.out.println(
                "SUCCESS: Database Connected!"
            );

        } catch (Exception e) {

            e.printStackTrace();

        }
    }
}

Run the program.

Expected output:

text

SUCCESS: Database Connected!

Connection successfulIf you see an error, check:

- XAMPP database service is running.
- Database name is java_pos.
- Port is correct, normally 3306.
- JDBC Connector/J is installed.
- Database username and password are correct.

Part 6: Create the Main Java POS Functions

Now we will build the actual POS screens.

Step 13: Create the login form

GitHub - SanchaiAhilan/Supermarket-Billing-system: A Java application where the Seller can add products under categories, Admin can add manage and the Customer's Bill is printed as PDF, done with NetBeans and Apache Derby

github.com (https://github.com/SanchaiAhilan/Supermarket-Billing-system?utm_source=chatgpt.com)

Your login screen should contain:

- Username field.
- Password field.
- Login button.
- Exit button.

Login functionality:

1. Cashier enters username.
2. Cashier enters password.
3. Java checks the account in the users table.
4. The system verifies the password hash.
5. If correct, open the dashboard.
6. If incorrect, display an error message.

Use PreparedStatement for login queries. Never concatenate user input directly into SQL.

Step 14: Create the Dashboard

Develop point of sale pos or inventory management system in java by Azeemulhassa891 | Fiverr

fiverr.com (https://www.fiverr.com/azeemulhassa891/develop-point-of-sale-pos-or-inventory-management-system-in-java?utm_source=chatgpt.com)

Your dashboard should have these buttons:

Button | Function
Dashboard | Shows system overview
Products | Add, edit and search products
Categories | Manage product categories
Sales | Open cashier screen
Inventory | View and update stock
Reports | Generate sales reports
Users | Manage employee accounts
Logout | Return to login screen

Step 15: Product Management

GitHub - danyahscript/Billing: Billing is a Supermarket Billing System written with Object-Oriented-Programming(OOP) and Java Database Connectivity(JDBC) including GUIs · GitHub

github.com (https://github.com/danyahscript/Billing?utm_source=chatgpt.com)

Your product form should contain:

- Product ID.
- Barcode.
- Product name.
- Category.
- Cost price.
- Selling price.
- Stock quantity.
- Save button.
- Update button.
- Delete button.
- Search field.
- Product table.

Main functions:

Add Product: Save new product information to MySQL.

Update Product: Change product name, price, category, or other permitted details.

Delete Product: Remove or deactivate products according to your stock and sales history rules.

Search Product: Search by barcode or product name.

Step 16: Sales and Cashiering

Cara Membuat Form Transaksi dengan Java | Download Source Code PHP dan Java - Denny id

denny-id.blogspot.com (https://denny-id.blogspot.com/2017/07/cara-membuat-form-transaksi-dengan-java.html?utm_source=chatgpt.com)

This is the most important part of the system.

Your cashier screen should contain:

- Barcode field.
- Product search.
- Product name.
- Price.
- Quantity.
- Add to Cart.
- Remove Item.
- Subtotal.
- Discount.
- Total.
- Cash Received.
- Change.
- Complete Sale.
- Print Receipt.

Example of cashier operation

Suppose the customer purchases:

Product | Quantity | Price | Amount
Rice | 2 | ₱65 | ₱130
Milk | 1 | ₱35 | ₱35
Bread | 2 | ₱15 | ₱30
Total |  |  | ₱195

Customer pays ₱500.

Change = 500 - 195 = ₱305

When the cashier clicks Complete Sale, the program should:

1. Validate the cart.
2. Check available stock.
3. Calculate the final total.
4. Verify the cash payment.
5. Save the sale transaction.
6. Save all sale items.
7. Deduct stock from products.
8. Commit the database transaction.
9. Display the receipt.
10. Clear the shopping cart.

Important: Steps 5–8 must use a single database transaction. If something fails, roll back all the changes to prevent incorrect sales and stock records.

Step 17: Inventory Management

GitHub - mgunawardhana/POS-System-mvc-architecture: semester final pos system using javafx , mysql (Athena Fruit Market System) · GitHub

github.com (https://github.com/mGunawardhana/POS-System-mvc-architecture?utm_source=chatgpt.com)

Inventory automatically tracks your available products.

Functions:

- Stock In – record new deliveries.
- Stock Out – record authorized stock reductions.
- Stock Adjustment – correct inventory discrepancies.
- Low Stock Alert – identify products that need replenishment.
- Stock History – view previous stock movements.

Example:

Transaction | Quantity
Starting stock | 100
Sold | -15
New delivery | +30
Remaining stock | 115

The system should automatically update inventory after a completed sale.

Step 18: Receipt Printing

InterCafe | PC-Kasse mit TSE

blueimage.de (https://www.blueimage.de/intercafe-kasse?utm_source=chatgpt.com)

Your receipt should display:

text

       MY STORE
     SALES RECEIPT

Receipt No: 000001
Date: 12/12/2026

Rice 1kg       2 x 65.00
Milk           1 x 35.00
Bread          2 x 15.00

-------------------------
TOTAL:             195.00
CASH:              500.00
CHANGE:            305.00
-------------------------

     THANK YOU!
     COME AGAIN!

Java can print receipts using Java's PrinterJob or Printable classes, or a compatible thermal printer library.

Step 19: Sales Reports

WebHost PDV - Quer ser GRANDE? Use nosso PDV.

webdesenvolvimento.com.br (https://www.webdesenvolvimento.com.br/pdv/?utm_source=chatgpt.com)

Your reports module should provide:

Report | Information
Daily Sales | Total sales for today
Weekly Sales | Sales for the week
Monthly Sales | Monthly revenue
Product Sales | Best-selling products
Inventory Report | Available stock
Cashier Report | Transactions per cashier
Profit Report | Sales less cost of goods sold

Example SQL query for daily sales:

sql

SELECT
    DATE(sale_date) AS sales_day,
    SUM(total) AS total_sales
FROM sales
WHERE DATE(sale_date) = CURDATE()
GROUP BY DATE(sale_date);

For profit reporting, also account for discounts, returns, and the cost price at the time of sale.

Part 7: How the Complete POS System Works

Here is the normal operation of your store:

1. Start XAMPP
   Start the database service.
2. Open NetBeans
   Run your Java POS project.
3. Login
   Administrator or cashier enters their account.
4. Open Dashboard
   Select the required POS function.
5. Scan Products
   Search or scan products and add them to the cart.
6. Process Payment
   Calculate the total, cash received and change.
7. Complete Transaction
   Save sales and deduct inventory.
8. Print Receipt
   Give the customer their receipt.
9. Generate Reports
   Review daily sales and remaining stock.
10. Close the System
    Reconcile cash and back up the database.

Part 8: Troubleshooting Common Problems

Problem | Solution
XAMPP MySQL won't start | Check port 3306 conflicts
Apache won't start | Check port 80 conflicts
Java cannot connect | Check JDBC URL and credentials
Database not found | Check database name
Product not saving | Check SQL table and permissions
Receipt not printing | Check printer driver
Incorrect inventory | Check sale transaction and stock updates
Duplicate sales | Use unique receipt numbers and transaction controls
Slow POS | Optimize SQL queries and database indexes

Part 9: Important Recommendations for Smooth Operation

For an actual business, implement these features before deployment:

1. Password hashing and role-based permissions.
2. Database backup and restore.
3. Unique receipt numbers.
4. Accurate decimal calculations using Java BigDecimal.
5. Database transaction rollback.
6. Sales cancellation and return management.
7. Cashier shift and cash reconciliation.
8. Audit logs for important changes.
9. Automatic low-stock alerts.
10. Testing of printer, barcode scanner, and cash drawer.

Also, XAMPP is suitable for local development and testing. For a live store, secure the database, restrict network access, and establish a reliable backup plan. Do not expose phpMyAdmin or an unsecured database server to the public internet.

Part 10: Let's Build Your Complete Java POS System

I recommend building it module by module so you can test each function before moving to the next.

Java POS development roadmap

Recommended development sequence

1. Installation and database
   XAMPP, NetBeans, MySQL and JDBC connection.
   Foundation
2. Login and dashboard
   Admin login, cashier login and menu navigation.
3. Product management
   Add, edit, delete, search and barcode.
4. Sales and cashiering
   Shopping cart, checkout, payment and change.
5. Inventory management
   Stock in, stock out and low-stock notifications.
6. Receipt printing
   Thermal printer and receipt formatting.
7. Reports
   Daily, weekly, monthly and profit reports.
8. Final testing
   Backup, security, troubleshooting and deployment.

One important question before we start building the actual source code:

What type of Java POS system do you want?

1. Business type

Complete Grocery Store POS Grocery Store POS

Mini-Mart POS

Restaurant POS

Retail Shop POS

General Business POS

2. Java interface

Java Swing (Desktop Application) Java Swing (Desktop Application)

JavaFX (Desktop Application)

3. User accounts

Admin and Cashier Admin and Cashier

Admin, Manager and Cashier

 Build My Java POS System
