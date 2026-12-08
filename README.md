# Aanchal

**Aanchal** is a platform that connects parents with experienced women from rural areas who provide baby massage, bathing and care services. It helps parents find trusted, experienced caregivers, and gives rural women a way to earn from the skills they already have.

> Status: Work in progress. Being built step by step over 10 days.

## The Problem

- Parents, especially new ones, want experienced and trustworthy help for baby massage and bathing, but finding it is hard.
- Many women in villages have years of hands-on experience in newborn care, but no platform to earn from it.

## The Solution

Aanchal brings both sides together:

- **Parents** can search for caregivers, view their experience and services, and book them.
- **Caregivers** can create a profile, list their services and rates, manage bookings and track their earnings.
- **Admins** verify caregivers so parents can trust who they are booking.

## Features

### Done
- [x] Project setup with Express server and folder structure

### Planned
- [ ] User registration and login (JWT authentication, password hashing)
- [ ] Role-based access: parent, caregiver, admin
- [ ] Caregiver profile (village, years of experience, services, rates)
- [ ] Search and filter caregivers
- [ ] Booking system for parents
- [ ] Caregiver dashboard for bookings and earnings
- [ ] Admin panel for caregiver verification
- [ ] Reviews and ratings
- [ ] Flutter mobile app using the same backend API
- [ ] Deployment (Render and Vercel)

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express.js |
| Database | MongoDB (Atlas), Mongoose |
| Authentication | JWT, bcrypt |
| Web frontend | React |
| Mobile app | Flutter |
| Tools | Git, GitHub, Postman |

## Architecture

One backend REST API serves both the React website and the Flutter app, so the logic is written only once.

```
React Web App ──┐
                ├──► Express REST API ──► MongoDB Atlas
Flutter App  ───┘
```

## Project Structure

```
aanchal/
├── client/            # React web app
├── server/            # Express backend
│   ├── config/        # Database connection
│   ├── models/        # Mongoose schemas
│   ├── routes/        # API routes
│   ├── controllers/   # Business logic
│   ├── middleware/    # Auth and other middleware
│   └── index.js       # Server entry point
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites
- Node.js (LTS)
- Git
- A MongoDB Atlas account (from Day 2 onwards)

### Run the backend locally

```bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/aanchal.git
cd aanchal/server

# 2. Install dependencies
npm install

# 3. Create a .env file inside the server folder
#    PORT=5000

# 4. Start the server in development mode
npm run dev
```

The API will be running at `http://localhost:5000`.

### Available endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check that the API is running |
| GET | `/api/health` | Health check |

More endpoints will be added as the project grows.

## Development Approach

This project is built in small daily steps, with a separate Git branch and pull request for each feature, and clear commit messages. Each day's progress is documented below.

## Progress Log

- **Day 1:** Project setup, folder structure, Express server, GitHub repository

## Author

**Ujjwala Wagh**
GitHub: [UjjwalaWagh4699](https://github.com/UjjwalaWagh4699)