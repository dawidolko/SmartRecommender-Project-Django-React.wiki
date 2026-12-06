# FAQ

**Why do cart, login and recommendations not work on project.dawidolko.pl?**
The site is a static build of the frontend. `src/config/config.js` switches to mock data on any HTTPS host that is not localhost, and on `github.io` or `project.dawidolko.pl`. Run the full stack locally for the real features.

**`backend/start.sh` deleted my data.**
It runs `DROP DATABASE IF EXISTS product_recommendation` and creates it again before migrating and seeding. Use it only for a fresh setup.

**`pip install -r requirements.txt` worked but the server fails on an import.**
`requirements.txt` lists only Django, DRF, CORS headers, `django-environ`, `psycopg2-binary` and a few utilities. The code also imports `djangorestframework-simplejwt`, NumPy, scikit-learn and TextBlob. The Dockerfile and `start.sh` install them separately (`djangorestframework-simplejwt Pillow colorama textblob tqdm pandas numpy scikit-learn matplotlib seaborn nltk`, then `python -m textblob.download_corpora`). Install the same set for the manual path.

**The README says Django 5.1 and React Router 6. Which versions are used?**
`requirements.txt` pins Django 5.2.18 and DRF 3.18.2; `frontend/package.json` has `react-router-dom` ^7.18.3. Go by the package files.

**Docker skips migrations and seeding after I changed models.**
The backend entrypoint runs setup only when `/app/.db_initialized` is missing. Because `backend/` is mounted into the container, the file sits in your `backend/` folder. Delete it (and the `postgres_data` volume for a clean database) to run the setup again.

**The frontend cannot reach the API (CORS error).**
`CORS_ALLOWED_ORIGINS` in `core/settings.py` allows only `http://localhost:3000` and `http://127.0.0.1:3000`. Serve the frontend on port 3000 or add your origin.

**Recommendations error with a missing cache table.**
Results are cached in the database table `recommendation_cache_table`. Run `python manage.py createcachetable recommendation_cache_table` (Docker and `start.sh` do it for you).

**`npm ci` fails on peer dependencies.**
The deploy workflow installs with `npm ci --legacy-peer-deps`; use the same flag locally.

**Port 5432 is already in use.**
The compose file publishes PostgreSQL on 5432. Stop a local PostgreSQL or change the port mapping in `.tools/docker/docker-compose.yml`.

**Where are the algorithm write-ups?**
In [`.methods/`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/tree/main/.methods), with UML per method in [`.diagrams/`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/tree/main/.diagrams) and the database model in [`.database/`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/tree/main/.database).
