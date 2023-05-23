# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Games

### View games

* As a user, I want to be able to see thumbnails of games on the home page `/` and be able to click on them to get their details page `/games/:id`.

* Once in the game details page, I want to see all the specific information regarding the game including but not limited to price, description, reviews, developers, release dates.

* As a session (logged-in) user, I am able to add games to my cart and also add / edit / remove my review of the game.

## Reviews

### Viewing Reviews

* As a user, I want to be able to view a selection of the most recent Reviews.
  * When I'm on the `/games/:id` page:
    * I can browse reviews on the game's detail page.
      * So that I can decide on purchasing the game

### Posting a Review
* As a session user, I want to be able to post a Review on a game.
  * When I'm on the `/games/:id` page:
    * I can post a review on that specific game.
      * So that I can share my opinion on the game I have purchased for other users to see.

### Editing a Review
* As a session user, I want to edit my reviews on a game.
 * When I'm currently on the `/games/:id` page:
  * I can access my review and edit it on that game.
   * To fix any spelling / grammar mistakes as well providing updates on how I feel about the game.

### Deleting a Review
* As a session user, I want to be able to delete my review on a game.
 * When I'm currently within the `/games/:id` page:
  * I can access my review and remove it from the game details page.
   * This is in case I posted the review to the wrong game or wanting to retract a statement.

## Cart

### View Cart

* As a session user, I want to be able to view my specific cart containing added games.
  * When I'm on the `/cart` page:
    * I can view all the games added.
      * So that I can view a separate list of items I want to purchase
    * I can click on any game to go to it’s details page
     * So that I can get more details about it
  *When I’m on the ‘/games/:id’ page:
    *I want to be able to add them into my cart
     *So that I can add them to a separate list of items I want to buy

### Updating  Cart

* As a session user, I want to be able to edit my cart by changing the quantity
  * When I'm on the `/cart` page:
    * I can change the quantity of each game in my cart
      * So that I can buy more or less of any game

### Removing games from Cart

* As a session user, I want to be able to remove games from my cart by clicking a Delete button associated with the game in the cart.
  * When I'm on the `/cart` page:
    * I can remove game(s) from my cart
     * In case I have a change in decision