# API-ROUTES

## Users
* Users can sign up a new account and/or log in/out

 * `POST /api/login`
 * `POST /api/signup`
 * `POST /api/logout`

## Games
* Users can freely browse games but only session users may purchase / review them
 * `GET /api/games`
 * `GET /api/games/:id`

## Cart
* Session users may browse / add / remove / edit games to their cart.

  * `GET /api/users/:id/cart`
  * `POST /api/games/:id/cart/add`
  * `PUT /api/users/:id/cart`
  * `DELETE /api/users/:id/cart/games/:id`

## Reviews
* All users can browse a game's reviews, but only session users may add / remove / edit their own reviews

  * `GET /api/games/:id/reviews`
  * `POST /api/games/:id/reviews`
  * `PUT /api/games/:id/reviews/:reviewId`
  * `DELETE /api/reviews/:id`

