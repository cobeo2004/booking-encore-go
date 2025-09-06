# Booking System - Learning Encore x Go

A simple booking system built with [Encore](https://encore.dev) and Go. This application allows users to view available time slots, make bookings, and manage availability.

## Features

- **View Available Slots**: Get bookable time slots for a given date range
- **Make Bookings**: Book available time slots with email
- **Manage Bookings**: List and delete existing bookings (authenticated)
- **Availability Management**: Set business hours for each day of the week (authenticated)

## API Endpoints

### Public Endpoints

- `GET /slots/:from` - Get available booking slots starting from a specific date (format: YYYY-MM-DD)
- `POST /booking` - Create a new booking
- `GET /availability` - Get current availability schedule

### Authenticated Endpoints

- `GET /booking` - List all bookings
- `DELETE /booking/:id` - Delete a specific booking
- `POST /availability` - Update availability schedule

## Database Schema

The system uses PostgreSQL with two main tables:

- `booking` - Stores individual bookings with start/end times and email
- `availability` - Stores business hours for each day of the week (0=Sunday, 6=Saturday)

## Getting Started

1. Install [Encore](https://encore.dev/docs/install)
2. Clone this repository
3. Run `encore run` to start the development server
4. The API will be available at `http://localhost:4000`

## Default Configuration

The system comes with default availability:

- Sunday: 9:30 AM - 5:00 PM
- Monday: 9:00 AM - 5:00 PM
- Tuesday: 9:00 AM - 6:00 PM
- Wednesday: 8:30 AM - 6:00 PM
- Thursday: 9:00 AM - 5:00 PM
- Friday: 9:00 AM - 5:00 PM
- Saturday: 9:30 AM - 4:30 PM

Each booking slot is 1 hour long by default.
