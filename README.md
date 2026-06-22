# StudyNotion — EdTech Learning Platform

> A full-stack EdTech platform where students discover, purchase, and consume courses — and instructors create, manage, and analyze their educational content.
> 
---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Core Modules](#core-modules)
- [Future Improvements](#future-improvements

---

## Overview

**StudyNotion** is a production-ready EdTech platform built with the **MERN Stack**. It supports:

- Secure JWT authentication with OTP email verification
- Role-based access for Students, Instructors, and Admins
- Course creation, media uploads, video lectures, and curriculum building
- Payment processing via Razorpay with automatic enrollment
- Progress tracking, ratings, reviews, and instructor analytics

---

## Features

### Authentication & Authorization
- JWT-based authentication
- OTP email verification
- Role-based access control (Student / Instructor / Admin-ready)
- Password reset and update functionality

### Student Features
- Browse and search courses
- View detailed course information
- Purchase courses securely via Razorpay
- Access enrolled courses and track learning progress
- Watch video lectures
- Submit ratings and reviews
- Manage profile settings

### Instructor Features
- Dedicated instructor dashboard
- Create, publish, edit, and delete courses
- Upload thumbnails and media content
- Build course curriculum with sections and subsections
- View enrolled students and revenue analytics

### Course Management
- Category and catalog system
- Draft and published course states
- Course curriculum builder
- Video lectures with learning objectives
- Auto course duration calculation

### Payments
- Razorpay integration
- Secure payment verification
- Automated course enrollment post-payment
- Payment success email notifications

### Communication
- Contact Us form
- Enrollment confirmation emails
- Password update emails
- Payment success emails

---

## Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React.js | UI framework |
| Redux Toolkit | State management |
| React Router DOM | Client-side routing |
| Tailwind CSS | Styling |
| Axios | HTTP requests |
| React Hook Form | Form handling |
| Chart.js | Analytics charts |
| Swiper.js | Carousels/sliders |

### Backend
| Technology | Purpose |
|---|---|
| Node.js + Express.js | REST API server |
| MongoDB + Mongoose | Database & ODM |
| JWT + Bcrypt | Auth & password hashing |

### Cloud & Services
| Service | Purpose |
|---|---|
| Cloudinary | Media/video storage |
| Razorpay | Payment processing |
| Nodemailer | Email notifications |

---

## System Architecture

```
Client (React + Redux)
        │
        ▼
REST API (Express.js)
        │
  ┌─────┼──────────┐
  ▼     ▼          ▼
MongoDB  Cloudinary  Razorpay
                     │
                     ▼
              Email Services
```

---

## Project Structure

```
StudyNotion/
│
├── src/                  # React Frontend
│   ├── components/       # Reusable UI components
│   ├── pages/            # Route-level page components
│   ├── services/         # API call functions
│   └── slices/           # Redux state slices
│
├── server/               # Express Backend
│   ├── controllers/      # Route logic
│   ├── models/           # Mongoose schemas
│   ├── routes/           # API route definitions
│   ├── middleware/       # Auth & validation middleware
│   └── config/           # DB, Cloudinary, mail configs
│
└── public/               # Static assets
```

---

## Getting Started

### Prerequisites

- Node.js v18+
- MongoDB (local or Atlas)
- Cloudinary account
- Razorpay account

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/studynotion.git
cd studynotion
```

**2. Install frontend dependencies**
```bash
npm install
```

**3. Install backend dependencies**
```bash
cd server
npm install
```

**4. Configure environment variables**

Create a `.env` file inside the `server/` directory (see [Environment Variables](#environment-variables) below).

**5. Start the development server**

From the root directory:
```bash
npm run dev
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:4000 |

---

## Environment Variables

Create `server/.env` with the following:

```env
PORT=4000

# Database
MONGODB_URL=your_mongodb_connection_string

# Authentication
JWT_SECRET=your_jwt_secret

# Email (Nodemailer)
MAIL_HOST=smtp.yourprovider.com
MAIL_USER=your_email@example.com
MAIL_PASS=your_email_password

# Cloudinary
CLOUD_NAME=your_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
FOLDER_NAME=studynotion

# Razorpay
RAZORPAY_KEY=your_razorpay_key_id
RAZORPAY_SECRET=your_razorpay_secret
```

---

## Core Modules

| Module | Features |
|---|---|
| **User Management** | Registration, Login, OTP Verification, Profile, Password Recovery |
| **Course Module** | Create, Update, Delete, Course Details, Catalog |
| **Learning Module** | Video Lectures, Progress Tracking, Enrolled Courses, Completion Tracking |
| **Review Module** | Ratings, Reviews, Average Rating Calculation |
| **Payment Module** | Order Creation, Payment Verification, Auto Enrollment |

---

## Future Improvements

- [ ] Live classes and webinars
- [ ] Course completion certificates
- [ ] Discussion forums per course
- [ ] AI-powered course recommendations
- [ ] Instructor verification workflow
- [ ] Advanced analytics dashboard
- [ ] Multi-language support

---

## Learning Outcomes

This project demonstrates practical implementation of:

- Full-Stack MERN Development
- REST API design and best practices
- JWT Authentication & Role-Based Authorization
- Payment Gateway Integration (Razorpay)
- Cloud Media Management (Cloudinary)
- State Management with Redux Toolkit
- Database Design with MongoDB & Mongoose
- Production-Ready Backend Architecture


---

*Built with ❤️ using the MERN Stack*
