# Problem Statement

## 1. Title

**Multi-Vendor E-Commerce Marketplace**

**Tagline:**
*A unified digital marketplace connecting customers with multiple independent sellers.*

---

## 2. Domain

**Domain:** E-Commerce / Multi-Vendor Marketplace

The proposed system is a web-based multi-vendor e-commerce marketplace that allows multiple sellers to list and manage their products while customers can discover, compare, purchase, and review products through a single platform.

---

## 3. Who is the user?

The system will support three primary types of users:

### 3.1 Customer

Customers are users who purchase products through the marketplace.

Customers can:

* Register and log in.
* Browse available products.
* Search for products.
* Filter products by category and other available attributes.
* View detailed product information.
* Add products to a shopping cart.
* Update or remove cart items.
* Place orders.
* View their order history and order details.
* Track the status of their orders.
* Submit product reviews and ratings.

### 3.2 Seller

Sellers are independent vendors who use the platform to sell their products.

Sellers can:

* Register and log in as sellers.
* Access a seller dashboard.
* Add new products.
* Edit their own products.
* Remove their own products.
* Manage product stock/inventory.
* View orders containing their products.
* Update the status of relevant orders.

### 3.3 Administrator

The administrator manages and supervises the marketplace.

The administrator can:

* Manage customers.
* Manage sellers.
* Manage product categories.
* Manage products.
* Monitor marketplace orders.
* Manage or remove inappropriate product listings.
* Monitor the overall marketplace activity.

---

## 4. What problem are we solving?

Many independent sellers need a digital platform through which they can present and manage their products without maintaining a separate e-commerce application. At the same time, customers need a convenient way to discover products from multiple sellers through a single marketplace.

Managing products, inventory, customers, carts, orders, and seller activities separately can make the shopping and selling process difficult to organize. Customers may also have difficulty comparing products and managing their purchases when sellers use disconnected platforms.

The proposed system addresses this problem by providing a centralized multi-vendor marketplace where customers can purchase products from different sellers, sellers can manage their own products and orders, and administrators can supervise the marketplace.

The system will provide role-based access and centralized management of products, sellers, customers, carts, orders, payments, and reviews.

---

## 5. Proposed Solution

The proposed solution is a full-stack web-based multi-vendor e-commerce marketplace.

The application will provide separate functionality for customers, sellers, and administrators.

### 5.1 Customer Features

* Customer registration and login.
* Secure authentication using JWT.
* Product browsing.
* Product search.
* Product filtering.
* Product details.
* Shopping cart management.
* Checkout.
* Order placement.
* Order history.
* Order status viewing.
* Product reviews and ratings.
* Customer profile management.

### 5.2 Seller Features

* Seller registration and login.
* Seller dashboard.
* Product creation.
* Product editing.
* Product deletion.
* Product image management.
* Inventory management.
* Seller order management.
* Order status updates.

### 5.3 Administrator Features

* Admin authentication.
* Customer management.
* Seller management.
* Product management.
* Category management.
* Order monitoring.
* Marketplace administration.

### 5.4 Business Logic

The system will contain real marketplace business logic, including:

* Role-based access control.
* Seller-specific product management.
* Product stock management.
* Cart quantity and availability validation.
* Order creation and order-item management.
* Order status management.
* Product review management.
* Product and category relationships.
* Customer and seller relationships.

### 5.5 Future Enhancement

An AI-powered product recommendation feature is planned as the enhancement phase of the project.

The recommendation feature may use customer activity such as viewed products, product categories, and purchase history to provide personalized product suggestions.

This enhancement will be designed and implemented during the final phase of the 60-day capstone project.

---

## 6. Core Entities / Database Tables

The system will contain multiple related database entities.

### Core entities

1. **User**

   * Stores common user information and authentication details.

2. **Role**

   * Defines whether a user is a Customer, Seller, or Administrator.

3. **Seller**

   * Stores seller-specific information.

4. **Category**

   * Stores product categories.

5. **Product**

   * Stores product information such as name, description, price, stock, and seller.

6. **ProductImage**

   * Stores images associated with products.

7. **Cart**

   * Represents a customer's shopping cart.

8. **CartItem**

   * Stores individual products and quantities inside a cart.

9. **Order**

   * Stores customer order information and order status.

10. **OrderItem**

    * Stores individual products belonging to an order.

11. **Payment**

    * Stores simulated payment information associated with an order.

12. **Address**

    * Stores customer delivery addresses.

13. **Review**

    * Stores customer product reviews and ratings.

### Important relationships

* One Seller can have many Products.
* One Category can contain many Products.
* One Customer can have one or more Orders.
* One Order can contain multiple OrderItems.
* One Product can appear in multiple OrderItems.
* One Customer can have a Cart.
* One Cart can contain multiple CartItems.
* One Product can have multiple Reviews.
* One Customer can create multiple Reviews.
* One Order can have an associated Payment.
* One Customer can have multiple Addresses.

The final ER diagram will clearly represent the primary keys, foreign keys, and relationships between these entities.

---

## 7. User Roles & Permissions

### 7.1 Customer

| Permission             | Access |
| ---------------------- | ------ |
| Register               | Yes    |
| Login                  | Yes    |
| Browse products        | Yes    |
| Search products        | Yes    |
| Filter products        | Yes    |
| View product details   | Yes    |
| Manage own cart        | Yes    |
| Place orders           | Yes    |
| View own orders        | Yes    |
| Write product reviews  | Yes    |
| Manage own profile     | Yes    |
| Manage seller products | No     |
| Manage other users     | No     |
| Access admin functions | No     |

### 7.2 Seller

| Permission               | Access |
| ------------------------ | ------ |
| Seller registration      | Yes    |
| Login                    | Yes    |
| Seller dashboard         | Yes    |
| Add products             | Yes    |
| Edit own products        | Yes    |
| Delete own products      | Yes    |
| Manage own inventory     | Yes    |
| View relevant orders     | Yes    |
| Update order status      | Yes    |
| Manage customer accounts | No     |
| Manage other sellers     | No     |
| Access admin functions   | No     |

### 7.3 Administrator

| Permission                         | Access     |
| ---------------------------------- | ---------- |
| Admin login                        | Yes        |
| Manage customers                   | Yes        |
| Manage sellers                     | Yes        |
| Manage categories                  | Yes        |
| Manage products                    | Yes        |
| Monitor orders                     | Yes        |
| Manage marketplace data            | Yes        |
| Access customer private functions  | Controlled |
| Access seller management functions | Yes        |

Role-based authorization will ensure that users can access only the operations permitted for their assigned role.

---

## 8. Success Criteria

The project will be considered successful when the following criteria are achieved:

1. A customer can register and securely log in to the marketplace.

2. A seller can register and securely log in to the seller dashboard.

3. An administrator can securely access administrative functionality.

4. Customers can browse, search, filter, and view products.

5. Customers can add products to a cart and manage cart quantities.

6. Customers can successfully place an order.

7. Customers can view their order history and order status.

8. Sellers can create, update, and delete their own products.

9. Sellers can manage product inventory.

10. Sellers can view and update relevant order statuses.

11. Administrators can manage marketplace users, sellers, categories, and products.

12. The application uses a relational database with at least five properly related database entities.

13. The application follows role-based authentication and authorization.

14. REST APIs are implemented using the selected backend framework.

15. API documentation is available through Swagger/OpenAPI.

16. Basic unit tests are implemented for important business logic.

17. The project uses GitHub with meaningful Conventional Commits and Pull Requests.

18. A CI/CD pipeline is configured using GitHub Actions.

19. The application is deployed to a public cloud-hosted environment by Day 41.

20. The final enhancement is integrated into the same live marketplace before Day 60.

## The capstone requirements specifically require a live public product by Day 41, basic testing, CI/CD, security practices, and a final enhancement by Day 60.

## 9. Out of Scope

To keep the project achievable within the 60-day capstone schedule, the following features are outside the initial project scope:

* Real-world warehouse automation.
* Real-world delivery fleet management.
* Real-time GPS delivery tracking.
* International logistics management.
* International tax management.
* Real bank transaction processing.
* Real payment settlement between marketplace and sellers.
* Native Android and iOS applications.
* Multi-country marketplace operations.
* Advanced enterprise-level analytics.
* Advanced fraud detection systems.
* Large-scale recommendation infrastructure.
* Automated physical product delivery.
* Direct integration with real-world warehouse systems.

The project will use a **payment simulation/sandbox approach** rather than implementing real financial transaction processing.

Advanced AI-based recommendations will be treated as the planned enhancement rather than part of the initial MVP.

---

## 10. Chosen Track

### Backend Track

**Java — Spring Boot**

### Frontend

**React.js**

### Styling

**Bootstrap / Tailwind CSS**

### API Communication

**Axios**

### Backend Framework

**Spring Boot 3.x**

### Security

**Spring Security + JWT**

### ORM / Data Layer

**Spring Data JPA + Hibernate**

### Database

**MySQL 8**

### Build Tool

**Maven**

### Testing

**JUnit 5**

### API Documentation

**Springdoc OpenAPI / Swagger UI**

### Version Control

**Git + GitHub**

### CI/CD

**GitHub Actions**

### Backend Hosting

**Render / Railway**

### Frontend Hosting

**Vercel / Netlify**

### Database Hosting

**Cloud-hosted MySQL**

The selected Java stack follows the Java-track technologies specified in the capstone document.

---

## Project Scope Summary

The final system will provide a complete multi-vendor e-commerce workflow:

```text
Customer
   │
   ├── Register / Login
   ├── Browse Products
   ├── Search / Filter
   ├── Add to Cart
   ├── Checkout
   ├── Place Order
   ├── View Orders
   └── Review Products
          │
          ▼
   Multi-Vendor Marketplace
          ▲
          │
   Seller
   │
   ├── Register / Login
   ├── Seller Dashboard
   ├── Add Products
   ├── Manage Products
   ├── Manage Inventory
   └── Manage Orders
          │
          ▲
          │
   Administrator
   │
   ├── Manage Customers
   ├── Manage Sellers
   ├── Manage Products
   ├── Manage Categories
   └── Monitor Marketplace
```

### Planned 60-Day Outcome

By the end of the capstone, the project will progress from a documented problem statement to a cloud-hosted full-stack multi-vendor marketplace with authentication, role-based access, product and inventory management, shopping cart, order processing, testing, CI/CD, API documentation, and one integrated enhancement.

---

**Document Status:** Day 1 — Problem Statement Draft for Finalization
**Chosen Development Track:** Java / Spring Boot
**Project Type:** Full-Stack Web Application
