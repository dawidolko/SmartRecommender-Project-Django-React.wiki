# Architecture

## Folder structure

```text
SmartRecommender-Project-Django-React/
├── backend/
│   ├── core/                     # settings, URLs, ASGI/WSGI
│   ├── home/
│   │   ├── models.py             # domain model
│   │   ├── urls.py               # REST API map (documented at the top of the file)
│   │   ├── views.py              # catalog, cart, orders, users, admin stats
│   │   ├── recommendation_views.py, custom_recommendation_engine.py
│   │   ├── association_views.py  # Apriori
│   │   ├── sentiment_views.py    # sentiment and fuzzy search endpoints
│   │   ├── fuzzy_logic_engine.py, fuzzy_debug_view.py
│   │   ├── probabilistic_views.py, probabilistic_debug_view.py
│   │   ├── analytics.py, analytics_views.py, seasonal_views.py
│   │   ├── signals.py, permissions.py, serializers.py
│   │   └── management/commands/seed.py
│   ├── media/, static/
│   └── requirements.txt, start.sh, start.bat
├── frontend/
│   ├── src/
│   │   ├── pages/                # Home, Shop, Cart, Favorites, ClientPanel, AdminPanel, ...
│   │   ├── components/           # admin, client and shop components
│   │   ├── context/              # React context providers
│   │   ├── config/config.js      # API URL and mock-data switch
│   │   └── utils/mockData.js     # data for the static preview
│   └── craco.config.js, package.json
├── .tools/docker/                # docker-compose.yml, Dockerfile.backend, Dockerfile.frontend
├── .methods/                     # one written specification per method
├── .diagrams/                    # UML per method (.uml sources and .png)
├── .database/                    # ERDs, erd.sql, backup.sql, relationship notes
├── .docs/                        # thesis text, LaTeX, presentation
└── docs/                         # README diagrams and screenshots
```

## Recommendation methods

| Method | Code | Specification |
| --- | --- | --- |
| Collaborative filtering | `recommendation_views.py`, `custom_recommendation_engine.py` | [`.methods/collaborative_filtering.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.methods/collaborative_filtering.md) |
| Content-based filtering | `recommendation_views.py` | [`.methods/content_based_filtering.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.methods/content_based_filtering.md) |
| Association rules | `association_views.py` | [`.methods/association_rules.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.methods/association_rules.md) |
| Fuzzy search | `fuzzy_logic_engine.py`, `fuzzy_debug_view.py` | [`.methods/fuzzy_search.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.methods/fuzzy_search.md) |
| Sentiment analysis | `sentiment_views.py` | [`.methods/sentiment_analysis.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.methods/sentiment_analysis.md) |
| Probabilistic methods | `probabilistic_views.py`, `probabilistic_debug_view.py` | [`.methods/probabilistic_methods.md`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/.methods/probabilistic_methods.md) |

All code paths are under `backend/home/`.

## API

The REST API is listed at the top of [`backend/home/urls.py`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/backend/home/urls.py). The README groups it into authentication and users, catalog, cart and orders, complaints, recommendations, association rules, probabilistic and predictive analytics, sentiment and fuzzy search, and admin dashboards. Access uses `AllowAny` for browsing, `IsAuthenticated` for cart, orders and reviews, and `IsAdminUser` for user management, product CRUD and analytics. JWT access tokens last 60 minutes (`SIMPLE_JWT` in `core/settings.py`).

Recommendation results are cached in the database cache table `recommendation_cache_table`.

## Data flow

```mermaid
flowchart LR
  U[Browser] --> F[React storefront :3000]
  F -->|Axios + JWT| B[Django REST API :8000]
  B --> V[home views + recommendation engines]
  V --> D[(PostgreSQL 16)]
  V --> C[(recommendation_cache_table)]
  F -.->|static preview: useMockData| M[utils/mockData.js]
```

Diagrams: [`docs/diagrams/architecture.svg`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/docs/diagrams/architecture.svg), [`docs/diagrams/app-layer.svg`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/blob/main/docs/diagrams/app-layer.svg), the ERDs in [`.database/entity-relationship-diagram/`](https://github.com/dawidolko/SmartRecommender-Project-Django-React/tree/main/.database/entity-relationship-diagram).
