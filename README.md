# E-Commerce Web Application

A complete, production-ready e-commerce platform built with React, Next.js, Node.js, Express, and MongoDB.

## 🚀 Features

### User Features
- JWT-based authentication with bcrypt password hashing
- User registration and login
- Profile management (update name, email, password)
- Order history tracking

### Product Features
- Product listing with pagination
- Advanced filtering by categories
- Full-text search functionality
- Product reviews and ratings system

### Shopping Features
- Dynamic shopping cart with persistent storage
- Checkout flow with shipping address validation
- Order summary and confirmation

### Payment
- Stripe payment integration
- Payment status tracking
- Order creation after successful payment

### Admin Panel
- Admin authentication and dashboard
- User management (CRUD)
- Product management (CRUD)
- Order management with status updates

## 📋 Tech Stack

**Frontend:**
- React 18
- Next.js 13+ (SSR & SSG)
- TypeScript
- Redux Toolkit for state management
- Tailwind CSS for styling
- Axios for API calls

**Backend:**
- Node.js with Express
- MongoDB with Mongoose ORM
- JWT for authentication
- bcryptjs for password hashing
- Joi for input validation
- Cloudinary for image uploads

**DevOps:**
- Docker & Docker Compose
- Environment-based configuration

## 🏃 Quick Start

### Prerequisites
- Node.js 16+
- MongoDB
- Stripe Account
- Cloudinary Account

### Backend Setup
```bash
cd backend
cp .env.example .env.local
npm install
npm run dev
```

### Frontend Setup
```bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev
```

### Docker Setup
```bash
docker-compose up --build
```

## 📚 API Documentation

See `BACKEND_API.md` for detailed API documentation.

## 📝 License

MIT
