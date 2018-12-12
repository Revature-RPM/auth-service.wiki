Listed below are the available endpoints for the Auth Service

### Login
 * [POST] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth

### Register
 * [POST] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth/users

###  Get All Users (needs an admin JWT):
 * [GET] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth/users

### Get User By ID (needs an admin JWT):
 * [GET] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth/users/id/{id}

### Get User By Username (needs an admin JWT):
 * [GET] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth/users/username/{username}

### Get User By Email (needs an admin JWT):
 * [GET] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth/users/email/{email}

### Update a User's Info (needs to have user JWT with matching username)
 * [PUT] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth/users

### Delete a user (needs a user JWT)
 * [DELETE] http://rpm-elb-996808586.us-east-1.elb.amazonaws.com/rpm-zuul/auth/users