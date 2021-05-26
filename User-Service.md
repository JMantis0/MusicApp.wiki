A service for handling all user services. Contains:
> ### public User logIn(User user)
> > Takes a user and attempts to find the user in the database by searching for username and password. 
> > Returns the user if they exist, null if they do not.
> ### public void createUser(User user)
> > Takes a user and adds them to the database.
> > Returns nothing
> ### public User findbyUsername(String username)
> > Takes a username and attempts to grab the user from the repository with the given username.
> > Returns the user if found, null if no such user with the given username was found.
> ### public User updateUser(User user)
> > Takes a user and attempts to find and update the user using the username in the repository to the updated inputted user data.
> > Returns the updated user if such a user was found and updated, null otherwise
***
## IUserService
> An interface for the UserService.
