# Cart and Checkout

## Shopping Cart

- Users can add available lessons to the cart.
- Adding a lesson decreases the displayed available spaces in the frontend.
- Users can remove lessons from the cart.
- Removing a lesson restores the displayed available spaces in the frontend.
- The cart displays the selected lessons and quantities.

## Checkout

The checkout form collects:

- Customer name
- Phone number
- Email (optional)
- Special requirements (optional)

## Validation

- Name must contain valid letters and permitted name characters.
- Phone number must contain 7 to 15 digits.
- Email is validated when provided.
- Special requirements are limited to 500 characters.

## Booking Submission

1. The frontend sends PUT requests to update lesson spaces.
2. It sends a POST request to create the booking order.
3. The backend stores the order in MongoDB.
4. The frontend displays a confirmation after successful checkout.