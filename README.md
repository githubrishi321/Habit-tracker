# Habit Tracker API

A RESTful API for tracking daily habits and check-ins, built with **Python**, **Flask**, and **SQLAlchemy**. This project implements full CRUD functionality for managing habits and logging daily progress, following clean OOP design principles.

## Features

- Full CRUD operations for **Habits** (Create, Read, Update, Delete)
- Full CRUD operations for **Daily Check-ins** linked to each habit
- Relational database schema with one-to-many relationships (Habit → Check-ins)
- JSON serialization/deserialization using **Marshmallow**
- Clean, modular codebase following OOP principles
- Endpoint testing via **Postman**
- Version-controlled with **Git/GitHub**

## Tech Stack

| Category        | Technology         |
|------------------|---------------------|
| Language         | Python              |
| Framework        | Flask               |
| ORM              | SQLAlchemy          |
| Serialization    | Marshmallow         |
| Database         | SQLite / PostgreSQL |
| Testing Tool     | Postman             |
| Version Control  | Git / GitHub        |

## Project Structure

```
habit-tracker-api/
│
├── app/
│   ├── __init__.py         # App factory & config
│   ├── models.py           # SQLAlchemy models (Habit, CheckIn)
│   ├── schemas.py          # Marshmallow schemas
│   ├── routes/
│   │   ├── habits.py       # Habit endpoints
│   │   └── checkins.py     # Check-in endpoints
│   └── extensions.py       # db, ma initialization
│
├── instance/
│   └── habits.db           # SQLite database (generated)
│
├── requirements.txt
├── run.py                  # Entry point
└── README.md
```

## Database Schema

**Habit**
| Field       | Type     | Description                  |
|-------------|----------|-------------------------------|
| id          | Integer  | Primary key                   |
| name        | String   | Habit name                    |
| description | String   | Optional details               |
| created_at  | DateTime | Timestamp of creation          |

**CheckIn**
| Field       | Type     | Description                          |
|-------------|----------|----------------------------------------|
| id          | Integer  | Primary key                           |
| habit_id    | Integer  | Foreign key → Habit.id                |
| date        | Date     | Date of check-in                      |
| completed   | Boolean  | Whether the habit was completed       |

Relationship: **One Habit → Many CheckIns**

## Getting Started

### Prerequisites
- Python 3.9+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/habit-tracker-api.git
cd habit-tracker-api

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application
python run.py
```

The API will be available at `http://127.0.0.1:5000/`.

## API Endpoints

### Habits

| Method | Endpoint            | Description           |
|--------|----------------------|------------------------|
| GET    | `/habits`            | Get all habits         |
| GET    | `/habits/<id>`       | Get a single habit     |
| POST   | `/habits`             | Create a new habit     |
| PUT    | `/habits/<id>`        | Update a habit          |
| DELETE | `/habits/<id>`        | Delete a habit          |

### Check-ins

| Method | Endpoint                    | Description                    |
|--------|-------------------------------|----------------------------------|
| GET    | `/habits/<id>/checkins`      | Get all check-ins for a habit    |
| POST   | `/habits/<id>/checkins`      | Add a check-in for a habit       |
| PUT    | `/checkins/<id>`              | Update a check-in                |
| DELETE | `/checkins/<id>`              | Delete a check-in                |

### Sample Request

```json
POST /habits
{
  "name": "Drink Water",
  "description": "Drink 8 glasses of water daily"
}
```

### Sample Response

```json
{
  "id": 1,
  "name": "Drink Water",
  "description": "Drink 8 glasses of water daily",
  "created_at": "2026-08-06T10:00:00"
}
```

## Testing

All endpoints were tested using **Postman**, covering:
- Successful CRUD operations
- Validation errors (missing/invalid fields)
- Edge cases (non-existent IDs, empty payloads)

## Future Improvements

- Add user authentication (JWT)
- Add habit streak tracking and analytics
- Deploy to a cloud platform (Render/Heroku)
- Add automated unit tests with Pytest

## Author

**Your Name**
[GitHub](https://github.com/your-username) • [LinkedIn](https://linkedin.com/in/your-profile)

## License

This project is licensed under the MIT License.
