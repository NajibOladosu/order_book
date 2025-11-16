# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Django-based trading engine for managing order books in financial markets. The project is in early development with core domain models defined but views, APIs, and matching engine logic not yet implemented.

**Key Architecture:**
- Django 4.2.10 project with a single app `order_book`
- Core models: `Asset` (stocks/commodities) → `Order` (trading orders) → `OrderBook` (matching engine)
- Order types supported: LIMIT, MARKET, STOP_LOSS
- Each `OrderBook` has a one-to-one relationship with an `Asset`

## Working Directory Structure

**IMPORTANT:** The Django project is located in the `trading_engine/` subdirectory, not the repository root.

```
order_book/                    # Repository root
├── trading_engine/            # Django project directory (work here)
│   ├── manage.py             # Django management script
│   ├── requirements.txt
│   ├── order_book/           # Main Django app
│   │   ├── models.py         # Core domain models
│   │   ├── views.py          # (empty - needs implementation)
│   │   └── tests.py
│   └── trading_engine/       # Project settings
│       ├── settings.py
│       └── urls.py
└── README.md
```

## Development Commands

All Django commands must be run from the `trading_engine/` directory:

```bash
cd trading_engine

# Database operations
python manage.py migrate                    # Apply migrations
python manage.py makemigrations            # Create new migrations
python manage.py createsuperuser           # Create admin user

# Development server
python manage.py runserver                 # Start dev server (localhost:8000)

# Testing
python manage.py test                      # Run all tests
python manage.py test order_book           # Run tests for order_book app
python manage.py test order_book.tests.TestClassName  # Run specific test

# Shell and utilities
python manage.py shell                     # Django shell (for testing models)
python manage.py dbshell                   # Database shell
```

## Database

- Uses SQLite by default (`db.sqlite3` in `trading_engine/`)
- Database configuration in `trading_engine/settings.py`
- **Note:** `order_book` app is not yet added to `INSTALLED_APPS` in settings.py

## Model Architecture Notes

The core models in `order_book/models.py` define the foundation of the trading engine:

1. **Asset Model:**
   - Represents tradable instruments (stocks, commodities)
   - Fields: name, ticker
   - Identified in comments as needing additional fields (description, etc.)

2. **Order Model:**
   - Represents trading orders placed for assets
   - Foreign key to Asset
   - Fields: price, size, order_type
   - Identified in comments as needing: user, timestamp (for FIFO matching)

3. **OrderBook Model:**
   - Core matching engine component
   - One-to-one relationship with Asset
   - Identified in comments as needing: exchange, status fields
   - Matching engine logic not yet implemented

## Current Development Status

**Implemented:**
- Basic Django project structure
- Core domain models (Asset, Order, OrderBook)
- Django admin configuration skeleton

**Not Yet Implemented:**
- Views and URL routing (empty)
- Order matching engine logic
- REST API endpoints
- User authentication integration
- Trading strategy framework
- Real-time data connections
- Risk management features
- Backtesting capabilities

## Security Notes

- `SECRET_KEY` in settings.py is a development key (marked insecure)
- `DEBUG = True` in settings.py (development mode)
- These must be changed before any production deployment
