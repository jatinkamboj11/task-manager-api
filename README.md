# Task Manager API

A JWT-authenticated REST API for managing personal tasks, built with **FastAPI**, **SQLAlchemy**, and **MySQL**.

## Features
- User registration & login with hashed passwords (bcrypt)
- JWT-based authentication (access tokens)
- Full CRUD on tasks: create, list (with status filter), get, update, delete
- Tasks are scoped per user — you can only see/edit/delete your own tasks
- Auto-generated interactive API docs at `/docs` (Swagger UI)

## Project Structure
```
task_manager_api/
├── app/
│   ├── main.py            # FastAPI app entrypoint, includes routers
│   ├── database.py         # SQLAlchemy engine/session config
│   ├── models.py            # User & Task ORM models
│   ├── schemas.py          # Pydantic request/response schemas
│   ├── auth.py               # Password hashing + JWT creation/verification
│   └── routers/
│       ├── auth_routes.py   # /auth/register, /auth/login
│       └── task_routes.py   # /tasks CRUD
├── requirements.txt
└── README.md
```

## Setup

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure the database

**Option A — MySQL (for the real project / demo to recruiters):**
Create a database first:
```sql
CREATE DATABASE task_manager;
```
Then set the connection string before running:
```bash
export DATABASE_URL="mysql+pymysql://root:yourpassword@localhost:3306/task_manager"
```

**Option B — SQLite (zero setup, good for quick local testing):**
Do nothing — if `DATABASE_URL` isn't set, it automatically falls back to a local
`task_manager.db` SQLite file. Tables are created automatically on first run.

### 3. Run the server
```bash
uvicorn app.main:app --reload
```
Visit **http://127.0.0.1:8000/docs** for interactive Swagger docs where you can
test every endpoint directly from the browser.

## Example Usage (curl)

```bash
# Register
curl -X POST http://127.0.0.1:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"jatin","email":"jatin@example.com","password":"secret123"}'

# Login (returns a JWT access token)
curl -X POST http://127.0.0.1:8000/auth/login \
  -d "username=jatin&password=secret123"

# Create a task (use the token from login)
curl -X POST http://127.0.0.1:8000/tasks/ \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"Finish LRU cache","status":"pending"}'

# List tasks
curl http://127.0.0.1:8000/tasks/ -H "Authorization: Bearer <TOKEN>"
```

## Design Notes / Interview Talking Points

- **Password security:** passwords are never stored in plaintext — bcrypt hashing via `passlib`.
- **Auth flow:** stateless JWT tokens (`python-jose`) — no server-side session storage, scales horizontally.
- **Ownership isolation:** every task query filters by `owner_id`, so users can never read/edit another user's data even if they guess a task ID.
- **Schema design:** one-to-many relationship between `User` and `Task` via a foreign key (`owner_id`), with `cascade="all, delete-orphan"` so deleting a user cleans up their tasks.
- **Validation:** Pydantic schemas validate all input/output — e.g. rejects malformed emails, enforces the `TaskStatus` enum (`pending` / `in_progress` / `completed`).
- **DB portability:** SQLAlchemy abstracts the DB layer — same code runs on MySQL (production) or SQLite (dev/testing) by just changing `DATABASE_URL`.
- **Trade-off to mention if asked:** tables are created via `Base.metadata.create_all()` for simplicity; a production system would use Alembic migrations to version schema changes safely.

## Possible Extensions (if asked "what would you add next?")
- Pagination on `GET /tasks/`
- Refresh tokens / token expiry handling
- Role-based access (admin vs regular user)
- Dockerfile + docker-compose for one-command setup
