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
    * I can log out of my account and be redirected to a page displaying popular SongSheets.
      * So that I can easily log out to keep my information secure.

## SongSheet 

### Create SongSheet

* As a logged in user, I want to be able to publish a new SongSheet containing chords for a song.
  * When I'm on the `/new-songsheet` page:
    * I can write and submit a new songsheet.
      * So that I can share my rendition of a song.

### Viewing SongSheets

* As a logged in _or_ logged out user, I want to be able to view a selection of the most popular SongSheets.
  * When I'm on the `/songsheets` page:
    * I can view the ten most recently posted SongSheets.
      * So that I can read and interact with renditions created by other users.

* As a logged in _or_ logged out user, I want to be able to view a specific SongSheet and its associated comments and rating.
  * When I'm on the `/songsheets/:id` page:
    * I can view the content of the songsheet, as well as the associated comments and likes.
      * So that I can read and interact the rendition, and add my own comment and rating.
    * As a logged in user I can add a SongSheet to Setlists 


### Updating SongSheets

* As a logged in user, I want to be able to edit my SongSheets by clicking an Edit button associated with the Songsheet anywhere that Songsheet appears.
  * When I'm on the `/songsheets`, `/songsheets/:id`, or `/users/:id/songsheets` pages:
    * I can click "Edit" to make permanent changes to SongSheets I have posted.
      * So that I can fix any errors I make in my SongSheets.

### Deleting SongSheet

* As a logged in user, I want to be able to delete my SongSheet by clicking a Delete button associated with the Songsheet anywhere that Songsheet appears.
  * When I'm on the `/songsheet`, `/songsheet/:id`, or `/users/:id/songsheet` pages:
    * I can click "Delete" to permanently delete a Songsheet I have posted.


## Setlist

###  Create a Setlist

* As a logged in user, I want to be able to create a new Setlist.
  * When I'm on the `/new-setlist` page:
    * I can name and create a new setlist.
    * So that I can share my setlist of a publicly/privately.

### Viewing Setlists

* As a logged in _or_ logged out user, I want to be able to view a selection of Setlists.
  * When I'm on the `/setlists` page:
    * I can view the ten most recently posted Setlists.
      * So that I can read and interact with setlists created by other users.


### Updating Setlists

* As a logged in user, I want to be able to edit my Setlists by clicking an Edit button associated with the Setlist anywhere that Setlist appears.
  * When I'm on the `/setlists`, `/setlists/:id`, or `/users/:id/setlists` pages:
    * I can click "Edit" to make permanent changes to Setlists I have posted.
      * So that I can fix any errors I make in my Setlists.

### Deleting Setlist

* As a logged in user, I want to be able to delete my Setlist by clicking a Delete button associated with the Setlist anywhere that Setlist appears.
  * When I'm on the `/setlists`, `/setlists/:id`, or `/users/:id/setlists` pages:
    * I can click "Delete" to permanently delete a Setlist I have posted.
