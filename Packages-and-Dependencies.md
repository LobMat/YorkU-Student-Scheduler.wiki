# ITERATION 1

## Dependencies
### frontend:
* React.js - A JavaScript library for building flexible and efficient user interfaces. The core library behind our front-side of the app.
* Vite - Used for bundling and running the front-end application.
### backend
* node.js - the framework used to develop all of the backend, allowing the use of other libraries (node modules)
* express.js - web application framework providingn api communication features so our backend can communicate with our web application
* cors - allows server and frontend to be hosted on two different ports. current only crucial for running the application in developer mode.
* path - built in node library for specificying file path names.
### development: 
* Jest - unit testing framework for JavaScript files.
* pkg - used for compiling our application into executable files.

## Packages
### application/&nbsp;&nbsp;&nbsp;(contains source code, test files, and libraries)
&nbsp;&nbsp;&nbsp;**node_modules/ [contains all libraries]**

&nbsp;&nbsp;&nbsp;**runnable**/&nbsp;&nbsp;&nbsp;(contains compiled, executable files which run the entire application on one port)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*iter1-linux* [linux executable file]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*iter1-macos* [mac executable file]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*iter1-windows* [linux executable file]\
&nbsp;&nbsp;&nbsp;**backend/src/**&nbsp;&nbsp;&nbsp; -&nbsp;&nbsp;&nbsp; dependencies: Node.js, express.js, cors, path\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*server.js* [file containing the server executable]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*models/...* [folder containing business object classes (*Account.js, Course.js, Review.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*database/...* [folder containing database interface and stub implementation classes (*StubDatabase.js, DatabaseInterface.js, ...)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*repositories/...* [folder containing repository business layer for service communication with database. (*accountRepository.js, courseRepository.js, reviewRepository.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*services/...* [folder with classes containing business logic for a respective model (*AccountService.js, CourseService.js, ReviewService.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*controllers/...* [classes which controls the operations for frontend api requests for a respective model (*AccountController.js, CourseController.js, ReviewController.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*routers/...* [contains the api routes for each controller which are publicly accessible to the frontend webapp to make requests to(*accountRouter.js, courseRouter.js, reviewRouter.js*)]\
&nbsp;&nbsp;&nbsp;**frontend/src/**&nbsp;&nbsp;&nbsp; -&nbsp;&nbsp;&nbsp; dependencies: React.js, Vite\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*App.jsx* [container for the entire webapp]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*assets/...* [static files used on webpage, such as images]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*logic/...* [React/Browser logic (*BrowserStorage.js, CustomEffects.js, CustomStates.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pages/...* [React files containing pages, and possible subfolders for components on those pages and CSS stylesheets used on that page.]

# ITERATION 2

## Dependencies
### frontend:
* React.js - A JavaScript library for building flexible and efficient user interfaces. The core library behind our front-side of the app.
* Vite - Used for bundling and running the front-end application.
### backend
* node.js - the framework used to develop all of the backend, allowing the use of other libraries (node modules)
* express.js - web application framework providingn api communication features so our backend can communicate with our web application
* cors - allows server and frontend to be hosted on two different ports. current only crucial for running the application in developer mode.
* path - built in node library for specificying file path names.
* pg - postgresql database interface for Node JS
### development: 
* Jest - unit testing framework for JavaScript files.
* pkg - used for compiling our application into executable files.

## Packages
### application/&nbsp;&nbsp;&nbsp;(contains source code, test files, and libraries)
&nbsp;&nbsp;&nbsp;**node_modules/ [contains all libraries]**

&nbsp;&nbsp;&nbsp;**runnable**/&nbsp;&nbsp;&nbsp;(contains compiled, executable files which run the entire application on one port)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*iter1-linux* [linux executable file]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*iter1-macos* [mac executable file]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*iter1-windows* [linux executable file]\
&nbsp;&nbsp;&nbsp;**backend/src/**&nbsp;&nbsp;&nbsp; -&nbsp;&nbsp;&nbsp; dependencies: Node.js, express.js, cors, path\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*server.js* [file containing the server executable]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*models/...* [folder containing business object classes (*Account.js, Course.js, Review.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*database/...* [folder containing database interface and stub implementation classes (*StubDatabase.js, DatabaseInterface.js, ...)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*repositories/...* [folder containing repository business layer for service communication with database. (*accountRepository.js, courseRepository.js, reviewRepository.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*services/...* [folder with classes containing business logic for a respective model (*AccountService.js, CourseService.js, ReviewService.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*controllers/...* [classes which controls the operations for frontend api requests for a respective model (*AccountController.js, CourseController.js, ReviewController.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*routers/...* [contains the api routes for each controller which are publicly accessible to the frontend webapp to make requests to(*accountRouter.js, courseRouter.js, reviewRouter.js*)]\
&nbsp;&nbsp;&nbsp;**frontend/src/**&nbsp;&nbsp;&nbsp; -&nbsp;&nbsp;&nbsp; dependencies: React.js, Vite\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*App.jsx* [container for the entire webapp]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*assets/...* [static files used on webpage, such as images]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*logic/...* [React/Browser logic (*BrowserStorage.js, CustomEffects.js, CustomStates.js*)]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pages/...* [React files containing pages, and possible subfolders for components on those pages and CSS stylesheets used on that page.]


 

 
