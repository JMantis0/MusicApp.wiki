# Controllers

***

## User Controller

***

Handles all requests for a user, in particular logging in and updating user information. User controller contains the following classes:
>### public ResponseEntity<User> logIn(@RequestBody User request) 
> > Handles the log in attempt by a user. Will receive a post request to the url `localhost:8080/api/attempt_login` and then process the request into a User pojo. This pojo will only contain the `username` and `password` fields, which will then be read and attempt to log in. Will return a ResponseEntity with an `HttpStatusCode = 200` as well as the users data, and a `HttpStatusCode = 401` if log in was unsuccessful.