# EventHub - Event Ticket Reservation API

## Project Overview

EventHub is a backend REST API built using **Django** and **Django REST Framework (DRF)**. It provides a simplified event ticket reservation system where users can:

* Browse events
* Reserve seats for an event
* Cancel reservations
* Filter events and reservations
* Prevent overbooking through validation
* Automatically update seat availability

The project follows RESTful API principles and demonstrates the use of Django ORM, serializers, ViewSets, routers, middleware, and custom actions.

---

## Technologies Used

* Python
* Django
* Django REST Framework (DRF)
* SQLite
* Postman (API Testing)

---

## Features

### Event Management

* Create an event
* View all events
* View a single event
* Update an event
* Delete an event
* Filter events by status
* Filter events by venue
* Display total confirmed reservations for each event

### Reservation Management

* Create reservations
* Cancel reservations
* Restore seats automatically after cancellation
* Prevent overbooking
* Filter reservations by event

### Middleware

* Logs every API request with:

  * HTTP Method
  * Request Path
  * Response Status Code
  * Request Processing Time

---

## Installation

### Clone the repository

```bash
git clone https://github.com/asmakaiser97-airtribe/eventhub.git
```

### Navigate to the project

```bash
cd eventhub
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Apply migrations

```bash
python manage.py migrate
```

### Run the server

```bash
python manage.py runserver
```

Server runs at:

```
http://127.0.0.1:8000/
```

---

## API Endpoints

### Events

| Method | Endpoint          | Description        |
| ------ | ----------------- | ------------------ |
| GET    | /api/events/      | List all events    |
| POST   | /api/events/      | Create a new event |
| GET    | /api/events/{id}/ | Retrieve an event  |
| PUT    | /api/events/{id}/ | Update an event    |
| PATCH  | /api/events/{id}/ | Partial update     |
| DELETE | /api/events/{id}/ | Delete an event    |

### Event Filters

```
GET /api/events/?status=upcoming
```

```
GET /api/events/?venue=bangalore
```

---

### Reservations

| Method | Endpoint                | Description            |
| ------ | ----------------------- | ---------------------- |
| GET    | /api/reservations/      | List all reservations  |
| POST   | /api/reservations/      | Create a reservation   |
| GET    | /api/reservations/{id}/ | Retrieve a reservation |
| PUT    | /api/reservations/{id}/ | Update a reservation   |
| DELETE | /api/reservations/{id}/ | Delete a reservation   |

### Reservation Filter

```
GET /api/reservations/?event_id=1
```

### Cancel Reservation

```
POST /api/reservations/{id}/cancel/
```

No request body is required.

---

## Validation Rules

### Event

* Available seats cannot exceed total seats.

### Reservation

* At least one seat must be reserved.
* Reservations are allowed only for Upcoming or Ongoing events.
* Users cannot reserve more seats than are currently available.

---

## Design Decision

The reservation logic is implemented inside the serializer's `create()` method.

When a reservation is successfully created:

1. The requested number of seats is deducted from the event.
2. The reservation is created.

Keeping both operations together ensures that seat availability remains synchronized with successful reservations and centralizes the business logic in one place.

---

## Project Structure

```
eventhub/
│
├── manage.py
├── requirements.txt
├── README.md
├── screenshots/
│   ├── create-event.png
│   ├── create-reservation.png
│   ├── overbooking.png
│   └── cancel-reservation.png
│
├── eventhub/
│
└── events/
    ├── models.py
    ├── serializers.py
    ├── views.py
    ├── urls.py
    ├── middleware.py
    └── migrations/
```

---

## Testing

The API was tested using Postman.

The following scenarios were verified:

* Event creation
* Event listing
* Event filtering
* Reservation creation
* Seat deduction
* Overbooking validation
* Reservation cancellation
* Seat restoration
* Reservation filtering
* Middleware request logging

---

## API Testing Screenshots

### 1. Create Event (201 Created)

![Create Event](Screenshots/create-event.png)

### 2. Create Reservation (201 Created)

![Create Reservation](Screenshots/create-reservation.png)

### 3. Overbooking Validation (400 Bad Request)

![Overbooking](Screenshots/overbooking.png)

### 4. Cancel Reservation (200 OK)

![Cancel Reservation](Screenshots/cancel-reservation.png)
## Author

**Asma Kaiser**
