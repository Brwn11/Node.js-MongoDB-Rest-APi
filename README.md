# Customer API

A Node.js REST API for creating, listing, updating, and deleting customer records. Express handles routing, Mongoose stores data in MongoDB, and Joi validates request bodies.

## Run locally

1. Start MongoDB locally. The app connects to `mongodb://localhost/customers`.
2. Run `npm ci`, then `node index.js` from the repo root.
3. The API listens on `http://localhost:3000` by default.

## Endpoints

| Method | Path | Action |
| --- | --- | --- |
| GET | /api/customers | List customers |
| GET | /api/customers/:id | Get a customer |
| POST | /api/customers | Create a customer |
| PUT | /api/customers/:id | Update a customer |
| DELETE | /api/customers/:id | Delete a customer |

Example POST body: `{"name":"Demo Customer","phone":"5550101234","isGold":false}`
