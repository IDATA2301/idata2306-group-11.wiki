Base URL: `http://localhost:8080`

All endpoints are prefixed with `/api`.

## Auth

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | Public | Register a new user, returns JWT |
| POST | `/api/auth/login` | Public | Login, returns JWT |
| POST | `/api/auth/forgot-password` | Public | Send password reset email |
| POST | `/api/auth/reset-password` | Public | Reset password using token |
| PUT | `/api/auth/profile/{id}/username` | User | Update username |

## Trips

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/trips/home` | Public | Featured trips for home page |
| GET | `/api/trips/search` | Public | Search trips (`?q=`, `?minPrice=`, `?maxPrice=`, `?destinationId=`) |
| GET | `/api/trips/{id}` | Public | Full trip details |

## Destinations

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/destinations` | Public | List all destinations |

## Orders

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/orders` | User | Place a new booking |
| GET | `/api/orders` | User | List own orders |
| GET | `/api/orders/{id}` | User/Admin | Get order details |

## Favorites

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/favorites?tripId=` | User | Add trip to favorites |
| GET | `/api/favorites/trips` | User | List favorited trips |
| DELETE | `/api/favorites/{tripId}` | User | Remove favorite |

## Contact

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/contact` | Public | Submit contact form |
| GET | `/api/contact` | Admin | List all contact messages |
| DELETE | `/api/contact/{id}` | Admin | Delete contact message |

## Admin — Users

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/admin/users` | Admin | List all users |
| GET | `/api/admin/users/{id}` | Admin | Get user details |
| GET | `/api/admin/users/{id}/orders` | Admin | List user's orders |
| PUT | `/api/admin/users/{id}/role` | Admin | Change user role |
| DELETE | `/api/admin/users/{id}` | Admin | Delete user |

## Admin — Trips, Destinations, Flights, Accommodations

Full CRUD available under:

- `/api/admin/trips`
- `/api/admin/destinations`
- `/api/admin/flights`
- `/api/admin/accommodations`
- `/api/admin/trip-options`
- `/api/admin/upload` (image upload)
