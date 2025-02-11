# YorkU Student Scheduler Wiki
***
## Overview
This repository contains the implementation of a Course Schedule Builder for York University students. The system allows students to plan and register for courses based on their availability, academic progress, and personal preferences. The project is split into frontend and backend components with a focus on full-stack development.
***
## Packages & Dependencies
### /backend/src
  packages:
    models domain specific objects
    database
    services
    controllers
    services
    routes
  dependencies:
    express
    cors?
    firebase
### /backend/src/
   packages:
     components
     services
   dependencies:
     axios
     react
***
/backend
  /src (all backend code)
    /models (domain specific business objects)
      course.js
      schedule.js
      account.js
      instructor.js
      review.js
    /database (database and database interfaces)
      databaseInterface.js 
      stubDatabase.js
      realDatabase.js
    /services
      accountServices.js
      reviewServices.js
    /controllers
      accountController.js
      reviewController.js
    /routes
      accountRoutes.js
      reviewRoutes.js
  app.js
/frontend
  /src
    /components
    /services
    webApp.js
    index.js
    server.js
***


      
   