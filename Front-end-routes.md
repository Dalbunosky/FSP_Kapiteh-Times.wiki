# Frontend Routes
Our components are organized as follows:

* Root
   * App
      * NavBar
         * Meetups
         * Hosting
         * About
         * (Logged In) Username
         * (Logged In) Sign Out
         * (Logged Out) Sign In
         * (Logged Out) Sign Up
      * (main component goes here)
      * Footer
         * About
         * Hosting
         * Meetups
         * (LinkedIn)
         * (Github)
         * Terms
         * Privacy statement

The following routes, defined in App, will render components between NavBar and Footer.

* /
   *  Landing
      * Intro P
      * Process section
      * Reason section
      * Second Grab?
      * Review Session?
      * 2nd reason?
      * Final grab?
* /about
   *  About
      * Intro Diagram
      * Paragraphs, history
* /hosting
   *  Hosting
      * Explain the redirect in main
      * What process you would do
      * Button: Email
* /terms
   *  Plain Text terms of service
* /privacy
   *  Plain text privacy information
* /meetups
   *  Intro diagram
   *  Bar to select city
   *  Cities, contains events
      * Events under city
         * date
         * time
         * location
         * host pic
         * seats remaining
         * event link
* /meetups/:id
   * Individual event
      * Event details
         * date
         * time
         * location
         * city
         * link
         * seats available
      * Host details
         * picture
         * facebook
         * my story
      * Your info
         * Name
         * email
         * phone number
      * Sign Up button / Cancel button
      * Return to events button
* /oops
   * 404 page
      * link Home
      * email

### Logged out only
* /login
   * SessionForm
      * Sign In sentence
      * Email
      * Passcode
      * Button: Sign In
      * Button: Forgot Passcode
      * Button: Sign Up
* /signup
   * SessionForm
      * Sign Up sentence
      * Name
      * Email
      * Passcode(8)
      * Current City
      * Button: Sign Up
      * Button: Sign In

### Logged in only
* /profile
   * Sidebar
      * Future MeetUps
      * History
      * Account details
      * Sign up for MeetUps
   * Main body
      * Future MeetUps
      * Sign up for MeetUps if empty
* /profile/history
   * Sidebar
      * Future MeetUps
      * History
      * Account details
      * Sign up for MeetUps
   * Main body
      * Previous attended MeetUps
      * Sign up for MeetUps if empty
* /users/edit
   * Sidebar
      * Future MeetUps
      * History
      * Account details
      * Sign up for MeetUps
      * Apply to be host?
   * Main body
      * "Edit Account"
      * Personal Information
         * Nickname
         * First name
         * Last name
         * Email
         * Phone number
         * Home City
      * Passcode
         * 2x current password
         * 2x new password
      * unsub email
      * cancel account

### Hosts only
* /meetup/new
   * Sidebar
      * Host mandate
   * Main body
      * Event details
         * date
         * time
         * location
         * city
         * link
         * seats available
         * create meeting
* /meetup/edit
   * Sidebar
      * Host mandate
   * Main body
      * Event details
         * date
         * time
         * location
         * city
         * link
         * seats available
         * update meeting