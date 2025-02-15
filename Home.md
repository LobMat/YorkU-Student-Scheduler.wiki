# YorkU Student Scheduler Wiki
***
## Overview
This repository contains the implementation of a Course Schedule Builder for York University students. The system allows students to plan and register for courses based on their availability, academic progress, and personal preferences. The project is split into frontend and backend components with a focus on full-stack development.
***

## Dependencies
### backend: 
* Express.js - Node.js web app framework for server-side logic for handling HTTP requests, routing, and middleware.
* CORS - Node.js package allowing front-end app and server to run on two different local ports and send each other data.
### frontend:
* React.js - A JavaScript library for building flexible and efficient user interfaces. The core library behind our front-side of the app.
* Vite - Used for bundling and running the front-end application.
### development: 
* Jest - unit testing framework for JavaScript files.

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
* /data - covers the Database classes.
  * DatabaseInterface.js (an abstract set of methods that can be implemented by both the stub database and real database, when implemented) 
  * StubDatabase.js (a set of HashMaps which emulate how we plan to implement our storage in Firestore, our real database).
  * DummyCourseData.js (a method that writes hard-coded courses to a database used for testing).