# Frontend Testing Documentation

## Testing Overview

The lesson booking application was tested locally using the frontend, backend, MongoDB Atlas and Postman.

## Lesson Display and Navigation

- Checked that lessons are displayed.
- Checked that lesson images load correctly.
- Checked that the application can switch between the lessons and shopping cart views.

## Search, Filtering and Sorting

- Tested searching by topic, location, price and available spaces.
- Tested filtering lessons by teacher.
- Tested ascending and descending sorting by topic, location, price and available spaces.

## Shopping Cart

- Checked that adding a lesson decreases the displayed available spaces in the frontend.
- Checked that removing a lesson restores the displayed available spaces in the frontend.
- Checked that adding lessons is disabled when no spaces are available.

## Checkout and Validation

- Tested booking submission with optional fields left blank.
- Tested booking submission with email and special requirements provided.
- Checked that invalid email addresses are rejected.
- Checked that customer details are validated before checkout.
- Checked that a booking confirmation is displayed after a successful booking.

## Backend and Database Integration

- Checked that lesson spaces are updated in MongoDB Atlas after booking.
- Checked that booking information is stored in MongoDB Atlas.
- Tested the lesson update API.
- Tested the lesson enrolment API.
- Checked that lesson images are served successfully and missing images return a 404 response.

## Testing Tools

- Web browser
- Postman
- MongoDB Atlas
- MongoDB Compass