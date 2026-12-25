# OpenShop RESTful API

My submission for Dicoding's beginner Python backend class. It's a small product catalog API built with Django REST Framework.

## What it does

| Method | Endpoint | What it does |
| --- | --- | --- |
| `GET` | `/products/` | List all products |
| `POST` | `/products/` | Add a product |
| `GET` | `/products/<id>/` | Get one product |
| `PUT` | `/products/<id>/` | Update a product |
| `DELETE` | `/products/<id>/` | Delete a product |

## Run it locally

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

`SECRET_KEY` and `DEBUG` are optional env vars. See `.env.example`.

## Tests

```bash
python manage.py test   # 24 tests
```

## Extras

- `Dockerfile` to build the app as a container
- GitHub Actions: `ci.yml` runs flake8, the tests, and a Docker build on every push. `deploy-gcp.yml` deploys to Google Cloud Run, but only when triggered by hand. The Cloud Run service isn't kept running, so there's no live URL.

## Not covered

- It uses SQLite, not a real database server
- There's no auth, so anyone can create or delete products
