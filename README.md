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
- A GitHub Actions workflow that runs flake8 and the tests, then deploys to Google Cloud Run. The Cloud Run service isn't kept running, so there's no live URL.

## Not covered

- It uses SQLite, not a real database server
- There's no auth, so anyone can create or delete products
