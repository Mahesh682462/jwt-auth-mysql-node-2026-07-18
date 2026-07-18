# JWT Auth Demo with Node.js and MySQL

This project provides a minimal Node.js Express API that demonstrates user registration, login, and JWT (JSON Web Token) based authentication with a MySQL database.

## Features

- User registration with password hashing (bcrypt).
- User login and JWT generation.
- Protected API endpoint requiring a valid JWT.
- Simple HTML frontend to interact with the API.

## Setup and Run

1.  **Prerequisites**: Ensure Node.js, npm, and MySQL are installed.

2.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd <repository-folder>
    ```

3.  **Install dependencies**:
    ```bash
    npm install express mysql2 jsonwebtoken bcryptjs
    ```

4.  **Set up MySQL Database**:
    -   Create a database (e.g., `jwt_auth_db`).
    -   Execute the `database.sql` script to create the `users` table:
        ```sql
        -- Example command line for MySQL (adjust credentials)
        mysql -u root -p < database.sql
        ```
    -   **Important**: Update the `mysql` connection details (host, user, password, database) in `server.js` to match your MySQL setup.

5.  **Run the server**:
    ```bash
    node server.js
    ```
    The server will start on `http://localhost:3000`.

6.  **Access the Frontend**: Open your web browser and navigate to `http://localhost:3000`.
    Use the forms to register a new user, log in, and then access the protected route using the received token.

## API Endpoints

-   `POST /api/register`: Register a new user (`username`, `password`).
-   `POST /api/login`: Log in a user, returns a JWT (`username`, `password`).
-   `GET /api/protected`: Protected route, requires `Authorization: Bearer <token>` header.