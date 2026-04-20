# Assignment 12 - CRUD with MongoDB, Express, and Mongoose

## Setup

1. Install dependencies:
   npm install
2. Configure environment:
   - Copy `.env.example` to `.env`
   - Add your MongoDB URI
3. Run server:
   npm run dev

## Base URL

http://localhost:5503

## Product API Endpoints

- POST `/api/products` - Create product
- GET `/api/products` - Get all products (supports pagination, search, and category filter)
- GET `/api/products/:id` - Get product by ID
- PUT `/api/products/:id` - Update product
- DELETE `/api/products/:id` - Delete product

## Query Parameters for GET `/api/products`

- `page` (default: 1)
- `limit` (default: 10)
- `search` (search by product title)
- `category` (filter by category)

Example:

GET `/api/products?page=1&limit=5&search=phone&category=electronics`
