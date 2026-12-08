# Lesson Images

## Image Display

The application displays an image for each lesson.

Images are stored in the backend project under:

`public/images/`

## Image Files

The application uses these lesson images:

- mathematics.jpg
- english.jpg
- science.jpg
- web-development.jpg
- programming.jpg
- database-design.jpg
- networking.jpg
- cybersecurity.jpg
- artificial-intelligence.jpg
- data-science.jpg

## Image Delivery

The Vue.js frontend retrieves lesson images from the Express backend through the `/images/` route.

The backend returns the requested image or a 404 response if it cannot be found.