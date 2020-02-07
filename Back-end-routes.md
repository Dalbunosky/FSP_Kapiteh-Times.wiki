# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* GET /api/users - returns the user/host information
* POST /api/users - sign up
* PATCH /api/users - edit account details
* DELETE /api/users - cancel account

### session

* POST /api/session - log in
* DELETE /api/session - log out

### Meetups

* GET /api/meetups - returns all meetups
* GET /api/meetups/:id - returns specific meetup
* POST /api/meetups - creates a meetup
* PATCH /api/meetups/:id - edits meetup, could be attendees or location
* DELETE /api/meetups/:id - remove meetup


## Future
### reviews

* POST /api/reviews - creates review

