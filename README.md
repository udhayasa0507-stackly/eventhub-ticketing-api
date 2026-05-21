# EventHub Ticketing API

EventHub is a Django REST Framework backend API for managing events and ticket reservations.  
Users can browse events, reserve seats, cancel reservations, and filter events or reservations.

---

# Features

- Event CRUD operations
- Reservation CRUD operations
- Seat reservation logic
- Reservation cancellation
- Seat availability validation
- Event filtering by status and venue
- Reservation filtering by event
- Middleware request logging
- Django REST Framework ViewSets and Routers

---

# Tech Stack

- Python
- Django
- Django REST Framework
- SQLite3

---

# Project Structure

```text
eventhub-project/
│
├── eventhub/
│   ├── settings.py
│   ├── urls.py
│
├── events/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── middleware.py
│
├── manage.py
├── requirements.txt
├── README.md
└── db.sqlite3
```

---

# Installation & Setup

## Clone Repository

```bash
git clone <your-github-repo-link>
cd eventhub-project
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

Activate virtual environment:

### Windows

```bash
venv\Scripts\activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## Run Development Server

```bash
python manage.py runserver
```

Server runs at:

```text
http://127.0.0.1:8000/
```

---

# API Endpoints

## Event Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/events/` | List all events |
| POST | `/api/events/` | Create event |
| GET | `/api/events/{id}/` | Retrieve single event |
| PUT | `/api/events/{id}/` | Update event |
| DELETE | `/api/events/{id}/` | Delete event |

---

## Reservation Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reservations/` | List reservations |
| POST | `/api/reservations/` | Create reservation |
| GET | `/api/reservations/{id}/` | Retrieve reservation |
| PUT | `/api/reservations/{id}/` | Update reservation |
| DELETE | `/api/reservations/{id}/` | Delete reservation |

---

# Custom Action

## Cancel Reservation

```http
POST /api/reservations/{id}/cancel/
```

Cancels reservation and restores available seats.

---

# Filtering

## Filter Events by Status

```http
/api/events/?status=upcoming
```

---

## Filter Events by Venue

```http
/api/events/?venue=bangalore
```

---

## Filter Reservations by Event ID

```http
/api/reservations/?event_id=1
```

---

# Sample Request

## Create Event

```json
{
  "title": "PyCon India 2025",
  "venue": "Bangalore",
  "date": "2025-09-20",
  "total_seats": 500,
  "available_seats": 500,
  "status": "upcoming"
}
```

---

## Create Reservation

```json
{
  "event": 1,
  "attendee_name": "Udhaya",
  "attendee_email": "udhaya@gmail.com",
  "seats_reserved": 2
}
```

---

# Validation Features

- Cannot reserve seats for completed/cancelled events
- Cannot reserve more seats than available
- available_seats cannot exceed total_seats
- Minimum 1 seat required for reservation

---

# Middleware

Custom middleware logs:

- Request method
- API path
- Response status code
- Request processing time

Example:

```text
GET /api/events/ - 200 - 0.01s
```

---

# Design Decision

Reservation creation deducts available seats immediately inside the serializer `create()` method.  
This keeps reservation creation and seat deduction logic together and prevents inconsistent seat counts.

---

# Testing Checklist

- Event creation
- Event listing
- Reservation creation
- Reservation cancellation
- Overbooking validation
- Event filtering
- Reservation filtering
- Middleware logging

---

# Author

Udhaya Sankar