# AGRI Market

A marketplace for farmers and buyers to find nearby trading partners, negotiate prices in real time and generate a PDF agreement for an order.

**Python · FastAPI · PostgreSQL · Redis · WebSockets · Docker · Nginx**

## From a listing to an agreement

1. **Find a match.** A farmer lists produce and a buyer posts a request. The [matching service](backend/app/routers/matching.py) filters by category and price, calculates distance using the Haversine formula and returns up to 20 results, nearest first.
2. **Discuss the order.** The [chat router](backend/app/routers/chat.py) connects participants through an order-specific WebSocket and provides message history over HTTP.
3. **Record the terms.** The [transaction routes](backend/app/routers/transactions.py) handle order status, payments and agreement signing. The [PDF service](backend/app/services/pdf_service.py) turns the order into a downloadable agreement.

The payment flow includes a demo path. Use test data and Razorpay test credentials only for local evaluation.

## Run locally

Install Git, Docker Compose and Make. In a POSIX shell, run the following commands.

```sh
git clone https://github.com/Praneet57/agri-market-Bharat.git
cd agri-market-Bharat
make setup
```

The [Makefile](Makefile) copies the example environment file if needed, builds the services and runs the seed script. If the database is still starting when seeding begins, check `docker compose ps` and run `make seed` once the API is ready.

[Open the app](http://localhost/) · [API documentation](http://localhost:18000/api/docs) · [Health check](http://localhost:18000/api/health)

The [Compose configuration](docker-compose.yml) maps port 18000 on the host to port 8000 in the API container. Nginx serves the web interface on port 80.

## Explore the API

| Action | Method and path |
| --- | --- |
| Match products to a buyer request | `GET /api/v1/match/products-for-demand/{demand_id}` |
| Find nearby farmers | `GET /api/v1/match/nearby-farmers` |
| Open an order conversation | `WS /api/v1/chat/ws/{order_id}` |
| Read message history | `GET /api/v1/chat/{order_id}/messages` |
| Generate the agreement | `POST /api/v1/agreements/{order_id}/generate` |
| Download the PDF | `GET /api/v1/agreements/{order_id}/download` |

See the [FastAPI entry point](backend/app/main.py) for the registered routers and the interactive API documentation for request fields and authentication.

## Development

| Command | Purpose |
| --- | --- |
| `make dev` | Build and start the services in the foreground. |
| `make logs` | Follow API logs. |
| `make test` | Run the backend test command inside the API container. |
| `make migrate` | Apply database migrations. |
| `make stop` | Stop the local stack. |

For payment testing, configure `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` in your local `backend/.env`. Keep credentials out of version control.
