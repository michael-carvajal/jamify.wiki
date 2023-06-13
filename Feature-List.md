## Features List

1. User Management
   * New account creation, login, logout, and demo user login.
   * Validation of user input data during sign up and login.
   * Error handling and display of validation messages.
   * Secure password hashing for user authentication.
  
2. Songsheet Management
   * Creation of new songsheets with title, body, author, artist, album, song name, key, and version.
   * Editing and updating existing songsheets.
   * Deletion of songsheets.
   * Display of popular songsheets on the homepage.
   * Display of the ten most recently posted songsheets.
   * Viewing individual songsheets with associated comments and ratings.
   * Adding songsheets to setlists.

3. Setlist Management
   * Creation of new setlists with name, author, description, and privacy settings (public or private).
   * Editing and updating existing setlists.
   * Deletion of setlists.
   * Display of the ten most recently posted setlists.
   * Viewing individual setlists with associated songsheets.
   * Adding and removing songsheets from setlists.

4. User likes
   * Logged in User is able to like Setlists and demos.
   * User can unlike setlist and demo
   * Display liked demos and setlists
   * User can leave a rating for a Songsheet

5. Comments/Ratings
   * Logged in user can leave a comment and a rating on a songsheet
   * Any user can view comments
   * User can edit or delete comment and rating if they are the author
   * Comments can be liked by logged in users

## Bonus Features

1. Integration of Google API for Open Mic Finder
   * Integration of a Google API for finding open mic events in the user's location.
   * User can search for nearby open mic events based on their current location or specified location.
   * Display of event details such as venue, date, time, and description.
   * Ability for users to add open mic events to their personal calendar.
   * Option to receive notifications or reminders for upcoming open mic events.

2. Followers/Following Functionality
   * Ability for users to follow and unfollow other users on the platform.
   * Display of a user's followers and the users they are following on their profile.
   * Notification system to inform users about new followers or when someone they follow posts new songsheets or setlists.
   * Public profile pages where users can showcase their songsheets, setlists, demos, and other activities.
   * Explore or discover page where users can find popular users or trending content.
   * Option to customize privacy settings to control who can follow them or view their profile.

3. AWS S3 Integration
   * Uploading and storage of images for songsheets and user profiles.
   * Uploading and storage of audio files for demos.
   * Retrieval and display of images and audio files in the application.
