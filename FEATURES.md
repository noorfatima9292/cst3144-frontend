# Frontend Features

## Lesson Display

- Retrieves lesson information from the Express backend.
- Displays available lessons using Vue.js.
- Shows each lesson's topic, location, price and available spaces.
- Displays the corresponding lesson image.

## Search and Filtering

- Searches lessons by topic, location, price and available spaces.
- Sends search requests to the backend API.
- Allows lessons to be filtered by teacher.

## Sorting

Lessons can be sorted in ascending or descending order by:

- Topic
- Location
- Price
- Available spaces

## Shopping Cart

- Allows users to add available lessons to the cart.
- Decreases the displayed available spaces when a lesson is added.
- Allows users to remove lessons from the cart.
- Restores the displayed available spaces in the frontend when a lesson is removed.

## Checkout

- Collects customer booking information.
- Validates customer details before checkout.
- Sends booking requests to the backend.
- Displays a booking confirmation after successful checkout.
