# HTML
  * `GET / StaticPagesController#root`
# API Endpoints
## `users`
  * `POST /api/users` - sign up a new user
## `bookings`
  * `GET /api/bookings` - returns all bookings by current user
  * `POST /api/spots/:spot_id/bookings` - creates a new booking
  * `DELETE /api/bookings/:id` - delete a booking
  * `PATCH /api/bookings/:id` - edit a booking
## `spots`
  * `GET /api/spots` - fetch all spots (filtered by
    `data / params`)
  * `GET /api/spots/:id` - returns a spot
  * `POST /api/spots` - creates a new spot (using `currentUser` from our state)
  * `DELETE /api/spots/:id` - delete a spot
  * `PATCH /api/spots/:id` - edit a spot
## `reviews`
  * `GET /api/spots/:spot_id/reviews` - get reviews
  for the current spot
  * `POST /api/spots/:spot_id/reviews` - post a new review
  * `DELETE /api/reviews/:id` - delete a review
  * `PATCH /api/reviews/:id` - edit a review
## `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out