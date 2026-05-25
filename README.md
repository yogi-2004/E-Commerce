S M Shopping E-Commerce  https://drive.google.com/file/d/1z5pbJxGjUZAr6lpy9GRqX4A-YWN8F1wt/view?usp=drive_link

S M Shopping is a full-featured e-commerce application built with Java, Spring Boot, Thymeleaf, MySQL, HTML, CSS, and JavaScript. It provides users with a seamless shopping experience along with an admin dashboard for product and category management.

Features
User Authentication: Login and Registration functionality for customers.
Home Page: Display products and categories.
Admin Dashboard: Admin can add, update, and delete categories and products.
CRUD Operations: Full CRUD support on products and categories.
Responsive Design: Built with HTML, CSS for seamless mobile and desktop experience.
APIs: RESTful APIs for product and category management.
Technologies Used
Java (Core + OOPs)
Spring Boot (MVC, Dependency Injection, Security)
Thymeleaf for server-side rendering
MySQL for database
HTML, CSS, JavaScript for frontend
REST APIs for backend communication
Installation

Clone the repository:

git clone <repository-url>

Navigate to the project directory:

cd S_M_Shopping
Ensure you have MySQL installed and create a database (e.g., 'user').
Update application.properties file with your MySQL credentials.

Build and run the project:

mvn spring-boot:run
Open your browser and go to: http://localhost:8789
Usage
Register as a user to access the shopping platform.
Admins can add, edit, or delete products and categories.
Users can browse products by categories and place orders.
API Endpoints
GET /api/products - Get all products
GET /api/categories - Get all categories
POST /api/products - Add a new product
PUT /api/products/{id} - Update a product
DELETE /api/products/{id} - Delete a product
License

This project is licensed under the MIT License.

Contributing

Contributions are welcome! Please fork the repository and submit a pull request.
