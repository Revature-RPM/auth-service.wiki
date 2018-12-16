Listed below are the available endpoints for the `auth-service`

### Login
 * [POST] "/login"

### Register
 * [POST] "/auth/users"

###  Get All Users (needs an admin JWT):
 * [GET] "/auth/users"

### Get User By ID (needs an admin JWT):
 * [GET] "/auth/users/id/{id}"

### Get User By Username (needs an admin JWT):
 * [GET] "/auth/users/username/{username}"

### Get User By Email (needs an admin JWT):
 * [GET] "/auth/users/email/{email}"

### Update a User's Info (needs to have user JWT with matching username)
 * [PUT] "/auth/users"

### Delete a user (needs a user JWT)
 * [DELETE] "/auth/users"