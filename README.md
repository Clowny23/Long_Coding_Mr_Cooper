# Long_Coding_Mr_Cooper
# Bus Reservation System (Java - LLD)

## Overview
This project is a Low-Level Design (LLD) implementation of a Bus Reservation System using Java. It simulates core functionalities such as searching buses, seat booking, cancellation, and refund processing.

## Features

* Search buses by source and destination
* Seat selection with availability tracking
* Ladies seat restriction
* Maximum 6 seats per booking
* Group booking discount (10% for 5 or more seats)
* Booking confirmation with PNR generation
* Boarding pass generation (QR simulated)
* Ticket cancellation with refund policy
* Seat layout representation (2D array)

## System Design

### Core Classes
* Bus: bus details, seat map
* Route: source, destination, stops, distance, duration
* Schedule: timing, fare, seat availability
* Passenger: user details
* Booking: PNR, seats, fare, status
* CancelPolicy: refund calculation

## Functional Flow

1. User searches for buses
2. System displays available schedules
3. User selects seats
4. System validates constraints
5. Booking is confirmed and PNR is generated
6. Boarding pass is created
7. User can cancel ticket based on policy

## Constraints

* Maximum 6 seats per booking
* Ladies seats restricted for male passengers
* Seat availability checked before booking
* Cancellation not allowed after departure
* No booking for past dates

## Cancellation Policy

| Time Before Departure | Refund |
| --------------------- | ------ |
| > 24 hours            | 90%    |
| 12 – 24 hours         | 75%    |
| 6 – 12 hours          | 50%    |
| 1 – 6 hours           | 25%    |
| < 1 hour              | 0%     |

## Tech Stack

* Java
* Object-Oriented Programming
* Collections Framework

## How to Run

1. Clone the repository
2. Open in IntelliJ or Eclipse
3. Run:
   BusReservationSystem.java
4. Use console menu for interaction

## Future Enhancements

* Database integration
* REST API (Spring Boot)
* Payment integration
* Multi-user concurrency handling
