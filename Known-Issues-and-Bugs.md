# Bugs

**1.** To manipulate edit user profile information, the user’s current password has to be entered. The test-user is not able to edit profile information because of the 8 character constraint put on the password. Since test-user’s password is only 4 letters, the save button never becomes available for the user to save the edited profile information. A work-around is to register a new user (they have to have at least 8 characters for password to register so this bug will not occur) or change the hard coded password. As of now the embedded user data is created in the data.sql file in the `auth-service`.

Current Solution: Change the test-user password within the data.sql file. 