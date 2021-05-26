Handles all requests for a user, in particular logging in and updating user information. User controller contains the following methods:

>### public ResponseEntity<User> logIn(@RequestBody User request) 
> > Handles the log in attempt by a user. Will receive a post request to the url `http://localhost:8080/api/login` and then process the request into a User pojo. This pojo will only contain the `username` and `password` fields, which will then be read and attempt to log in. Will return a ResponseEntity with an `HttpStatusCode = 200` as well as the users data, and a `HttpStatusCode = 401` if log in was unsuccessful.
> ### public ResponseEntity<User> createUser(@RequestBody User user)
> > Attempts to create a user based on the entered user. If an error occurs, will return a 'HttpStatusCode = 401' and a 'HttpStatusCode = 200' if successful. Checks for pre-existing users as well as null entry fields.
>### public ResponseEntity<User> findUserByUsername(@RequestParam String username)
> > Attempts to find a user in the db collection for users with the given username. If they cannot be found, will return a 'HttpStatusCode = 401', and a 'HttpStatusCode = 200' otherwise.
>### public ResponseEntity<User> update(@RequestBody User user)
> > Attempts to find a user and update their information with the new user body recieved as a request. Will always return a 'HttpStatusCode = 200'.