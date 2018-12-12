# Exceptions
### UserNotFoundException
* Thrown when trying to update or delete a user and the id does not match any id found in the H2 database
### UserCreationException
* Thrown when a user attempts to register with a username or email that has already been used