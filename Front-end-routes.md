# Frontend Routes
Our components are organized as follows:

* Root
   * App
      * NavBar
      * (main component goes here)
      * Footer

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
* /feed
   * ChirpIndex
      * ChirpIndexItem
* /users/:userId
   * ProfileComponent
   * ChirpIndex
      * ChirpIndexItem
* /chirps/new
   * ChirpForm
* /chirps/:chirpId
   * ChirpShow
* /chirps/:chirpId/edit
   * ChirpForm