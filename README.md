# chat-back

Backend for a real-time chat application: a Node.js and Express API with Socket.IO for live messages, Sequelize for data access, Redis for caching, and JWT authentication.

## Stack

- **Node.js + Express** REST API with controllers, services, routes and a Joi validation layer
- **Sequelize** with migrations (`migrations/`, run through `sequelize-cli`)
- **Socket.IO** server (`socket-server.js`) for real-time messaging
- **Redis** client in `config/redis.js`
- **Auth** with `jsonwebtoken` and `bcrypt`
- **Logging** with Winston and daily-rotated log files
- **Uploads** through Multer
- **Docker** image in `Dockerfile`

## Getting started

```bash
npm install
# create a .env file with the database settings below
npm run migrate        # apply Sequelize migrations
npm run dev            # start the API with nodemon
npm run start-socket   # start the Socket.IO server, in a second terminal
```

The database connection is configured in `config/config.js` and reads:

```
DB_NAME=
DB_USER=
DB_PASS=
DB_HOST=
DB_PORT=
DB_DIALECT=postgres
```

## Layout

```
config/           database, redis, socket and logger setup
controllers/      request handlers
services/         business logic
models/           Sequelize models
migrations/       schema migrations
routes/           Express route definitions
validation/       Joi schemas
middleware/       request and auth middleware
socket-server.js  Socket.IO entry point
server.js         HTTP entry point
```

## Notes

There is no public deployment; it runs against a local database and a Redis instance.
