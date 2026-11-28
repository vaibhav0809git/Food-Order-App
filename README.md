# Food Order App (Backend)

A RESTful backend API for a food ordering system, built with NestJS, Prisma, and MySQL. It includes JWT authentication, role-based access control, cart management, and order processing.

**Author:** Vaibhav Davhale · GitHub: [@vaibhav0809git](https://github.com/vaibhav0809git)

## Features

- User authentication with JWT
- Role-based access control (Admin, Manager, Member)
- Cart management
- Order creation from the cart
- Checkout and cancellation of orders (Admin and Manager only)
- Database access through the Prisma ORM with MySQL

## Tech Stack

- [NestJS](https://nestjs.com/)
- [Prisma](https://www.prisma.io/)
- [MySQL](https://www.mysql.com/)
- [JWT](https://jwt.io/) authentication
- [TypeScript](https://www.typescriptlang.org/)

## Prerequisites

- [Node.js](https://nodejs.org/) (version 18 or later) and npm
- MySQL 8.0 or later, running locally

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/vaibhav0809git/Food-Order-App.git
```

### 2. Go into the project folder

```bash
cd Food-Order-App
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL="mysql://USER:PASSWORD@localhost:3306/foodapp"
JWT_SECRET="your_secret_key"
```

Replace `USER` and `PASSWORD` with your MySQL credentials, and use a long, random value for `JWT_SECRET`.

> Never commit your `.env` file. Make sure it's listed in `.gitignore`.

### 5. Run database migrations

```bash
npx prisma migrate dev
```

### 6. Start the server

```bash
npm run start:dev
```

The server runs at **http://localhost:3000**.

## API Endpoints

| Method | Endpoint          | Description                        | Access           |
|--------|-------------------|------------------------------------|------------------|
| POST   | `/auth/login`     | Log in and receive a JWT           | Public           |
| POST   | `/cart`           | Add an item to the cart            | Authenticated    |
| POST   | `/order`          | Create an order from the cart      | Authenticated    |
| GET    | `/order`          | Get your orders                    | Authenticated    |
| POST   | `/order/checkout` | Check out an order                 | Admin, Manager   |
| POST   | `/order/cancel`   | Cancel an order                    | Admin, Manager   |

### Example: Checkout an order

```http
POST /order/checkout
Authorization: Bearer <your_jwt_token>
Content-Type: application/json

{
  "orderId": 1
}
```

### Example: Cancel an order

```http
POST /order/cancel
Authorization: Bearer <your_jwt_token>
Content-Type: application/json

{
  "orderId": 1
}
```

## Notes

- All protected routes require a JWT in the `Authorization` header.
- Members can create orders but cannot check out or cancel them.
- Only Admin and Manager roles can check out and cancel orders.
