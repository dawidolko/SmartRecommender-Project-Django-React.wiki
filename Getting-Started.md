# Getting Started

There are three ways to run the full application. All of them need PostgreSQL; the Docker path brings its own.

## Prerequisites

- **Docker path**: Docker Desktop with hardware virtualisation enabled (see [`.tools/MANUAL_INSTRUCTIONS_DOCKER.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.tools/MANUAL_INSTRUCTIONS_DOCKER.md)). Images: `python:3.12-slim`, `node:20`, `postgres:16`.
- **Manual path**: Python 3, Node.js (the deploy workflow uses Node 20), a local PostgreSQL 16.

## Clone

```bash
git clone https://github.com/dawidolko/SmartRecommender-Project-Django-React.git
cd SmartRecommender-Project-Django-React
```

## Option 1: Docker Compose

```bash
docker compose -f .tools/docker/docker-compose.yml up --build      # foreground
docker compose -f .tools/docker/docker-compose.yml up -d --build   # background
docker compose -f .tools/docker/docker-compose.yml logs -f
docker compose -f .tools/docker/docker-compose.yml down
```

On the first start the backend waits for PostgreSQL, runs `makemigrations` and `migrate`, creates the `recommendation_cache_table` cache table, runs `python manage.py seed` and `check_media.py`, then writes `/app/.db_initialized` so later starts skip the setup.

- Frontend: http://localhost:3000
- Backend: http://localhost:8000
- PostgreSQL: port 5432

```bash
docker exec -it SmartRecommender-Django-BACKEND bash
docker exec -it SmartRecommender-PostgreSQL-DB psql -U postgres -d product_recommendation
```

## Option 2: start scripts

```bash
# backend
cd backend
./start.sh        # Windows: start.bat

# frontend, in a second terminal
cd frontend
./start.sh        # Windows: start.bat
```

Read the [[FAQ]] first: `backend/start.sh` drops and recreates the `product_recommendation` database.

## Option 3: manual

Backend:

```bash
cd backend
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
# also install the packages listed in the FAQ that requirements.txt does not cover
cp .env.example .env                # then set the DB_* values
python manage.py migrate
python manage.py createcachetable recommendation_cache_table
python manage.py seed
python manage.py runserver
```

Frontend:

```bash
cd frontend
npm install
npm start           # craco start, http://localhost:3000
```

## Other frontend scripts

```bash
npm run build       # craco build
npm test            # craco test
npm run deploy      # gh-pages -d build (predeploy runs the build)
```

## Tests

`backend/test_fuzzy_logic.py` is a standalone script that sets up Django and exercises the fuzzy membership functions, the fuzzy user profile and the inference step. `backend/home/tests.py` holds no real tests.
