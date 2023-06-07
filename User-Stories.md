###User Stories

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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Spots

### Create Spots

* As a logged in user, I want to be able to post new Spots.
  * When I'm on the `/new-spots` page:
    * I can create a new Spot.
      * So that I can share my place with my friends.

### Viewing Spots

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Spots.
  * When I'm on the `/Spots` page:
    * I can view the most recently posted Post.
      * So that I can read and interact with the place of my friends.

* As a logged in user, I want to be able to view a specific Spots and its associated Reviews.
  * When I'm on the `/spots/:id` page:
    * I can view the content of the Spot, as well as the associated Reviews.
      * So that I can read and interact with the thoughts of my friends, and add my own thoughts in the Reviews.

### Updating Spots

* As a logged in user, I want to be able to edit my Spots by clicking an Edit button associated with the Spots anywhere that Spot appears.
  * When I'm on the `/spots`, `/spots/:id`, or `/users/:id/spots` pages:
    * I can click "Edit" to make permanent changes to Spots I have posted.
      * So that I can fix any errors I make in my Spots.

### Deleting Posts

* As a logged in user, I want to be able to delete my Post by clicking a Delete button associated with the Spots anywhere that Spot appears.
  * When I'm on the `/Spots`, `/Spots/:id`, or `/users/:id/Spots` pages:
    * I can click "Delete" button next to the Post
      * Upon clicking 'DELETE' A modal would appear to confirm that i want to delete.
         * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Reviews

### Create Reviews

* As a logged in user, I want to be able to post new Spots.
  * When I'm on any `/spot` page:
    * I can write and submit any comment associated with the Spot.
      * So that I can share my thoughts with my friends.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Reviews associated with the Post.
  * When I'm on any `/Spots/:id` page:
    * I can view the most recently posted Reviews associated with the Post.
      * So that I can read and interact with the thoughts and memes of my friends.

* As a logged in user, I want to be able to view a specific Spots and its associated Reviews..
  * When I'm on the `/spots/:id` page:
    * I can view the content of the Spot, as well as the associated Reviews.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the Comments.

### Updating Reviews

* As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the Reviews anywhere that Reviews appears.
  * When I'm on the `/spots/:id` pages:
    * I can click "Edit" to make permanent changes to Reviews I have posted.
      * So that I can fix any errors I make in my Reviews.

### Deleting Reviews

* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Reviews.
  * When I'm on the `/post/:id` pages:
    * I can click "Delete" button next to the review
      * Upon clicking 'DELETE' A modal would appear to confirm that i want to delete.
         * So that when I realize I shouldn't have publicly said something, I can easily remove it.