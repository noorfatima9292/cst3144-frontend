# Frontend API Integration

## Backend Communication

The Vue.js frontend communicates with the Express.js backend using JavaScript `fetch` requests.

## API Requests

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/lessons` | Retrieves all lessons |
| GET | `/teachers` | Retrieves teacher records |
| GET | `/lessons/search?q=` | Searches lessons |
| PUT | `/lessons/:id` | Updates lesson information and available spaces |
| POST | `/orders` | Submits a customer booking |

## Lesson Images

Lesson images are retrieved from the backend using the `/images/` route.

## Data Handling

The frontend processes the JSON responses returned by the backend and displays the lesson and teacher information.

Booking details are sent to the backend as JSON.