# Customer REST API

A small Node.js, Express, and MongoDB REST API with customer routes mounted at `/api/customers`.

## Requirements

- Node.js and npm
- MongoDB running locally

## Run locally

1. Install dependencies with `npm install`.
2. Start MongoDB using the connection string noted below.
3. Run `node index.js`; the server listens on port `3000` by default. Set `PORT` to use another port.

The current MongoDB URI is `mongodb://localhost/customers`. `index.js` configures the app and `routes/` contains the API route definitions.
