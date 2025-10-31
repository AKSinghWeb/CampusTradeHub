# Server

This is the server for the application. It is built with Node.js and Express.

## Getting Started

To get started, you will need to have Node.js and npm installed.

1.  Install the dependencies:

```bash
npm install
```

2.  Create a `.env` file in the root of the `server` directory and add the following environment variables:

```
MONGODB_URI=<your-mongodb-uri>
SECRET=<your-jwt-secret>
```

3.  Start the server:

```bash
npm start
```

The server will be running on port 3000.

## API Endpoints

The following are the available API endpoints:

*   `POST /api/login`: Login a user.
*   `POST /api/users`: Create a new user.
*   `GET /api/users`: Get all users.
*   `GET /api/users/:id`: Get a user by ID.
*   `PUT /api/users/:id`: Update a user by ID.
*   `DELETE /api/users/:id`: Delete a user by ID.
*   `GET /api/products`: Get all products.
*   `GET /api/products/:id`: Get a product by ID.
*   `POST /api/products`: Create a new product.
*   `PUT /api/products/:id`: Update a product by ID.
*   `DELETE /api/products/:id`: Delete a product by ID.
*   `GET /api/products/:id/offers`: Get all offers for a product.
*   `POST /api/products/:id/offers`: Create a new offer for a product.
*   `GET /api/reviews`: Get all reviews.
*   `POST /api/reviews`: Create a new review.
*   `GET /api/reports`: Get all reports.
*   `POST /api/reports`: Create a new report.
*   `GET /api/feedbacks`: Get all feedbacks.
*   `POST /api/feedbacks`: Create a new feedback.

### Admin Endpoints

*   `GET /api/admin/products`: Get all products.
*   `DELETE /api/admin/products/:id`: Delete a product by ID.
*   `GET /api/admin/stats`: Get statistics.
*   `GET /api/admin/users`: Get all users.
*   `DELETE /api/admin/users/:id`: Delete a user by ID.
*   `GET /api/admin/reports`: Get all reports.
*   `DELETE /api/admin/reports/:id`: Delete a report by ID.
*   `GET /api/admin/feedbacks`: Get all feedbacks.
*   `DELETE /api/admin/feedbacks/:id`: Delete a feedback by ID.
