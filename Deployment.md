# Deployment

## Static preview on GitHub Pages

[`.github/workflows/deploy.yml`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.github/workflows/deploy.yml), "Deploy to GitHub Pages":

| Trigger | What it does |
| --- | --- |
| push to `main` | Node 20, `npm ci --legacy-peer-deps` and `npm run build` in `frontend/` with `REACT_APP_USE_MOCK_DATA=true`, then publishes `frontend/build` to the `gh-pages` branch with `peaceiris/actions-gh-pages` |

The custom domain comes from `frontend/public/CNAME` (`project.dawidolko.pl`; the root `CNAME` holds the same name). `package.json` sets `"homepage": "https://project.dawidolko.pl"`. [`CNAME.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/CNAME.md) explains how to drop the custom domain and use the default GitHub Pages address instead.

Only the frontend is published. The backend and database are not deployed anywhere; the preview runs on mock data.

## Full stack

The full application runs locally with Docker Compose (`.tools/docker/docker-compose.yml`) or the start scripts. The compose file runs Django's development server (`runserver 0.0.0.0:8000`) and the React dev server (`npm start`); there is no production server setup in the repository.

## Environment variables

Backend (`backend/.env.example`, read by `django-environ` in `core/settings.py`):

| Name | Purpose |
| --- | --- |
| `SECRET_KEY` | Django secret key |
| `DEBUG` | Debug mode (defaults to on) |
| `ALLOWED_HOSTS` | Comma-separated host names |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | PostgreSQL connection (`DB_HOST` is `db` in Docker, `localhost` otherwise) |

Frontend (`frontend/.env.example` and `src/config/config.js`):

| Name | Purpose |
| --- | --- |
| `REACT_APP_API_URL` | API base URL (default `http://localhost:8000`) |
| `REACT_APP_USE_MOCK_DATA` | `true` makes the app use `utils/mockData.js` instead of the API |
| `GENERATE_SOURCEMAP`, `SKIP_PREFLIGHT_CHECK`, `SASS_SILENCE_DEPRECATIONS`, `SASS_OPTIONS` | Build options for Create React App and Sass |

Docker Compose also sets `CHOKIDAR_USEPOLLING=true` for the frontend so file changes are picked up inside the container. The workflow uses only `secrets.GITHUB_TOKEN`.
