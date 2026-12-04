# 📚 PageTurner – Full-Stack Online Bookstore

PageTurner is a modern, responsive full-stack online bookstore that allows users to explore novels, manage their shopping carts, save favourite books, write reviews, and place orders.

🌐 **Live Demo:** https://pageturner-bookstore-sigma.vercel.app/

## ✨ Features

### Customer Features
- Browse and search books
- Filter books by category and price
- View detailed book information
- User registration and login
- Shopping cart management
- Personal wishlist
- Book reviews
- User profile and order history
- Forgot password and password recovery

### Admin Features
- Admin dashboard
- Add, edit, and delete books
- Manage book inventory
- Upload book covers
- Manage customer orders
- Update order statuses

### Payment & Security
- Stripe Checkout integration (test mode)
- JWT authentication
- Password hashing with bcrypt
- API input validation
- CORS protection
- Helmet security headers
- API rate limiting

## 🛠️ Technologies Used

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Backend | Node.js, Express 5 |
| Database | MongoDB Atlas |
| API | REST API |
| HTTP Client | Axios |
| Routing | React Router |
| Authentication | JWT, bcryptjs |
| Payments | Stripe Checkout |
| Styling | CSS |
| Security | Helmet, CORS, Express Rate Limit |

## 📸 Screenshots


### Homepage
![Homepage](docs/screenshots/home.png)

### Sign Up
![Sign Up](docs/screenshots/signup.png)

### Login
![Login](docs/screenshots/login.png)

### Book Catalogue
![Books](docs/screenshots/books.png)

### Book Details
![Book Details](docs/screenshots/book-detail.png)

### Shopping Cart
![Cart](docs/screenshots/cart.png)

### Wishlist
![Wishlist](docs/screenshots/wishlist.png)

### Admin Dashboard
![Admin](docs/screenshots/admin-dashboard.png)

## 🔌 API Integration

PageTurner uses a custom REST API developed with Node.js and Express.

The API connects the frontend to MongoDB Atlas and handles:
- User authentication and registration
- Book catalogue operations
- Cart and wishlist management
- Reviews and orders
- Admin operations
- Stripe checkout and payment verification

## 🗄️ Database

MongoDB Atlas is used to store application data, including:
- User accounts
- Book information
- Shopping carts and wishlists
- Reviews
- Orders and inventory

## 🚀 Deployment

The application is deployed on Vercel.

- Frontend: Vercel
- Backend/API: Vercel
- Database: MongoDB Atlas

## ⚙️ Local Installation

### Requirements
- Node.js
- npm
- MongoDB Atlas account
- Stripe test account

### 1. Clone the repository

```bash
git clone https://github.com/tashkeen13/pageturner-bookstore.git
cd pageturner-bookstore
```

### 2. Install backend dependencies

```bash
cd server
npm install
```

Configure your backend environment variables using `.env.example`.

### 3. Start the backend

```bash
npm run dev
```

### 4. Install frontend dependencies

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## 💳 Stripe Test Payment

Stripe Checkout is integrated in test mode.

Test card: `4242 4242 4242 4242`

Use any future expiry date and any three-digit CVC. No real payment is processed.

## 🔐 Security

- Keep environment variables and API secrets private.
- Never upload `.env` files or database credentials.
- Use Stripe test credentials for testing.

## 👩‍💻 Developer

**Tashkeen Khawar**

Software Engineering

This project demonstrates full-stack web development, REST API integration, database management, authentication, payment integration, and responsive UI development.

---

 Thank you for checking out PageTurner!
