# Task Manager - Full Stack Application

A scalable REST API with JWT Authentication, Role-Based Access Control, and a React frontend.

## Tech Stack

- **Backend:** Node.js, Express.js, MongoDB (Mongoose)
- **Frontend:** React.js, React Router, Axios
- **Auth:** JWT (JSON Web Tokens), bcryptjs
- **Docs:** Swagger (OpenAPI 3.0)
- **Security:** Helmet, express-rate-limit, express-mongo-sanitize, input validation

## Project Structure

```
├── backend/
│   ├── src/
│   │   ├── config/        # DB connection, Swagger config
│   │   ├── controllers/   # Route handlers
│   │   ├── middleware/     # Auth, error handling, validation
│   │   ├── models/        # Mongoose schemas (User, Task)
│   │   ├── routes/        # API route definitions
│   │   ├── validators/    # Input validation rules
│   │   └── server.js      # App entry point
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/    # Navbar
│   │   ├── context/       # AuthContext (global auth state)
│   │   ├── pages/         # Login, Register, Dashboard, AdminPanel
│   │   ├── services/      # Axios API client
│   │   ├── App.js
│   │   └── App.css
│   └── package.json
└── README.md
```

## Setup & Run

### Prerequisites
- Node.js (v18+)
- MongoDB (local or Atlas)

### Backend

```bash
cd backend
npm install
cp .env.example .env   # Edit .env with your MongoDB URI and JWT secret
npm run dev             # Starts on http://localhost:5000
```

### Frontend

```bash
cd frontend
npm install
npm start               # Starts on http://localhost:3000
```

### API Documentation

Once the backend is running, visit: **http://localhost:5000/api-docs**

## API Endpoints

### Auth (`/api/v1/auth`)
| Method | Endpoint    | Description           | Auth Required |
|--------|-------------|-----------------------|---------------|
| POST   | /register   | Register new user     | No            |
| POST   | /login      | Login & get JWT token | No            |
| GET    | /me         | Get current user      | Yes           |

### Tasks (`/api/v1/tasks`)
| Method | Endpoint | Description                           | Auth Required |
|--------|----------|---------------------------------------|---------------|
| GET    | /        | Get tasks (own for user, all for admin) | Yes         |
| POST   | /        | Create a task                         | Yes           |
| GET    | /:id     | Get single task                       | Yes           |
| PUT    | /:id     | Update a task                         | Yes (owner/admin) |
| DELETE | /:id     | Delete a task                         | Yes (owner/admin) |

**Query params:** `status`, `priority`, `page`, `limit`, `sort`

### Admin (`/api/v1/admin`) — Admin role required
| Method | Endpoint        | Description       |
|--------|-----------------|-------------------|
| GET    | /users          | Get all users     |
| PUT    | /users/:id/role | Update user role  |
| DELETE | /users/:id      | Delete user       |

## Database Schema

### User
| Field     | Type   | Details                    |
|-----------|--------|----------------------------|
| name      | String | Required, max 50 chars     |
| email     | String | Required, unique           |
| password  | String | Required, min 6, hashed    |
| role      | String | "user" (default) or "admin"|

### Task
| Field       | Type     | Details                                     |
|-------------|----------|---------------------------------------------|
| title       | String   | Required, max 100 chars                     |
| description | String   | Optional, max 500 chars                     |
| status      | String   | pending / in-progress / completed           |
| priority    | String   | low / medium / high                         |
| user        | ObjectId | Reference to User (indexed)                 |

## Security Features

- **Password Hashing:** bcrypt with 12 salt rounds
- **JWT Authentication:** Token-based auth with configurable expiry
- **Role-Based Access:** Middleware restricts admin routes
- **Rate Limiting:** 100 requests per 15 minutes per IP
- **Input Sanitization:** express-mongo-sanitize prevents NoSQL injection
- **Helmet:** Sets secure HTTP headers
- **Input Validation:** express-validator on all endpoints
- **CORS:** Configured for cross-origin requests

## Scalability Notes

This application is designed with scalability in mind:

1. **Modular Architecture:** Controllers, routes, models, and middleware are separated, making it easy to add new modules (e.g., projects, teams) without modifying existing code.

2. **API Versioning:** Routes are prefixed with `/api/v1/`, allowing introduction of v2 endpoints without breaking existing clients.

3. **Database Indexing:** Compound indexes on frequently queried fields (e.g., `user + status` on tasks) for efficient queries at scale.

4. **Pagination:** All list endpoints support pagination to handle large datasets without performance degradation.

5. **Stateless Authentication:** JWT tokens keep the server stateless, enabling horizontal scaling behind a load balancer.

6. **Separation of Concerns:** Clean separation makes it straightforward to:
   - Extract services into microservices (e.g., auth service, task service)
   - Add a caching layer (Redis) in front of database queries
   - Deploy behind a reverse proxy (Nginx) with load balancing
   - Add message queues (RabbitMQ/Kafka) for async task processing

7. **Environment Configuration:** All config is externalized via `.env`, supporting different environments (dev, staging, production) without code changes.
