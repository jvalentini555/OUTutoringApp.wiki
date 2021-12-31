## Allows admins to add new tutors, manage roles, and user permissions.

Assumptions:
* Only admins will be able to access this page (401/403 error should be thrown by the backend if the role is not admin).
* Permissions are based on the user roles.
* Admins can make any student a tutor role in case the student starts working as tutor.

Outcome: Changes the user identity of the user, and based on the change in the identity, permissions of the user are changed.
