## Prerequisites

- Java 21
- Maven
- MySQL 8 (database named `roamroute`)

## Installation

```bash
git clone <this-repo>
cd idata2306-group-11/backend
cp .env.example .env
```

Edit `.env` and fill in your values:

| Variable | Purpose |
|----------|---------|
| `DB_PASSWORD` | MySQL password |
| `APP_JWT_SECRET` | Secret key for signing JWT tokens |
| `APP_JWT_EXPIRATION_MS` | Token lifetime in ms (default: 86400000 = 24h) |

## Database Setup

Create the database and run the seed file:

```sql
CREATE DATABASE roamroute;
```

```bash
mysql -u root -p roamroute < database.sql
```

## Running

```bash
./mvnw spring-boot:run
```

The API starts at `http://localhost:8080`. All endpoints are under `/api/*`.

## API Docs (Swagger)

Once running, visit `http://localhost:8080/swagger-ui.html` for the full interactive API documentation.
