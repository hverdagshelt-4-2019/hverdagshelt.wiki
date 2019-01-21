# Client
Dependencies: 
* React with react-simplified and Webpack (not react-create-app)
  * Making Components for distinct objects in HTML with their own state
  * react-simplified lets you be lazy about setState
  * BrowserRouter lets you change pages on a onepage site in a natural way, with history
  * Webpack compiles client app into a single bundle.js that's loaded by index.html
* Bootstrap
* Material UI
  * both are collections of css/stylings/components for html
* Axios
  * Easy fetching
* Jquery
  * Various things. 
* Babel
  * Transpiling JS to a version the browser can read
* Flow, prop-types
  * Type-checking for development
* CSS loader and Style loader
  * Divide css up into several local-scope files instead of one global mess.
* google-map-react, chart.js
  * Specialized components
* Jest, babel-jest, Enzyme
  * Testing frameworks

# Server
Dependencies: 
* Babel
* Express, body-parser, express-file-upload
  * Basic server that lets you define REST requests and middleware functions. 
  * Body-parser is middleware that parses bodies in HTTP requests.
  * express-file-upload to upload images to server
* mysql2
  * mysql API for js
* lodash
  * used for deep object merging in config.js
* path
  * system-independent path joining and navigation
* nodemailer
  * sending emails from js
* jsonwebtoken
*  web tokens for authentication
* argon2
  * safe password hashing
* fs for file loading for loading certificate and sql files for testing
* nodemon
  * monitors and reruns server on file change during development
* node-fetch for server tests
* jest for tests