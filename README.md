# SmartSchoolLocator

A Node.js API to add schools and locate them by proximity. Built with Express and MySQL, tested with Postman.

## Status

**Working locally — not deployed by design.** This is a small learning API and is intentionally never deployed. Run it locally only. There is no live demo, no test suite, and no `start` script — run it with `node index.js`.

## Tech stack

- Node.js
- Express 5
- MySQL (`mysql` driver — see note below)
- dotenv, body-parser

> Note: the code currently uses the `mysql` driver. A swap to `mysql2` is pending Shruti's approval and has not been done yet.

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check — returns a welcome message |
| GET | `/students` | Returns a hardcoded sample student list |
| POST | `/addSchool` | Adds a school (`name`, `address`, `latitude`, `longitude`); returns 201 with the new school ID |
| GET | `/listSchools?latitude=…&longitude=…` | Returns all schools sorted by distance from the given coordinates (Haversine formula) |

## Setup

1. Create a MySQL database named `School_Management` with a `schools` table (`id`, `name`, `address`, `latitude`, `longitude`).
2. Update the database connection settings in `index.js` (host, user, password, database).
3. Install dependencies and start the server:

```bash
npm install
node index.js
```

The API runs on http://localhost:3000.

Example:

```bash
# Add a school
curl -X POST http://localhost:3000/addSchool \
  -H "Content-Type: application/json" \
  -d '{"name": "Example School", "address": "Kota, Rajasthan", "latitude": 25.2138, "longitude": 75.8648}'

# Find nearby schools
curl "http://localhost:3000/listSchools?latitude=25.2138&longitude=75.8648"
```

## Known limitations

- **Not deployed by design** — local use only.
- No test suite; verified manually with Postman.
- No `start` script in `package.json`.
- The `mysql` → `mysql2` driver swap is pending approval.
- `/students` returns hardcoded sample data, not database rows.

---

## Author

Built by **Shruti Yadav** — B.Tech ECE, IIIT Kota (Class of 2027). [GitHub](https://github.com/yadavshruti6) · [LinkedIn](https://www.linkedin.com/in/shruti-yadav-57108a2a3/)
