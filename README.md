# LAB AUTH JOINS

## Project Overview

This project is a simple RESTful API for user authentication and profile management. It is built with **Node.js**, **Express**, **MySQL**, and **JWT**. The API allows you to register, log in, log out (with token revocation), and retrieve user profiles.

---

## How to Setup

### 1. Clone the repository

```sh
git clone <https://github.com/antoneeeeems/lab_auth_api.git>
cd lab_auth_api
```

### 2. Install dependencies

```sh
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory with the following variables:

```env
SERVER_PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASS=yourpassword
DB_NAME=lab_auth

JWT_SECRET=your_jwt_secret
JWT_EXPIRES=1h
```

### 4. Set up the MySQL database

- Create a database and tables (`users`, `revoked_tokens`).
- Example schema:

```sql
CREATE TABLE users (
	id INT AUTO_INCREMENT PRIMARY KEY,
	email VARCHAR(255) UNIQUE NOT NULL,
	password_hash VARCHAR(255) NOT NULL,
	full_name VARCHAR(255),
	role VARCHAR(50) DEFAULT 'student'
);

CREATE TABLE revoked_tokens (
	jti VARCHAR(64) PRIMARY KEY,
	expires_at DATETIME
);
```

Update `.env` with your database credentials if needed.

### 5. Start the server

```sh
npm run dev
```
or
```sh
npm start
```

---

## How to Run

- The server will run on `http://localhost:3000` by default.
- Use tools like [Postman](https://www.postman.com/) to interact with the API.

---

## Postman Dev Environment Setup

Before using the API, set up a Postman environment:

1. Open Postman and go to the **Environments** tab.
2. Click **Add** to create a new environment (e.g., `dev`).
3. Add variables:
	 - **Variable:** `baseUrl`
		 - **Initial Value:** `http://localhost:3000/api`
		 - **Current Value:** `http://localhost:3000/api`
	 - **(Optional) Variable:** `token`
		 - Use this variable to store your JWT after login. You can reference it in the Authorization header as `Bearer {{token}}` for authenticated requests.
4. Save the environment and select it before making API requests.

You can now use `{{baseUrl}}` in your requests (e.g., `{{baseUrl}}/auth/signup`) and `{{token}}` for the JWT in Authorization header.

---

## API Endpoints

### Health Check

`GET /api/health`

Returns API and DB status.

---


### Auth

- **Register**  
	`POST {{baseUrl}}/auth/signup`  
	Register a new user.
  
	**Body:**
	```json
	{
		"email": "user1@example.com",
		"password": "Pass@1234",
		"full_name": "User One",
		"role": "student"
	}
	```

- **Login**  
	`POST {{baseUrl}}/auth/login`  
	Login and receive JWT.
  
	**Body:**
	```json
	{
		"email": "user1@example.com",
		"password": "Pass@1234"
	}
	```

- **Logout**  
	`POST {{baseUrl}}/auth/logout`  
	Logout and revoke token.
  
	**Authorization:**
	```
	Authorization Type: Bearer Token
    Token: {{token}}
	```

- **Get Profile**  
	`GET {{baseUrl}}/profile`  
	Get current user profile (protected).
  
	**Authorization:**
	```
	Authorization Type: Bearer Token
    Token: {{token}}
	```

---

## SQL JOIN Types Explained

This project demonstrates different types of SQL JOINs:

### INNER JOIN

Returns only rows where there is a match in both tables being joined. If a user doesn't have roles or a role doesn't have users, they won't appear in the result.

### LEFT JOIN (LEFT OUTER JOIN)

Returns all rows from the left table, and matched rows from the right table. If no match exists, NULL values are returned for the right table columns.

### RIGHT JOIN (RIGHT OUTER JOIN)

Returns all rows from the right table, and matched rows from the left table. If no match exists, NULL values are returned for the left table columns.

### FULL OUTER JOIN (UNION approach)

Returns all rows when there is a match in either table. Since MySQL doesn't support FULL OUTER JOIN directly, we use UNION of LEFT and RIGHT joins to achieve the same result.

### CROSS JOIN

Returns the Cartesian product of both tables - every row from the first table is combined with every row from the second table. Use with caution as it can produce very large result sets.

### SELF JOIN

Joins a table with itself using table aliases. Useful for hierarchical data or relationships within the same table (like referrals between users).

---

## Reports API Endpoints

All report endpoints require authentication (Bearer token). Use `{{baseUrl}}/reports/` prefix:

### User and Role Reports

- **Users with Roles**  
  `GET {{baseUrl}}/reports/users-with-roles`  
  Returns users and their assigned roles using INNER JOIN. Only shows users who have roles assigned.

- **Users with Profiles**  
  `GET {{baseUrl}}/reports/users-with-profiles`  
  Returns all users and their profile information using LEFT JOIN. Shows all users, even those without profiles (NULL values for missing profiles).

- **Roles Right Join**  
  `GET {{baseUrl}}/reports/roles-right-join`  
  Returns all roles and associated users using RIGHT JOIN. Shows all roles, even those not assigned to any users.

- **Profiles Full Outer**  
  `GET {{baseUrl}}/reports/profiles-full-outer`  
  Returns all users and profiles using FULL OUTER JOIN (UNION approach). Shows all users and all profiles, regardless of whether they're linked.

- **User Role Combinations**  
  `GET {{baseUrl}}/reports/user-role-combos`  
  Returns all possible user-role combinations using CROSS JOIN. Shows every user paired with every available role (Cartesian product).

### Relationship Reports

- **Referrals**  
  `GET {{baseUrl}}/reports/referrals`  
  Returns user referral relationships using SELF JOIN. Shows which users referred other users with referrer and referred user details.

- **Latest Login**  
  `GET {{baseUrl}}/reports/latest-login`  
  Returns the most recent login information for each user using subquery with window functions. Shows users with their latest login IP and timestamp.

**Authorization for all endpoints:**

```text
Authorization Type: Bearer Token
Token: {{token}}
```


