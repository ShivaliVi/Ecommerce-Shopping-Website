Online Shopping Cart (E-Commerce Website)

This is an online shopping website made for selling electronic products.

About

In this project, users can visit the website, register, and log in. They can see all the products, search or filter them by category, and add items to the shopping cart. Multiple items can be added to the cart, and users can increase or decrease the quantity. After updating the cart, they can go to checkout, enter payment details, and place the order. Once the payment is successful, the order will be placed, and users can view the order details and shipping status.

The admin manages the store. They can add new products, update or remove items, and handle inventory. Admins can also see all orders and update their status (shipped or delivered).

One useful feature is the email system. When a user registers, they get a confirmation email. They also receive emails when:

An order is placed

A product is shipped or delivered

A product that was out of stock becomes available again

If an item is out of stock, users will be notified by email once it is available.

⚠️ Note: The payment page is only for demo purposes. It accepts any card details, but no real payment is processed.

Highlights

Users receive emails during:

New registration

Order confirmation

When out-of-stock items become available

Shipment and delivery updates

Technologies Used

Front-End:

HTML

CSS

JavaScript

Bootstrap

Back-End:

Java (JDK 8+)

JDBC

Servlet

JSP

Database:

MySQL

Software and Tools Needed

Git

Java JDK 8+

Eclipse EE

Apache Maven

Tomcat v8.0+

MySQL Server

MySQL Workbench

Dummy Database Setup

Open MySQL Command Prompt or MySQL Workbench.

Log in:
mysql -u <username> -p

Run the SQL script from: databases/mysql_query.sql

Gmail App Password (for emails)

Log in to Gmail.

Enable 2-step verification.

Go to: Google App Passwords

Choose Other, name it "Ellison Electronics," and generate.

Copy the 16-digit password and save it.

Use this app password in the project (not your Gmail password).

Import and Run Project in Eclipse

Open Eclipse EE.

Go to: File > Import > Git > Projects From Git > Clone Uri

Use: https://github.com/ShivaliVi/Ecommerce-Shopping-Website

Update application.properties:

Add your MySQL username/password

Add your Gmail ID and app password

Run Maven Build: clean install

Fix any missing libraries.

Update project with Maven (force update).

Configure Tomcat server in Eclipse.

Run project at:

http://localhost:8080/Ecommerce-Shopping-Website/

Or use another port if needed.

Default login details:

Admin: admin@gmail.com / admin

User: guest@gmail.com / guest

FAQ

Q1. Unable to connect to the database?
A1. Check if MySQL is installed properly and the correct details are added in application.properties. Try maven clean install and force update, then restart.