Welcome to the `auth-service` wiki!

# Objective

The objective of the `auth-service` is to handle all CRUD functionality for users of the RPM application. It utilizes Spring Security to check if the user has a valid JSON Web Token (JWT) in an HTTP Authorization header. If a valid JWT is present, they will be allowed to access this service. Otherwise, they will be given a `401 Unauthorized` status code. The controller of this service will contain all of the endpoints for updating, registering, and deleting users.

# Complete and Incomplete Functionality

The following is a list of tasks that need to be completed, the items that are checked have been completed:

- [x] Block endpoints according to the user's authentication
- [x] Block endpoints according to user's role
- [x] Create endpoints for finding, editing, creating, and deleting users (not admin)
- [ ] Create endpoint for finding users by role (admin)
- [x] Create endpoint for changing role (admin)

# Spring Security

The `project-service` employs Spring Security which allows us to restrict endpoints based on whether a user possesses a JSON Web Token (JWT) in the Authorization Header of the request. More information on Spring Security can be found [here](https://github.com/Revature-RPM/auth-service/wiki/Spring-Security).

# Embedded H2 Database

The `auth-service` contains an embedded H2 Database that holds all of the user information. The dependencies for this functionality are contained in the `pom.xml`. Any default users should be inserted into the database from the `data.sql` file located in the `src/main/resources` folder.
![AuthService ERD](https://i.ibb.co/k297VSm/Capture.png)