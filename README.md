"# Online-Grocery-Order-Management-API"

/ 11. API Documentation (README)

// ============================================



/\*

\# Online Grocery Order Management API



\## Overview

RESTful API service for managing an online grocery ordering system with CRUD operations for Customers, Grocery Items, and Orders.



\## Technology Stack

\- Java 17

\- Spring Boot 3.2.0

\- Spring Data JPA

\- H2 Database (In-memory)

\- Lombok

\- Maven



\## Setup Instructions



1\. Clone the repository

2\. Navigate to the project directory

3\. Run: `mvn clean install`

4\. Run: `mvn spring-boot:run`

5\. Application starts on: http://localhost:8080

6\. H2 Console: http://localhost:8080/h2-console



\## API Endpoints



\### Customer Management



\#### GET /api/customers

Get all customers

Response: 200 OK



\#### GET /api/customers/{id}

Get customer by ID

Response: 200 OK or 404 Not Found



\#### POST /api/customers

Create a new customer

Request Body:

{

&nbsp; "name": "John Doe",

&nbsp; "email": "john@example.com",

&nbsp; "address": "123 Main St",

&nbsp; "phone": "1234567890"

}

Response: 201 Created



\#### PUT /api/customers/{id}

Update existing customer

Request Body: Same as POST

Response: 200 OK or 404 Not Found



\#### DELETE /api/customers/{id}

Delete customer

Response: 204 No Content or 404 Not Found



\### Grocery Item Management



\#### GET /api/grocery-items

Get all grocery items (Optional query param: ?category=Fruits)

Response: 200 OK



\#### GET /api/grocery-items/{id}

Get grocery item by ID

Response: 200 OK or 404 Not Found



\#### POST /api/grocery-items

Create a new grocery item

Request Body:

{

&nbsp; "name": "Apple",

&nbsp; "category": "Fruits",

&nbsp; "price": 2.50,

&nbsp; "quantity": 100

}

Response: 201 Created



\#### PUT /api/grocery-items/{id}

Update existing grocery item

Request Body: Same as POST

Response: 200 OK or 404 Not Found



\#### DELETE /api/grocery-items/{id}

Delete grocery item

Response: 204 No Content or 404 Not Found



\### Order Management



\#### GET /api/orders

Get all orders (Optional query param: ?customerId=1)

Response: 200 OK



\#### GET /api/orders/{id}

Get order by ID

Response: 200 OK or 404 Not Found



\#### POST /api/orders

Create a new order

Request Body:

{

&nbsp; "customerId": 1,

&nbsp; "groceryItemIds": \[1, 2, 3]

}

Response: 201 Created

Note: Total price is calculated automatically



\#### PUT /api/orders/{id}

Update existing order

Request Body: Same as POST

Response: 200 OK or 404 Not Found



\#### DELETE /api/orders/{id}

Delete order

Response: 204 No Content or 404 Not Found



\## Error Responses



\### 400 Bad Request - Validation Error

{

&nbsp; "timestamp": "2024-10-31T10:15:30",

&nbsp; "status": 400,

&nbsp; "error": "Validation Failed",

&nbsp; "message": "Input validation failed",

&nbsp; "path": "/api/customers",

&nbsp; "validationErrors": {

&nbsp;   "email": "Email should be valid",

&nbsp;   "phone": "Phone must be 10 digits"

&nbsp; }

}



\### 404 Not Found

{

&nbsp; "timestamp": "2024-10-31T10:15:30",

&nbsp; "status": 404,

&nbsp; "error": "Not Found",

&nbsp; "message": "Customer not found with id: 999",

&nbsp; "path": "/api/customers/999"

}



\### 409 Conflict

{

&nbsp; "timestamp": "2024-10-31T10:15:30",

&nbsp; "status": 409,

&nbsp; "error": "Conflict",

&nbsp; "message": "Customer with email john@example.com already exists",

&nbsp; "path": "/api/customers"

}



\## Testing



Run unit tests:

```

mvn test

```



\## Database Schema



\### Customers Table

\- id (PK)

\- name

\- email (unique)

\- address

\- phone



\### Grocery\_Items Table

\- id (PK)

\- name

\- category

\- price

\- quantity



\### Orders Table

\- id (PK)

\- customer\_id (FK)

\- order\_date

\- total\_price



\### Order\_Grocery\_Items (Join Table)

\- order\_id (FK)

\- grocery\_item\_id (FK)



\## Features Implemented



✅ Complete CRUD operations for all entities

✅ Many-to-Many relationship between Orders and Grocery Items

✅ One-to-Many relationship between Customers and Orders

✅ Automatic total price calculation

✅ Comprehensive error handling with proper HTTP status codes

✅ Input validation with detailed error messages

✅ Unit tests for service layer

✅ RESTful API design principles

✅ DTO pattern for clean API contracts

✅ H2 in-memory database for easy setup



\*/

