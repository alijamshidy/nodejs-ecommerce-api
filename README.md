# Node.js e-commerce API

An Express and MongoDB backend for a multi-vendor marketplace. It serves admins, sellers, and customers through a REST API and a Socket.IO chat server on the same port. The [multi-vendor-ecommerce](https://github.com/alijamshidy/multi-vendor-ecommerce) frontend consumes this API.

![Swagger UI listing the marketplace endpoints](docs/screenshots/swagger.png)

Once the server runs, Swagger UI is at [`http://localhost:5000/api-docs`](http://localhost:5000/api-docs) and the OpenAPI 3 JSON is at `/api-docs.json`.

## Features

- Authentication: separate flows for admins and sellers, and for customers. Customers can also sign in with an email one-time password (OTP) and reset passwords by email
- Catalog: products, categories, and collections with Cloudinary image uploads
- Sellers: registration, admin approval, and activation or deactivation
- Storefront: product search and filters, price range and latest products, reviews, cart, and wishlist
- Orders: placement, history, and status updates for customers, sellers, and admins
- Reports: sales reports for admins and for each seller
- Content management: FAQ, header, slider, contact, and recommendation sections with public reads and authenticated edits
- Chat: customer to seller, seller to admin, and admin to customer messaging through REST endpoints and Socket.IO events
- Payments: Stripe Connect account creation for sellers

## Tech stack

- [Node.js](https://nodejs.org/) 20 and [Express](https://expressjs.com/) 4
- [MongoDB](https://www.mongodb.com/) with [Mongoose](https://mongoosejs.com/) 8
- [Socket.IO](https://socket.io/) 4
- [JSON Web Tokens](https://jwt.io/) and `bcrypt` for authentication
- [Cloudinary](https://cloudinary.com/) and `formidable` for uploads
- [Stripe](https://stripe.com/) and [Nodemailer](https://nodemailer.com/)
- [swagger-ui-express](https://github.com/scottie1984/swagger-ui-express) for the API docs

## Getting started

### Prerequisites

- Node.js 20 or later
- A MongoDB instance (local or Atlas), or Docker
- A Cloudinary account for image uploads
- A Stripe account for seller onboarding
- An SMTP account for OTP and password reset emails

### Run locally

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/alijamshidy/nodejs-ecommerce-api.git
   cd nodejs-ecommerce-api
   npm install
   ```

2. Create the environment file and fill in your values:

   ```bash
   cp .env.example .env
   ```

3. Seed demo data:

   ```bash
   npm run seed
   ```

4. Start the server with nodemon:

   ```bash
   npm run dev
   ```

The API runs at `http://localhost:5000` and every REST route lives under `/api`.

`npm run seed` skips collections that already hold data. `npm run seed:force` drops the seeded collections first and then recreates them.

### Run with Docker

```bash
docker compose up --build
```

Compose starts three services:

- `mongodb`: MongoDB on port 27017 with the `./init_data` folder mounted for first-time initialization
- `seed`: a one-time job that runs `node seed/seed.js`
- `backend`: the API on port 5000, started after MongoDB is healthy and seeding finishes. Compose sets `DB_URL` to `mongodb://mongodb:27017/myapp_db`

Compose reads the other values from your `.env` file, so create it first.

## Environment variables

[`.env.example`](.env.example) lists every variable. The Cloudinary variable names are lowercase and must match exactly.

| Variable | Description |
| --- | --- |
| `PORT` | HTTP port. The frontend expects `5000` |
| `DB_URL` | MongoDB connection string |
| `SECRET` | Secret used to sign JWTs, which expire after 7 days |
| `cloud_name`, `api_key`, `api_secret` | Cloudinary credentials |
| `STRIPE_SECRET_KEY` | Stripe secret key for Connect onboarding |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE` | SMTP server settings |
| `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | SMTP credentials and sender address |

## Demo accounts

The seed data creates these accounts. All of them use the password `123456`.

| Role | Email |
| --- | --- |
| Admin | `a@admin.com` |
| Seller | `seller1@test.com`, `seller2@test.com`, and so on. `seller2` starts with a `pending` status |
| Customer | `customer1@test.com`, `customer2@test.com`, and so on |

> [!WARNING]
> These accounts exist for local development. Remove them before you deploy.

## Authentication

The server accepts a JWT from the `accessToken` cookie, the `customerToken` cookie, or an `Authorization: Bearer` header, and reads the user role from the token. Protected routes answer `409` when the token is missing or invalid.

CORS allows credentials. Change the `cors` origins in `server.js` when you host a frontend somewhere other than `localhost:3000` or `localhost:3001`.

## API overview

Swagger UI documents every route. This table lists the route groups:

| Group | Example routes |
| --- | --- |
| Admin and seller auth | `POST /api/admin-login`, `POST /api/seller-register`, `POST /api/seller-login`, `GET /api/get-user`, `GET /api/logout` |
| Customer auth | `POST /api/customer/customer-register`, `POST /api/customer/customer-login`, `POST /api/customer/send-otp`, `POST /api/customer/verify-otp` |
| Storefront | `GET /api/home/get-product`, `GET /api/home/query-products`, `GET /api/home/product-details/:slug` |
| Cart and wishlist | `POST /api/home/product/add-to-card`, `POST /api/home/product/add-to-wishlist` |
| Orders | `POST /api/home/order/place-order`, `GET /api/admin-orders` |
| Catalog management | `POST /api/product-add`, `POST /api/category-add`, `POST /api/collection-add` |
| Sellers | `GET /api/get-sellers`, `POST /api/seller-status-update` |
| Reports | `GET /api/admin/sales-report`, `GET /api/seller/sales-report/:sellerId` |
| Content | `GET /api/faq`, `GET /api/slider`, and authenticated writes under `/api/content/*` |
| Payments | `GET /api/payment/create-stripe-connect-account` |

### Socket.IO events

Clients connect to the same port as the REST API. The server handles these events:

- `add_user`, `add_seller`, `add_admin`: register a connected customer, seller, or admin
- `send_customer_message`, `send_seller_message`: relay messages between a customer and a seller
- `send_message_admin_to_seller`, `send_message_seller_to_admin`: relay messages between an admin and a seller
- `send_message_admin_to_customer`, `send_message_customer_to_admin`: relay messages between an admin and a customer

The server tracks online users in memory and broadcasts the `activeSeller` list whenever someone connects or disconnects.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the server with nodemon |
| `npm start` | Start the server with Node.js |
| `npm run seed` | Seed demo data and skip collections that hold data |
| `npm run seed:force` | Drop the seeded collections and seed again |
| `npm run seed:generate` | Regenerate `seed/init.js` from `seed/build-data.js` |

## Project structure

```text
server.js        Express app, Socket.IO handlers, and route mounting
routes/          Express routers
controllers/     Request handlers grouped by domain
models/          Mongoose schemas
middlewares/     JWT verification
utils/           Token, email, database, and query helpers
seed/            Seed scripts and data builders
init_data/       Initialization data mounted into the Docker MongoDB container
docs/            Swagger setup and OpenAPI path definitions
```

[`AGENTS.md`](AGENTS.md) documents conventions for contributors and AI coding agents.
