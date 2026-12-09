# isi-pet-store

Billing and back-office software for a pet store, built as a university practice for *Integración de Sistemas de Información*. It manages **customers**, **products** and **bills**, and exposes the same data through three interfaces: REST, GraphQL and gRPC.

## What it does

- Create, list, update and delete customers and products.
- Create bills with several line items: the API validates every item, calculates the total and writes the bill in a single transaction, rolled back on error.
- Browse everything from a single-page web interface.

## Stack

| Part | Technology |
|---|---|
| REST API | Python, Flask |
| Database | SQLite |
| Frontend (`GUI/`) | HTML, CSS and vanilla JavaScript, no build step |
| GraphQL service | Flask and Ariadne (`backend/microservice-graphQL`) |
| gRPC service | grpcio and Protocol Buffers (`backend/microservice-grpc`) |
| CI | GitHub Actions: starts the API and runs `verify_api.sh` |

## Data model

```
customers ──< bills ──< bill_items >── products
```

## Running it

```bash
pip install -r requirements.txt
python setup_database.py        # create the schema
python populate_database.py     # optional: fake customers, products and bills
python app.py                   # REST API on http://127.0.0.1:5000/api/v1
```

Then open `GUI/index.html` in a browser. To smoke-test the API while it runs:

```bash
./verify_api.sh
```

The GraphQL service (port 5001) and the gRPC service (port 5002) each have their own `requirements.txt` and are started with `python app.py` and `python server.py` from their folders.

## Authors

Javier Fernández Alcázar
