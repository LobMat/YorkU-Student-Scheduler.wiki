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

##Packages
### backend: 
* Models - our business object representations used for simplified data manipulation and 
* * Account.js (user account session. Stores things like preferences, saved courses, friends)
* * Course.js (course object. This data is mostly static barring student reviews and statistics)
* * Instructor.js (instructor object, also for storing reviews and making connections between 'Course' and 'Review' Objects)
* * Reviews.js (reviews with numerical and textual aspects, linked to both courses and instructors for sorting purposes).
* 