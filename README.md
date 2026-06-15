# Splitwise Clone - Shared Expenses Management App

A full-stack shared expenses management web application, similar to Splitwise, built with Django REST Framework and React.

## Features

- **User Authentication**: JWT-based authentication
- **Groups**: Create and manage expense groups with dynamic membership (join/leave dates)
- **Expenses**: Track expenses with multiple split types:
  - Equal split
  - Exact amount split
  - Percentage split
  - Shares-based split
- **Currencies**: Support for multiple currencies (INR, USD) with conversion rates
- **Settlements**: Record debt settlements between users
- **CSV Import**: Import expenses from CSV with automatic anomaly detection
- **Balances**: Calculate group-wise and individual balances with simplified debt settlement
- **Audit Logs**: Track all important actions for transparency

## Tech Stack

### Backend
- Django 6.0
- Django REST Framework
- JWT Authentication (djangorestframework-simplejwt)
- PostgreSQL (production) / SQLite (development)
- pandas for CSV processing

### Frontend
- React 19
- Vite
- Tailwind CSS (planned)

## Setup Instructions

### Backend Setup

1. Clone the repository and navigate to the project directory
2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run database migrations:
   ```bash
   python manage.py migrate
   ```
5. Create a superuser:
   ```bash
   python manage.py createsuperuser
   ```
6. Start the development server:
   ```bash
   python manage.py runserver
   ```
7. Access the admin panel at http://localhost:8000/admin/

### Frontend Setup (Planned)

### Docker Setup (Production)

1. Build and start the containers:
   ```bash
   docker-compose up --build
   ```
2. The backend will be available at http://localhost:8000

## API Endpoints

### Authentication
- `POST /api/auth/token/`: Obtain JWT token
- `POST /api/auth/token/refresh/`: Refresh token
- `POST /api/auth/token/verify/`: Verify token

### Users
- `GET /api/users/`: List users
- `POST /api/users/`: Create user (register)
- `GET /api/users/<id>/`: Get user details

### Groups
- `GET /api/groups/`: List user's groups
- `POST /api/groups/`: Create group
- `GET /api/groups/<id>/`: Get group details

### Expenses
- `GET /api/expenses/`: List expenses (filter by group_id)
- `POST /api/expenses/`: Create expense
- `GET /api/expenses/<id>/`: Get expense details
- `PUT /api/expenses/<id>/`: Update expense
- `DELETE /api/expenses/<id>/`: Delete expense

### Settlements
- `GET /api/settlements/`: List settlements (filter by group_id)
- `POST /api/settlements/`: Record settlement

### Balances
- `GET /api/balances/?group_id=<id>`: Get group balances and simplified debts

### Import
- `POST /api/import-jobs/`: Upload CSV file for import
- `GET /api/import-jobs/<id>/`: Get import job details
- `GET /api/import-anomalies/`: List import anomalies
- `POST /api/import-jobs/<id>/approve_anomaly/`: Approve an anomaly

## CSV Import Format

The app accepts CSV files with the following columns:
- `date`: Expense date (YYYY-MM-DD)
- `description`: Expense description
- `amount`: Expense amount
- `currency`: Currency code (INR or USD)
- `paid_by`: Username of the person who paid
- `split_type`: Split type (EQUAL, EXACT, PERCENTAGE, SHARES)
- `split_details`: Comma-separated list of participants (for EQUAL) or user:amount pairs (for other types)

## Database Schema

See [SCOPE.md](SCOPE.md) for detailed database schema.

## Documentation

- [SCOPE.md](SCOPE.md): Anomaly log and database schema
- [DECISIONS.md](DECISIONS.md): Architectural and product decisions
- [AI_USAGE.md](AI_USAGE.md): AI tools and usage
