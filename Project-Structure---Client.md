# Client
## File system:
* node_modules/
  * dependencies installed by npm install. Do not add to git
* public/
  * public files served to the client, most notably index.html and bundle.js, but also image files both original and uploaded
* src/
  * Components/
    * React components, each subfolder consisting of one component, or one small group of components, with a single css file local to them
  * map/
    * The map component
  * Services/
    * Service classes that talk to the server API
  * Autocomplete.js
    * autocomplete function for text fields
  * index.js
    * Sets up the BrowserRouter and the routes. Entry point
  * widgets.js
    * Collection of small components, currently only Alert

## Dependencies: 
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

