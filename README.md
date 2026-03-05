# GesTIC

GesTIC is a school resource management system designed to organize and control the use of technical equipment within an educational institution.

The platform allows teachers and students to request technical resources needed for their classes, while administrators manage inventory, approve or reject requests, and ensure proper distribution of available equipment.

This project was developed as a final project for the subject **Proyecto Integrador 3** in a technical high school ICT program.

---

## Project Goal

The project was created to solve the lack of communication regarding the **quantity, availability, and location of IT resources** within the school.

Before this system, teachers and students had limited information about available equipment. GesTIC centralizes this information and provides a structured request system to improve organization and resource distribution.

The project was presented during a final exhibition attended by parents, school authorities, and representatives from the Ministry of Education.

---

## Features

### User Interface
Users (students or teachers) can submit requests for technical resources needed for their classes.

Each request includes:
- Classroom number
- Pickup time
- Return time
- Quantity of resources
- Description of the intended use

### Resource Requests
The system manages resources with **limited availability**, such as:

- Laptops
- Cables
- Motherboards
- Arduino boards
- Other technical equipment

If a resource request is approved, the system automatically reduces the available stock.

Example:
If the school has **100 laptops** and a request for **10 units** is approved, the available stock becomes **90** until the devices are returned.

### Administrator Panel

Administrators have extended permissions, including:

- Approving or rejecting requests
- Adding new resources to the inventory
- Removing resources
- Monitoring available stock
- Managing user accounts
- Removing accounts if necessary

### Inventory Management

The system keeps track of available resources and updates stock dynamically based on approved requests.

---

## Technologies Used

**Frontend**
- HTML
- CSS

**Backend**
- PHP

**Database**
- MySQL

---

## How to Run the Project

This project requires a local server environment.

The system was typically run using **XAMPP**.

Basic steps:

1. Install and start **XAMPP**
2. Place the project folder inside the `htdocs` directory
3. Start **Apache** and **MySQL**
4. Import the database using the SQL files included in the project
5. Open the project in the browser

Example:
http://localhost/GesTIC

## Project Structure
main/
│
├── CodigoBarras/ # System for generating barcodes for each device
├── auth/ # Authentication system (login and access control)
├── Css/ # Stylesheets
├── img/ # Images used in the interface
├── pagina/ # PHP pages of the website
├── sql/ # Database structure and queries
│
└── index.html # Main entry point of the application

## Authors

Developed by:

- Javier Meinard
- Lautaro Blanco
- Thiago Gimenez
- Thiago Sambucetti

---

## Future Improvements

Possible improvements for the project include:

- Implementing a more advanced inventory tracking system
- Adding notifications for request approvals or rejections
- Improving the user interface
- Integrating QR or barcode scanning for faster device tracking
