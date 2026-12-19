# Node Hotels – Backend API

A backend learning project built with **Node.js, Express.js, and MongoDB** to understand REST API development, database operations, and user authentication using JSON Web Tokens (JWT).

The project includes hotel staff management and menu item management APIs, along with user registration, login, and protected routes.

## Features

- **User Authentication:** User registration and login.
- **JWT Authorization:** Token generation and verification using middleware.
- **Password Security:** Password hashing and comparison using bcrypt.
- **Staff Management:** Create, retrieve, update, delete, and filter hotel staff.
- **Menu Management:** CRUD operations for menu items.
- **Data Validation:** Mongoose schemas and model-level validation.
- **Protected Routes:** Restrict access to selected endpoints using JWT authentication.

## Tech Stack

- **Runtime:** Node.js
- **Backend:** Express.js
- **Database:** MongoDB
- **ODM:** Mongoose
- **Authentication:** JSON Web Token (JWT), Passport.js
- **Password Hashing:** bcrypt
- **Other Tools:** dotenv, body-parser

## Project Structure

```text
node_hotels/
│
├── models/
│   ├── Person.js
│   └── MenuItem.js
│
├── routes/
│   ├── personRoutes.js
│   └── MenuItemRoutes.js
│
├── auth.js
├── db.js
├── jwt.js
├── server.js
├── package.json
└── .env
```

## API Endpoints

### Authentication & Staff APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/person/signup` | Register a user |
| POST | `/person/login` | Login and generate JWT |
| GET | `/person/profile` | Get authenticated user's profile |
| GET | `/person/` | Retrieve all staff |
| GET | `/person/:workType` | Filter staff by work type |
| PUT | `/person/:id` | Update staff details |
| DELETE | `/person/:id` | Delete a staff member |

### Menu APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/menu/` | Add a menu item |
| GET | `/menu/` | Retrieve all menu items |
| GET | `/menu/:tasteType` | Filter by taste |
| PUT | `/menu/:id` | Update a menu item |
| DELETE | `/menu/:id` | Delete a menu item |

## Authentication Flow

1. A user registers with their details.
2. Passwords are hashed using bcrypt before being stored.
3. During login, the submitted password is compared with the stored hash.
4. A JWT is generated after successful authentication.
5. The client sends the token in the Authorization header.
6. JWT middleware verifies the token before allowing access to protected routes.

**Authorization Header:**

```text
Authorization: Bearer <your_jwt_token>
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Aftab-0480/node_hotels.git
```

### 2. Navigate to the project directory

```bash
cd node_hotels
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```env
PORT=3003
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 5. Start the server

```bash
node server.js
```

The server will run on the configured port (default: `3003`).

## Learning Outcomes

Through this project, I explored:

- Building RESTful APIs using Express.js.
- Connecting MongoDB with Node.js using Mongoose.
- Implementing CRUD operations.
- Understanding authentication and authorization.
- Generating and verifying JWT tokens.
- Securing passwords with bcrypt.
- Working with middleware and modular route structures.

---

**Note:** This project was developed for learning and practicing backend development concepts.
