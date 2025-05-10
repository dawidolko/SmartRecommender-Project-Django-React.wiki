<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SmartRecommender Wiki</h1>
<p>Welcome to the official wiki for SmartRecommender, a comprehensive full-stack product recommendation platform. This wiki provides documentation on how to use, configure, and extend the system.</p>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#architecture">Architecture</a></li>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#recommendation-algorithms">Recommendation Algorithms</a></li>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#database-structure">Database Structure</a></li>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#api-documentation">API Documentation</a></li>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#contribution-guidelines">Contribution Guidelines</a></li>
<li><a href="https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#troubleshooting">Troubleshooting</a></li>
</ol>
<h2>Overview</h2>
<p>SmartRecommender is a full-stack platform that delivers personalized product recommendations by combining machine learning, uncertainty modeling, and user behavior analysis. The system enhances user experience through dynamic, intelligent suggestions based on real-world data.</p>
<p><strong>Key Features:</strong></p>
<ul>
<li>Advanced product recommendations using multiple algorithms</li>
<li>Comprehensive admin dashboard with analytics</li>
<li>Enhanced user experience with personalized suggestions</li>
<li>Smart search functionality with typo tolerance</li>
</ul>
<p><strong>Tech Stack:</strong></p>
<ul>
<li><strong>Backend:</strong> Python, Django, PostgreSQL</li>
<li><strong>Frontend:</strong> React</li>
<li><strong>Machine Learning:</strong> scikit-learn</li>
</ul>
<h2>Getting Started</h2>
<h3>Prerequisites</h3>
<ul>
<li>Python 3.8+</li>
<li>Node.js 14+</li>
<li>PostgreSQL 12+</li>
</ul>
<h3>Installation</h3>
<h4>Quick Start with Scripts</h4>
<p>We provide ready-to-use startup scripts for both Windows and Linux:</p>
<p><strong>Windows:</strong></p>
<pre><code class="language-bash"># Start backend
cd backend
start.bat

# Start frontend (in a new terminal)
cd frontend
start.bat
</code></pre>
<p><strong>Linux/macOS:</strong></p>
<pre><code class="language-bash"># Start backend
cd backend
chmod +x start.sh
./start.sh

# Start frontend (in a new terminal)
cd frontend
chmod +x start.sh
./start.sh
</code></pre>
<h4>Manual Setup</h4>
<p><strong>Backend (Django):</strong></p>
<ol>
<li>Create and activate a virtual environment:</li>
</ol>
<pre><code class="language-bash">cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
</code></pre>
<ol start="2">
<li>Install backend dependencies:</li>
</ol>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<ol start="3">
<li>
<p>Configure your PostgreSQL database in <code>.env</code> (see <code>.env.example</code> for template)</p>
</li>
<li>
<p>Apply database migrations and seed data:</p>
</li>
</ol>
<pre><code class="language-bash">python manage.py migrate
python manage.py seed
</code></pre>
<ol start="5">
<li>Start the backend server:</li>
</ol>
<pre><code class="language-bash">python manage.py runserver
</code></pre>
<p>The backend will be available at <a href="http://127.0.0.1:8000/">http://127.0.0.1:8000/</a>.</p>
<p><strong>Frontend (React):</strong></p>
<ol>
<li>Navigate to the frontend directory:</li>
</ol>
<pre><code class="language-bash">cd frontend
</code></pre>
<ol start="2">
<li>Install frontend dependencies:</li>
</ol>
<pre><code class="language-bash">npm install
</code></pre>
<ol start="3">
<li>Start the frontend server:</li>
</ol>
<pre><code class="language-bash">npm start
</code></pre>
<p>The frontend will be available at <a href="http://localhost:3000/">http://localhost:3000/</a>.</p>
<h2>Architecture</h2>
<p>SmartRecommender follows a modern microservices architecture with clear separation between the frontend and backend components:</p>
<h3>Backend Components</h3>
<ul>
<li><strong>Django REST Framework:</strong> Provides API endpoints for all functionality</li>
<li><strong>PostgreSQL Database:</strong> Stores product, user, and recommendation data</li>
<li><strong>ML Processing Modules:</strong> Implements the various recommendation algorithms</li>
</ul>
<h3>Frontend Components</h3>
<ul>
<li><strong>React Application:</strong> Provides the user interface</li>
<li><strong>Redux State Management:</strong> Handles application state</li>
<li><strong>Material UI Components:</strong> Provides consistent styling</li>
</ul>
<h2>Recommendation Algorithms</h2>
<p>SmartRecommender implements six distinct recommendation approaches:</p>
<h3>1. Collaborative Filtering</h3>
<p>Recommends products based on purchase patterns of similar users. We implement both user-based and item-based collaborative filtering.</p>
<p><a href="https://claude.ai/.methods/collaborative_filtering.md">Detailed documentation</a></p>
<h3>2. Content-Based Filtering</h3>
<p>Recommends products with similar attributes to those a user has previously shown interest in.</p>
<p><a href="https://claude.ai/.methods/content_based_filtering.md">Detailed documentation</a></p>
<h3>3. Association Rules</h3>
<p>Identifies products frequently bought together using the Apriori algorithm.</p>
<p><a href="https://claude.ai/.methods/association_rules.md">Detailed documentation</a></p>
<h3>4. Fuzzy Search</h3>
<p>Provides intelligent search with typo tolerance and partial matching capabilities.</p>
<p><a href="https://claude.ai/.methods/fuzzy_search.md">Detailed documentation</a></p>
<h3>5. Sentiment Analysis</h3>
<p>Analyzes customer reviews to recommend positively reviewed products.</p>
<p><a href="https://claude.ai/.methods/sentiment_analysis.md">Detailed documentation</a></p>
<h3>6. Probabilistic Methods</h3>
<p>Predicts user purchase probabilities and product demand using statistical methods.</p>
<p><a href="https://claude.ai/.methods/probabilistic_methods.md">Detailed documentation</a></p>
<h2>Database Structure</h2>
<p>The system uses PostgreSQL with a comprehensive schema of 24 interconnected tables:</p>
<h3>Core Entities</h3>
<ul>
<li>Users</li>
<li>Products</li>
<li>Categories</li>
<li>Tags</li>
</ul>
<h3>E-Commerce Functionality</h3>
<ul>
<li>Orders</li>
<li>Cart</li>
<li>Complaints</li>
</ul>
<h3>Recommendation Tables</h3>
<ul>
<li>Similarities</li>
<li>Interactions</li>
<li>Associations</li>
</ul>
<h3>Analytics Tables</h3>
<ul>
<li>Sentiment</li>
<li>Purchase Patterns</li>
<li>Risk Assessment</li>
</ul>
<p>See the <a href="https://claude.ai/.database/">database documentation</a> directory for complete database documentation and entity relationship diagrams.</p>
<h2>API Documentation</h2>
<h3>Authentication Endpoints</h3>

Endpoint | Method | Description
-- | -- | --
/api/auth/login/ | POST | User login
/api/auth/register/ | POST | User registration
/api/auth/logout/ | POST | User logout


<h2>Contribution Guidelines</h2>
<p>We welcome contributions to the SmartRecommender project! Please see <a href="https://claude.ai/chat/CONTRIBUTING.md">CONTRIBUTING.md</a> for details on how to submit changes.</p>
<h3>Development Workflow</h3>
<ol>
<li>Fork the repository</li>
<li>Create a feature branch</li>
<li>Implement your changes</li>
<li>Write or update tests</li>
<li>Submit a pull request</li>
</ol>
<h3>Code Style</h3>
<ul>
<li>Python code follows PEP 8</li>
<li>JavaScript code follows Airbnb style guide</li>
<li>Use meaningful variable names and include comments</li>
</ul>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>Backend won't start</h4>
<p><strong>Problem:</strong> The Django server fails to start with database errors.</p>
<p><strong>Solution:</strong> Check your database configuration in the <code>.env</code> file. Make sure your PostgreSQL server is running and the credentials are correct.</p>
<h4>Frontend can't connect to backend</h4>
<p><strong>Problem:</strong> The React app shows API connection errors.</p>
<p><strong>Solution:</strong> Ensure the backend server is running and check the API URL in the frontend's <code>.env</code> file.</p>
<h4>Data seeding fails</h4>
<p><strong>Problem:</strong> The <code>python manage.py seed</code> command fails.</p>
<p><strong>Solution:</strong> Check that your database migrations have been applied properly with <code>python manage.py migrate</code>.</p>
<h3>Getting Help</h3>
<p>If you encounter issues not covered here:</p>
<ol>
<li>Check the existing <a href="https://github.com/yourusername/SmartRecommender/issues">GitHub Issues</a></li>
<li>Open a new issue with detailed information about your problem</li>
<li>Contact the development team via GitHub</li>
</ol></body></html><!--EndFragment-->
</body>
</html># SmartRecommender Wiki

Welcome to the official wiki for SmartRecommender, a comprehensive full-stack product recommendation platform. This wiki provides documentation on how to use, configure, and extend the system.

## Table of Contents

1. [[Overview](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#overview)](#overview)
2. [[Getting Started](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#getting-started)](#getting-started)
3. [[Architecture](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#architecture)](#architecture)
4. [[Recommendation Algorithms](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#recommendation-algorithms)](#recommendation-algorithms)
5. [[Database Structure](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#database-structure)](#database-structure)
6. [[API Documentation](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#api-documentation)](#api-documentation)
7. [[Contribution Guidelines](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#contribution-guidelines)](#contribution-guidelines)
8. [[Troubleshooting](https://claude.ai/chat/0164638c-a950-49e1-8bfb-27f614ae9479#troubleshooting)](#troubleshooting)

## Overview

SmartRecommender is a full-stack platform that delivers personalized product recommendations by combining machine learning, uncertainty modeling, and user behavior analysis. The system enhances user experience through dynamic, intelligent suggestions based on real-world data.

**Key Features:**
- Advanced product recommendations using multiple algorithms
- Comprehensive admin dashboard with analytics
- Enhanced user experience with personalized suggestions
- Smart search functionality with typo tolerance

**Tech Stack:**
- **Backend:** Python, Django, PostgreSQL
- **Frontend:** React
- **Machine Learning:** scikit-learn

## Getting Started

### Prerequisites

- Python 3.8+
- Node.js 14+
- PostgreSQL 12+

### Installation

#### Quick Start with Scripts

We provide ready-to-use startup scripts for both Windows and Linux:

**Windows:**
```bash
# Start backend
cd backend
start.bat

# Start frontend (in a new terminal)
cd frontend
start.bat
```

**Linux/macOS:**
```bash
# Start backend
cd backend
chmod +x start.sh
./start.sh

# Start frontend (in a new terminal)
cd frontend
chmod +x start.sh
./start.sh
```

#### Manual Setup

**Backend (Django):**

1. Create and activate a virtual environment:
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install backend dependencies:
```bash
pip install -r requirements.txt
```

3. Configure your PostgreSQL database in `.env` (see `.env.example` for template)

4. Apply database migrations and seed data:
```bash
python manage.py migrate
python manage.py seed
```

5. Start the backend server:
```bash
python manage.py runserver
```

The backend will be available at [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

**Frontend (React):**

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install frontend dependencies:
```bash
npm install
```

3. Start the frontend server:
```bash
npm start
```

The frontend will be available at [http://localhost:3000/](http://localhost:3000/).

## Architecture

SmartRecommender follows a modern microservices architecture with clear separation between the frontend and backend components:

### Backend Components

- **Django REST Framework:** Provides API endpoints for all functionality
- **PostgreSQL Database:** Stores product, user, and recommendation data
- **ML Processing Modules:** Implements the various recommendation algorithms

### Frontend Components

- **React Application:** Provides the user interface
- **Redux State Management:** Handles application state
- **Material UI Components:** Provides consistent styling

## Recommendation Algorithms

SmartRecommender implements six distinct recommendation approaches:

### 1. Collaborative Filtering

Recommends products based on purchase patterns of similar users. We implement both user-based and item-based collaborative filtering.

[[Detailed documentation](https://claude.ai/.methods/collaborative_filtering.md)](/.methods/collaborative_filtering.md)

### 2. Content-Based Filtering

Recommends products with similar attributes to those a user has previously shown interest in.

[[Detailed documentation](https://claude.ai/.methods/content_based_filtering.md)](/.methods/content_based_filtering.md)

### 3. Association Rules

Identifies products frequently bought together using the Apriori algorithm.

[[Detailed documentation](https://claude.ai/.methods/association_rules.md)](/.methods/association_rules.md)

### 4. Fuzzy Search

Provides intelligent search with typo tolerance and partial matching capabilities.

[[Detailed documentation](https://claude.ai/.methods/fuzzy_search.md)](/.methods/fuzzy_search.md)

### 5. Sentiment Analysis

Analyzes customer reviews to recommend positively reviewed products.

[[Detailed documentation](https://claude.ai/.methods/sentiment_analysis.md)](/.methods/sentiment_analysis.md)

### 6. Probabilistic Methods

Predicts user purchase probabilities and product demand using statistical methods.

[[Detailed documentation](https://claude.ai/.methods/probabilistic_methods.md)](/.methods/probabilistic_methods.md)

## Database Structure

The system uses PostgreSQL with a comprehensive schema of 24 interconnected tables:

### Core Entities
- Users
- Products
- Categories
- Tags

### E-Commerce Functionality
- Orders
- Cart
- Complaints

### Recommendation Tables
- Similarities
- Interactions
- Associations

### Analytics Tables
- Sentiment
- Purchase Patterns
- Risk Assessment

See the [[database documentation](https://claude.ai/.database/)](/.database/) directory for complete database documentation and entity relationship diagrams.

## API Documentation

### Authentication Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/auth/login/` | POST | User login |
| `/api/auth/register/` | POST | User registration |
| `/api/auth/logout/` | POST | User logout |

### Product Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/products/` | GET | List all products |
| `/api/products/<id>/` | GET | Get product details |
| `/api/products/search/` | GET | Search products |

### Recommendation Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/recommendations/user/<id>/` | GET | Get user-based recommendations |
| `/api/recommendations/product/<id>/` | GET | Get product-based recommendations |
| `/api/recommendations/similar/` | GET | Get similarity-based recommendations |

### Admin Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/admin/dashboard/` | GET | Get dashboard analytics |
| `/api/admin/sales/forecast/` | GET | Get sales forecasts |
| `/api/admin/users/churn/` | GET | Get churn risk assessment |

## Contribution Guidelines

We welcome contributions to the SmartRecommender project! Please see [[CONTRIBUTING.md](https://claude.ai/chat/CONTRIBUTING.md)](CONTRIBUTING.md) for details on how to submit changes.

### Development Workflow

1. Fork the repository
2. Create a feature branch
3. Implement your changes
4. Write or update tests
5. Submit a pull request

### Code Style

- Python code follows PEP 8
- JavaScript code follows Airbnb style guide
- Use meaningful variable names and include comments

## Troubleshooting

### Common Issues

#### Backend won't start

**Problem:** The Django server fails to start with database errors.

**Solution:** Check your database configuration in the `.env` file. Make sure your PostgreSQL server is running and the credentials are correct.

#### Frontend can't connect to backend

**Problem:** The React app shows API connection errors.

**Solution:** Ensure the backend server is running and check the API URL in the frontend's `.env` file.

#### Data seeding fails

**Problem:** The `python manage.py seed` command fails.

**Solution:** Check that your database migrations have been applied properly with `python manage.py migrate`.

### Getting Help

If you encounter issues not covered here:

1. Check the existing [[GitHub Issues](https://github.com/yourusername/SmartRecommender/issues)](https://github.com/yourusername/SmartRecommender/issues)
2. Open a new issue with detailed information about your problem
3. Contact the development team via GitHub