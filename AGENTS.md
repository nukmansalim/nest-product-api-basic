# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a NestJS REST API (`nest-api`) with MongoDB (Mongoose), JWT authentication, and CRUD endpoints for Users and Products. Single service, no frontend.

### Prerequisites

- **MongoDB** must be running on `localhost:27017` before starting the app. Start it with:
  ```
  mongod --dbpath /data/db --bind_ip 127.0.0.1 --port 27017
  ```
- **`src/constants.ts`** is gitignored and must exist for the app to compile. It exports the JWT secret:
  ```ts
  export const jwtConstants = {
    secret: 'nest-api-dev-secret-key-do-not-use-in-production',
  };
  ```

### Common commands

See `package.json` scripts. Key ones:
- `npm run start:dev` — dev mode with watch (port 3000)
- `npm run build` — production build
- `npm run lint` — ESLint (has warnings but zero errors)
- `npm test` — unit tests (currently fail due to missing mocks in spec files — this is a pre-existing issue, not an environment problem)
- `npm run test:e2e` — end-to-end tests (requires running MongoDB)

### API endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/user` | No | Create user (body: name, email, password) |
| GET | `/user` | No | List all users |
| POST | `/auth/login` | No | Login, returns JWT (body: email, password) |
| POST | `/product` | JWT | Create product (body: title, price, description) |
| GET | `/product` | No | List all products |

### Gotchas

- The MongoDB connection string is hardcoded in `src/app.module.ts` as `mongodb://localhost:27017/nest-api-basic`. There is no `.env` file.
- Unit tests (`npm test`) fail because the NestJS spec files use boilerplate `TestingModule` setup without providing required Mongoose model mocks. This is a pre-existing codebase issue.
- The `src/constants.ts` file will not be in git (it's in `.gitignore`). Future agents must recreate it if it doesn't exist.
