CampusBites – Entity Relationship Diagram (ERD)

Project Overview

CampusBites is a conceptual database design project for a campus food ordering and delivery system.

This project focuses on creating an Entity Relationship Diagram (ERD) based on business requirements. The diagram represents the main entities, their attributes, relationships, cardinalities, and participation constraints involved in a food ordering platform.

Project Details:

* Project Name: CampusBites
* Assignment: DBMS Assignment 1
* Course: DBMS and SQL Laboratory
* Module: Data Modelling – Conceptual Design
* Author: Swati Rekam

Objectives

The main objectives of this project are:

* Identify entities and their attributes from business requirements.
* Establish relationships between different entities.
* Define cardinality (1:1, 1:N, M:N) for relationships.
* Identify weak entities and identifying relationships.
* Represent total and partial participation.
* Understand recursive (unary) relationships.
* Convert business rules into a conceptual database model.

Entities

The ER diagram consists of 10 entities:

1. Restaurant – Stores restaurant information such as restaurant ID, name, location, and phone number.
2. MenuItem – Stores menu item details such as item ID, name, price, and category.
3. Customer – Stores customer information such as customer ID, name, email, and phone number.
4. Address – Stores customer address details, including address type and address line.
5. Order – Stores order information such as order ID, date, time, and status.
6. OrderItem – A weak entity that stores individual items belonging to an order, including quantity and price at the time of ordering.
7. Rider – Stores rider details such as rider ID, name, phone number, and licence number.
8. Payment – Stores payment details such as payment ID, amount, method, and status.
9. Rating – Stores customer ratings and optional comments for orders.
10. PromoCode – Represents promotional codes that can be applied to orders.

Relationships

The ER diagram includes the following relationships:

* Offers: A restaurant offers multiple menu items.
* Has: A customer can have multiple addresses.
* Places: A customer can place multiple orders.
* Contains: An order contains multiple order items.
* Points To: Each order item refers to a menu item.
* Orders: Represents the many-to-many relationship between orders and menu items, resolved through OrderItem.
* Prepares: A restaurant prepares multiple orders.
* Delivers: A rider can deliver multiple orders.
* Refers: A rider can refer other riders.
* Paid By: Each order has exactly one payment.
* Gives: A customer can give multiple ratings.
* Receives: An order may receive a rating.
* Applied To: A promo code can be applied to multiple orders.

Important ER Diagram Concepts

1. Weak Entity

OrderItem is represented as a weak entity because it depends on Order for its existence.

2. Identifying Relationship

The relationship between Order and OrderItem is called Contains and is represented using a double diamond.

3. Many-to-Many Relationship

The relationship between Order and MenuItem is many-to-many (M:N). It is resolved through the weak entity OrderItem.

4. Recursive Relationship

The Rider entity has a recursive relationship called Refers, where one rider can refer another rider.

5. Cardinality

The diagram uses:

* 1:1 – One-to-One
* 1:N – One-to-Many
* M:N – Many-to-Many

6. Participation Constraints

* Single line represents partial (optional) participation.
* Double line represents total (mandatory) participation.

Business Rules and Constraints

Some important business rules considered in the design are:

* Menu item categories are limited to Starter, Main, Dessert, and Drink.
* Order status can be Placed, Preparing, Delivered, or Cancelled.
* Rating stars must be between 1 and 5.
* Customer email must be unique.
* Rider licence number must be unique.
* An order must belong to exactly one customer.
* An order must be prepared by exactly one restaurant.
* Each order has exactly one payment.
* A rating is optional.
* A delivered order must have a rider.

Some of these rules require additional SQL constraints or application-level validation during implementation.

Tools Used

* diagrams.net (draw.io): Used to create the Entity Relationship Diagram.
* DBMS Concepts: Used for entity identification, relationship mapping, cardinality, and participation constraints.

Repository Structure

CampusBites-ERD/
│
├── README.md
├── Swati_Rekam_ERD.drawio
└── Swati_Rekam_ERD.pdf

Learning Outcomes

Through this project, I learned how to:

* Analyse business requirements.
* Identify entities and attributes.
* Create relationships between entities.
* Understand cardinality and participation constraints.
* Identify weak entities and recursive relationships.
* Design a conceptual ER diagram.
* Translate real-world business rules into a database model.

Author

Swati Rekam

DBMS and SQL Laboratory
Data Modelling – Conceptual Design

⸻

This project was created as part of DBMS Assignment 1.
