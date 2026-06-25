# ✈️ Flight Booking System — Database Project

A relational database project built with **MySQL 8.0** that models the core entities and workflows of a flight booking platform, including users, airlines, airports, flights, bookings, payments, and passengers.

---

## 📋 Table of Contents

- [Overview](#overview)
- [ER Diagram Summary](#er-diagram-summary)
- [Database Schema](#database-schema)
- [Relationships](#relationships)
- [Sample Data](#sample-data)
- [Setup Instructions](#setup-instructions)
- [Tech Stack](#tech-stack)

---

## Overview

This project implements a normalized relational database for a flight booking system. It supports end-to-end booking workflows — from browsing flights to confirming payment — and covers both domestic (Indian) and international airlines and airports.

Key capabilities modelled:

- Registering users and storing their contact/identity details
- Listing airlines with their associated aircraft models
- Tracking airports by city and country
- Scheduling flights between source and destination airports
- Creating bookings tied to specific users and flights
- Processing payments linked to each booking
- Recording passenger boarding via payment confirmation

---

## ER Diagram Summary

```
USER ──browses──► FLIGHT ──arrives at──► AIRPORT
                    │
                operates under
                    │
                  AIRLINE ──has a──► MODEL

USER ──makes──► BOOKING ──proceeds with──► PAYMENT
                                               │
                                         ON BOARDING
                                               │
                                          PASSENGER
```

---

## Database Schema

### `user`

Stores registered users of the booking platform.

| Column         | Type         | Description                     |
| -------------- | ------------ | ------------------------------- |
| `username`     | VARCHAR(20)  | Primary Key                     |
| `email`        | VARCHAR(30)  | User's email address            |
| `phone_number` | BIGINT       | Contact number                  |
| `pancard_id`   | VARCHAR(20)  | Government identity document ID |
| `address`      | VARCHAR(100) | Residential address (nullable)  |

---

### `model`

Represents aircraft models operated by airlines.

| Column       | Type        | Description                     |
| ------------ | ----------- | ------------------------------- |
| `model_id`   | VARCHAR(50) | Primary Key                     |
| `model_name` | VARCHAR(50) | Aircraft model name (e.g. A320) |
| `provider`   | VARCHAR(50) | Manufacturer (Boeing / Airbus)  |

---

### `airline`

Represents airlines operating flights.

| Column         | Type        | Description                |
| -------------- | ----------- | -------------------------- |
| `airline_id`   | VARCHAR(50) | Primary Key                |
| `airline_name` | VARCHAR(50) | Airline name (e.g. IndiGo) |
| `model_id`     | VARCHAR(50) | FK → `model.model_id`      |

---

### `airport`

Represents airports worldwide.

| Column         | Type        | Description             |
| -------------- | ----------- | ----------------------- |
| `airport_id`   | VARCHAR(50) | Primary Key             |
| `airport_name` | VARCHAR(50) | Airport name (e.g. IGI) |
| `city`         | VARCHAR(50) | City of the airport     |
| `country`      | VARCHAR(50) | Country of the airport  |

---

### `flight`

Represents scheduled flights.

| Column           | Type        | Description               |
| ---------------- | ----------- | ------------------------- |
| `flight_id`      | VARCHAR(50) | Primary Key               |
| `flight_name`    | VARCHAR(50) | Flight identifier code    |
| `airline_id`     | VARCHAR(50) | FK → `airline.airline_id` |
| `airport_id`     | VARCHAR(50) | FK → `airport.airport_id` |
| `source`         | VARCHAR(50) | Departure city/location   |
| `destination`    | VARCHAR(50) | Arrival city/location     |
| `departure_time` | DATETIME    | Scheduled departure       |
| `arrival_time`   | DATETIME    | Scheduled arrival         |

---

### `booking`

Represents a user's flight booking.

| Column       | Type         | Description                  |
| ------------ | ------------ | ---------------------------- |
| `booking_id` | VARCHAR(50)  | Primary Key                  |
| `username`   | VARCHAR(20)  | FK → `user.username`         |
| `flight_id`  | VARCHAR(50)  | FK → `flight.flight_id`      |
| `amount`     | DECIMAL(8,2) | Booking amount (must be > 0) |

> **Constraint:** `chk_amount` ensures `amount > 0`.

---

### `payment`

Stores payment information for each booking.

| Column           | Type        | Description                            |
| ---------------- | ----------- | -------------------------------------- |
| `payment_id`     | VARCHAR(50) | Primary Key                            |
| `payment_status` | VARCHAR(50) | `SUCCESS` or `FAILED`                  |
| `booking_id`     | VARCHAR(50) | FK → `booking.booking_id`              |
| `payment_method` | VARCHAR(20) | Method code (`1` = paid, `0` = failed) |

---

### `passenger`

Represents a passenger who has completed payment and is cleared for boarding.

| Column         | Type        | Description               |
| -------------- | ----------- | ------------------------- |
| `passenger_id` | VARCHAR(50) | Primary Key               |
| `payment_id`   | VARCHAR(50) | FK → `payment.payment_id` |

---

## Relationships

| Relationship            | Type        | Description                                          |
| ----------------------- | ----------- | ---------------------------------------------------- |
| `user` → `booking`      | One-to-Many | A user can make multiple bookings                    |
| `flight` → `booking`    | One-to-Many | A flight can have multiple bookings                  |
| `booking` → `payment`   | One-to-One  | Each booking has one corresponding payment           |
| `payment` → `passenger` | One-to-One  | A successful payment results in one passenger record |
| `airline` → `flight`    | One-to-Many | An airline can operate multiple flights              |
| `airport` → `flight`    | One-to-Many | An airport can serve multiple flights                |
| `model` → `airline`     | One-to-Many | An aircraft model can be used by multiple airlines   |

---

## Sample Data

### Airlines (15 entries)

Includes domestic Indian carriers and major international airlines:

| Region        | Airlines                                                                                       |
| ------------- | ---------------------------------------------------------------------------------------------- |
| India         | IndiGo, Air India, SpiceJet, Vistara, GoAir, AirAsia, Alliance Air                             |
| International | Emirates, Qatar Airways, Lufthansa, Delta, United, British Airways, Singapore Airlines, Etihad |

### Aircraft Models (15 entries)

| Manufacturer | Models                                |
| ------------ | ------------------------------------- |
| Boeing       | 737, B787, B767, B747, B777, B737 MAX |
| Airbus       | A320, A380, A321, A220, A319, A330    |
| ATR          | ATR72                                 |
| Embraer      | E190                                  |
| Bombardier   | CRJ700                                |

### Airports (15 entries)

| Region        | Airports                                                                                 |
| ------------- | ---------------------------------------------------------------------------------------- |
| India         | IGI (Delhi), CSMIA (Mumbai), Kempegowda (Bangalore), Chennai, Kolkata                    |
| International | Heathrow, JFK, LAX, Dubai Intl, Changi, Doha, Frankfurt, Narita, Sydney, Toronto Pearson |

### Payment Summary

Out of 15 bookings, **11 payments succeeded** and **4 failed** (B3, B6, B9, B12).

---

## Setup Instructions

### Prerequisites

- MySQL 8.0 or above
- MySQL Workbench or any compatible SQL client

### Steps

1. **Clone or download** this repository to your local machine.

2. **Open** your MySQL client and connect to your server.

3. **Create the database:**

   ```sql
   CREATE DATABASE flight_booking;
   USE flight_booking;
   ```

4. **Run the SQL dump:**

   ```bash
   mysql -u <your_username> -p flight_booking < Project.sql
   ```

   Or import `Project.sql` directly via MySQL Workbench using **Server → Data Import**.

5. **Verify the import:**
   ```sql
   SHOW TABLES;
   SELECT COUNT(*) FROM flight;
   SELECT COUNT(*) FROM booking;
   ```

---

## Tech Stack

| Component | Technology       |
| --------- | ---------------- |
| Database  | MySQL 8.0        |
| Engine    | InnoDB           |
| Charset   | utf8mb4          |
| Diagram   | ER Diagram (PDF) |

---

## Notes

- All `address` fields in the `user` table are currently `NULL` in the seed data and can be populated as needed.
- `payment_method` is stored as a string (`'1'` for success, `'0'` for failure); consider an ENUM or boolean type for production use.
- The `flight` table stores `source` and `destination` as plain strings rather than airport foreign keys — a potential enhancement for stricter referential integrity.

---
