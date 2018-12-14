Welcome to the auth-service wiki!
# Objective
The objective of the Auth Service is to handle all CRUD functionality for the user. It utilizes Spring Security to check if the user has a validation token in the header. If a token is present, they will be allowed to access this service. Otherwise, they will be given a '401 Unauthorized' status code. The controller of this service will contain all of the endpoints for updating, registering, and deleting users.
There are a few things that still need to be done. Following is a list of tasks that need to be completed. The items that are checked have been completed.
- [x] Block endpoints according to the user's authentication
- [x] Block endpoints according to user's role
- [x] Create endpoints for finding, editing, creating, and deleting users (not admin)
- [ ] Create endpoints for finding, editing, creating, and deleting admins

# Spring Security
The Auth Service employs Spring Security which allows us to restrict endpoints based on whether or not the use has a JWT (JSON Web Token) in the Authorization Header of the request. The list of endpoints can be found [[HERE|Endpoints]].
# Embedded H2 Database
The Auth Service contains an embedded H2 DB that holds all of the user information. The dependencies for this functionality are contained in the pom.xml. Any default users should be inserted into the database from the data.sql file located in the src/main/resources folder.
![AuthService ERD](https://i.ibb.co/k297VSm/Capture.png)