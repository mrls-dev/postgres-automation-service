# postgres-automation-service
Production-ready FastAPI service to automate PostgresSQL operations (schema management, data workflows, and admin tasks) using reusable custom libraries.

## Quick Start

```bash
# 1) Install dependencies
uv sync --dev

# 2) Run tests
uv run pytest -q

# 3) Run lint checks
uv run ruff check app tests

# 4) Start API
uv run uvicorn app.main:app --reload

```

## First Day Setup (Copy/Paste)

```bash
# 1) Install deps and verify app
uv sync --dev
uv run ruff check app tests
uv run pytest -q
```

## Highlights

- User registration and login (OAuth2 password flow)
- CRUD for posts
- Vote and unvote posts
- Protected routes with bearer JWT tokens

## Tech Stack

- Python 3.12
- FastAPI
- SQLAlchemy
- PostgreSQL via psycopg
- Pydantic v2
- python-jose for JWT
- passlib + bcrypt for password hashing
- uv for dependency and environment management
- pytest + Ruff

## Repository Layout

```text
.
├── app/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── oauth2.py
│   ├── schemas.py
│   ├── utils.py
│   └── routers/
├── tests/
├── lambda/
├── pyproject.toml
├── Makefile
└── pytest.ini
```

## Python Project Setup

Project metadata now lives at the repository root in `pyproject.toml`.

Lockfile policy:

- Use only the repository root `uv.lock`
- Run `uv` commands from the repository root
- Do not create or commit `app/uv.lock`

Install dependencies:

```bash
uv sync --dev
```

Run quality checks:

```bash
uv run ruff check app tests
uv run pytest -q
```

Useful shortcuts:

```bash
make install
make lint
make test
make ci
```

## Run API Locally

Run from repository root:

```bash
uv run uvicorn app.main:app --reload
```

Docs:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## Environment Variables

Create `.env` in repository root:

```env
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_PASSWORD=your_password
DATABASE_NAME=your_db_name
DATABASE_USERNAME=your_db_user
SECRET_KEY=your_random_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## API Summary

Public:

- `GET /`
- `POST /users/`
- `GET /users/{id}`
- `POST /login`

Protected:

- `GET /posts/`
- `GET /posts/{id}`
- `POST /posts/`
- `PUT /posts/{id}`
- `DELETE /posts/{id}`
- `POST /vote/`

Vote direction values:

- `1` = add vote
- `0` = remove vote

## Troubleshooting

Relative import error:

- Cause: running module from inside `app/`
- Fix: run from repo root using `uv run uvicorn app.main:app --reload`
