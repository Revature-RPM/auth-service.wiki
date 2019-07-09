Listed below are the available endpoints for the `auth-service` as well as inputs, outputs, and exceptions

# Login
 * **[POST] "/auth/login"**
### INPUT
>          {
>             "username": String,
>             "password": String
>          }
### OUTPUT
>         Header {
>             jwt
>         }
>         Body {
>             "id": Integer,
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }

# Register
 * **[POST] "/auth/users"**
### INPUT
>         {
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }
### OUTPUT
>         {
>             "id": Integer,
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }
### EXCEPTIONS
>         {
>             409
>             That username or email already exists
>             time 
>         }
#  Get All Users 
 * **[GET] "/auth/users"**
 * needs an admin JWT
### INPUT 
>        (nothing)
### OUTPUT 
>        List<AppUser> {
>            "id": Integer,
>            "firstName": String,
>            "lastName": String,
>            "email": String,
>            "username": String,
>            "password": String,
>            "role": String
>        }
>        (this will gives a list of all users)

# Get User By ID 
 * **[GET] "/auth/users/id/{id}"**
 * needs an admin JWT
### INPUT 
>        {id}
### OUTPUT
>        {
>            "id": Integer,
>            "firstName": String,
>            "lastName": String,
>            "email": String,
>            "username": String,
>            "password": String,
>            "role": String
>        }
### EXCEPTIONS
>        {
>            404
>            There is no user with that id
>            time
>        }

# Get User By Username 
 * **[GET] "/auth/users/username/{username}"**
 * needs an admin JWT
### INPUT
>         {username}
### OUTPUT
>         {
>             "id": Integer,
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }
### EXCEPTIONS
>         {
>             404
>             There is no user with taht id
>             time 
>         }

# Get User By Email
 * **[GET] "/auth/users/email/{email}"**.
 * needs an admin JWT
### INPUT
>         {email}
### OUTPUT
>         {
>             "id": Integer,
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }
### EXCEPTIONS
>         {
>             404
>             There is no user with that id
>             time 
>         }

# Update a User's Info 
 * **[PUT] "/auth/users"**
 * needs to have user JWT with matching username
### INPUT
>         {
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }
### OUTPUT
>         {
>             "id": Integer,
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }

# Update a User to ADMIN
 * **[PUT] "/auth/users/id**
 * needs to have a admin JWT
### INPUT 
>         {
>             "id": Integer,
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }
### OUTPUT
>         {
>             "id": Integer,
>             "firstName": String,
>             "lastName": String,
>             "email": String,
>             "username": String,
>             "password": String,
>             "role": String
>         }
### EXCEPTIONS
>         {
>             404
>             User with id: id, not found
>             time 
>         }

# Delete a user 
 * **[DELETE] "/auth/users"**
 * needs a user JWT
### INPUT
>         {id}
### OUTPUT
>         200
### EXCEPTIONS
>         {
>             404
>             User with the id: {id} not found
>             time
>         }
>         or
>         {
>             404
>             User with the id: {user with id} does not exists
>         }

# Check to see if email is in use
 * **[GET] "/auth/users/emailInUse/{email}**
### INPUT
>         {email}
### OUTPUT 
>         if not in use
>             \emailIsInUse\ : false
>         if in use 
>             \emailIsInUse\ : true

# Check to see if username is available 
 * **[GET] "/auth/users/usernameAvailable/{username}**
### INPUT
>         {username}
### OUTPUT
>         if available
>             \usernameIsAvailable\ : true 
>         if not available
>             \usernameIsAvailable\ : false 