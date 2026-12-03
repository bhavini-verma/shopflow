# ShopFlow: E-Commerce REST API

*Built while learning Spring Boot, with guidance from the Dailycodework "Dream Shop" course.*

A backend e-commerce REST API built with **Java 17** and **Spring Boot 3**. It covers user accounts, a product catalogue with categories and images, shopping carts and order placement, secured with **Spring Security and stateless JWT authentication**.

## Features

- **JWT authentication:** login returns a signed token; protected endpoints are checked by a custom JWT filter
- **Role-based access** with Spring Security
- **Product catalogue:** CRUD for products, with search by name, brand and category
- **Categories and images:** category management, plus product image upload, download, update and delete
- **Shopping cart:** add, update and remove items; view cart and total price
- **Orders:** place orders from the cart and view a user's order history
- **Layered architecture:** controllers, services (with interfaces), repositories, DTOs and request/response models
- **Global exception handling** with consistent `ApiResponse` wrappers
- **Validation** of incoming requests and **ModelMapper** for entity-to-DTO mapping

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3, Spring Web |
| Security | Spring Security, JWT (jjwt) |
| Persistence | Spring Data JPA, Hibernate, MySQL |
| Utilities | Lombok, ModelMapper, Bean Validation |
| Build | Maven (wrapper included) |
| Testing | Postman, Spring Boot Test |

## API Endpoints

| Area | Method | Endpoint |
|---|---|---|
| Auth | POST | `/auth/login` |
| Users | GET / POST / PUT / DELETE | `/users/{userId}/user`, `/users/add`, `/users/{userId}/update`, `/users/{userId}/delete` |
| Products | GET / POST / PUT / DELETE | `/api/products`, `/api/products/{productId}`, `/api/products/add` |
| Product search | GET | `/api/products/name/{name}`, `/api/products/brand/{brand}`, `/api/products/category/{category}` |
| Categories | GET / POST / DELETE | `/api/categories/all`, `/api/categories/add`, `/api/categories/{id}`, `/api/categories/name/{name}` |
| Images | POST / GET / PUT / DELETE | `/api/images/upload`, `/api/images/download/{imageId}`, `/api/images/update/{imageId}`, `/api/images/{id}` |
| Cart | GET / DELETE | `/carts/{cartId}/my-cart`, `/carts/{cartId}/clear`, `/carts/{cartId}/cart/total-price` |
| Cart items | POST / PUT / DELETE | `/api/cartItems/item/add`, `/api/cartItems/cart/{cartId}/item/{productId}/update`, `/api/cartItems/{cartId}/item/{productId}/remove` |
| Orders | POST / GET | `/api/orders/order`, `/api/orders/{orderId}/order`, `/api/orders/{userId}/orders` |

Auth, user and cart routes use the configurable `${api.prefix}` set in `application.properties`.

## Project Structure

```
src/main/java/.../dreamshop/
  controller/    REST controllers
  service/       Business logic (cart, order, image, user)
  product/       Product service
  category/      Category service
  repository/    Spring Data JPA repositories
  model/         JPA entities and security (JWT filter, user details)
  dto/           Data transfer objects
  request/       Request bodies
  response/      ApiResponse and JwtResponse
  exceptions/    Custom exceptions and global handler
```

## Getting Started

**Prerequisites:** JDK 17 and a running MySQL instance.

1. Set your database URL, username and password in `src/main/resources/application.properties`.
2. Build the project:
   ```bash
   ./mvnw clean compile
   ```
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
4. The API runs at `http://localhost:8080`. Log in via `/auth/login` and pass the token as `Authorization: Bearer <token>`.

## Testing

Endpoints were tested with **Postman**. Run the unit tests with:
```bash
./mvnw test
```

---
**Author:** Bhavini Verma, B.Tech ECE, VIT Vellore
