## Dependencies
### backend: 
* Express.js - Node.js web app framework for server-side logic for handling HTTP requests, routing, and middleware.
* CORS - Node.js package allowing front-end app and server to run on two different local ports and send each other data.
* Firestore (and related packages) - allows us to communicate from our server to our real database once implemented.
### frontend:
* React.js - A JavaScript library for building flexible and efficient user interfaces. The core library behind our front-side of the app.
* Vite - Used for bundling and running the front-end application.
### development: 
* Jest - unit testing framework for JavaScript files.

***

## Packages
### backend/src:               
* /models - our business object representations with some local data logic and helper methods
  * Account.js (user account session. Stores things like preferences, saved courses, friends)
  * Course.js (course object. This data is mostly static barring student reviews and statistics)
  * Instructor.js (instructor object, also for storing reviews and making connections between 'Course' and 'Review' Objects)
  * Reviews.js (reviews with numerical and textual aspects, linked to both courses and instructors for sorting purposes).
* /services - covers the business logic (service) class and repository class related to specific business objects.
  * AccountService.js (handles the logic when interacting with Accounts, such as registration, adding friends, and writing reviews).
  * CourseService.js (handles the logic when interacting with Courses, such as adding reviews, calculating user data relations).
  * InstructorService.js (handles the logic when interacting with Instructors, such as adding reviews, calculating user data relations).
  * Reviews.js (handles the logic behind adding reviews and sorting through them).
* /data - covers the Database classes | dependencies: firestore and related packages
  * DatabaseInterface.js (an abstract set of methods that can be implemented by both the stub database and real database, when implemented) 
  * StubDatabase.js (a set of HashMaps which emulate how we plan to implement our storage in Firestore, our real database).
  * DummyCourseData.js (a method that writes hard-coded courses to a database used for testing).
### frontend/src/  |  dependencies: React.js, Vite
  * index.html (entrypoint for application) 
  * pageFolder/ stores the specific source code for a page on the site. each page folder follows the same structure) 
    * page.jsx (holds the general structure of components on this page)
    * page.css (holds the general styling rules for the page).
    * components (holds .jsx components used on the page)
    * assets (holds any non-source code files for the page, such as images).
 