# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`


### Log out page

This page displays a redirect to the homepage 

* `POST /logout`
* `GET /`

### Home page

## `/`

Home page displays available games to browse with access to its own detail page. Navigation bar with login / logout button included

* `GET /`
* `GET /games/:id`

### Game details page

## `/games/:id`

The game details page provides in-depth information including title, developer, publisher, franchise, release date, description, price, tags, an image of the cover-art, reviews. Session users may add games to their cart and leave reviews here.

* `GET /games/:id`
* `POST /games/:id/cart/add`
* `POST /games/:id/reviews`
* `PUT /games/:id/reviews`
* `DELETE /games/:id/reviews`

### Reviews

## `/games/:id`

## After scrolling down below the game-detail-page's main information, users can read the reviews. Session users get the benefit of posting / editing / deleting their own review of the game.

* `GET /games/:id/reviews`
* `POST /games/:id/reviews`
* `PUT /games/:id/reviews/:id`
* `DELETE /reviews/:id`

### Search bar

## 

## Allow any user to type in the game title to search for. upon 'enter' , the user will be redirected to the game's detail page

* `GET /games/:id`


