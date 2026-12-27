# Airport Service API

REST API for managing an airport: routes, aircraft, crews, flights and ticket orders.

## Features

- Airports, routes, airplane types, airplanes, crews and flights
- Ticket orders with several seats, created in one transaction
- Seat checks against the aircraft layout, plus a database constraint so a seat can't be sold twice
- Number of free seats for each flight
- Filters for airports, routes and flights
- Airplane photo upload
- JWT authentication: users can browse and order tickets, only staff can manage data
- Rate limits, pagination of orders, Swagger and ReDoc documentation

## Tech stack

Python 3.12 · Django 6 · Django REST Framework · PostgreSQL 16 · Simple JWT · drf-spectacular · Docker Compose

## Run with Docker

```bash
git clone https://github.com/AdekWhat1/Mate-Airport-service.git
cd Mate-Airport-service
docker compose up --build
```

Development settings are already in `docker-compose.yml`, and migrations run on start. In a second terminal, load sample data and create an admin:

```bash
docker compose exec app python manage.py populate_db
docker compose exec app python manage.py createsuperuser
```

| Page | URL |
| --- | --- |
| Swagger | http://localhost:8000/api/doc/swagger/ |
| ReDoc | http://localhost:8000/api/doc/redoc/ |
| Admin | http://localhost:8000/admin/ |

## API

All endpoints are under `/api/v1/`.

| Endpoint | Description |
| --- | --- |
| `user/register/`, `user/me/` | Registration and profile |
| `user/token/`, `user/token/refresh/`, `user/token/verify/` | JWT tokens |
| `airport/airports/`, `airport/routes/` | Airports and routes |
| `airport/airplane-types/`, `airport/airplanes/`, `airport/crews/` | Fleet and crews |
| `airport/flights/` | Flights and free seats |
| `airport/orders/` | Your ticket orders |

Send the access token in the header: `Authorization: Bearer <token>`.

## Tests

```bash
docker compose exec app python manage.py test
```
