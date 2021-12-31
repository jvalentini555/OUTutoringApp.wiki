## Allows administrators to add for tutoring when tutors create sessions or when students reserve them, or removes the class from being able to be created and removes existing sessions. Also sends a notification if existing sessions are removed.

Assumptions:
* The feature is only available to administrators
* The user will be prompted to confirm when removing a course to avoid accidentally deleting a course
* Added courses will be added to the database, if not already existing, and will be made available for use by tutors and students
* Removed courses are only removed from use by students and tutors but will remain in the database.

Outcome: courses can be added or removed from use by students and tutors so that when course offerings differ by semester, administrators can change the relevant courses to avoid confusion by students and tutors.
