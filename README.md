# CampusTradeHub

CampusTradeHub is a full-stack web application that allows students to buy and sell products within their campus.

## Getting Started

To get started, you will need to have Node.js and npm installed.

1.  Clone the repository:

```bash
git clone https://github.com/your-username/campustradehub.git
```

2.  Install the dependencies for the server:

```bash
cd server
npm install
```

3.  Install the dependencies for the client:

```bash
cd ../client
npm install
```

4.  Create a `.env` file in the root of the `server` directory and add the following environment variables:

```
MONGODB_URI=<your-mongodb-uri>
SECRET=<your-jwt-secret>
```

5.  Start the server:

```bash
cd ../server
npm start
```

6.  Start the client:

```bash
cd ../client
npm run dev
```

The client will be running on port 5173 and the server will be running on port 3000.

## Project Structure

The project is structured as follows:

*   `client`: Contains the frontend of the application.
*   `server`: Contains the backend of the application.

For more information, please see the `README.md` files in the `client` and `server` directories.
