## Definitions:
**Ticket:** A complaint about a problem/fault/shortcoming registered by a user of the website.

**Company:** The company set as to have responsibility for fixing the problems described in the ticket assigned to it.

**Commune:** The commune in which a tickets problem/fault/shortcoming is located.

**Followed Communes:** A followed commune is a commune of interest to a user. When logged in, a user will be able to see all tickets/event registered in it's followed communes. A user can follow as many communes as he/she likes unless the user is registered as company/admin/publicworker.

**Authorization token:** An encrypted "token" stored in localStorage on a users computer  after login. Contains information about the user that is used by the server when handling requests.

**User:** A registered user who is not an admin, public worker or a company employee.

**Company:** In this context, a company refers to a user registered as a company employee. They use the system to see tickets their company has responsibility over.

**Public worker:** Public worker refers to a government employee of a single commune of employment.

**Admin:** A user registered in the system as an administrator. An admin will have higher privileges than other users.

## Get-requests:
* **get '/level':** Takes authorization token of a logged in user, and returns their administrative level, id, and the name of their work-commune or company if they're a worker.
* **get '/user':** Takes authorization token from a logged in user to return it's user information (id, email, username)
* **get '/ticket/:id':** Takes in a ticket id to return information about the ticket (Title, description, submitter-information, image-url, coordinates, responsible commune name, company name (if a company has been specified), status, submission time, completion time if problem is solved, category)
* **get '/tickets':** Takes an authorization token, if available, and returns a list containing all tickets registered in a users desired communes. If a user is not logged in, all tickets will be returned.
* **get '/ticketsMap/:commune':** Takes an authorization token and a commune as a parmeter. If there is no token it will return a list of all tickets in the commune sent as a parmameter. If the token is valid it will return a list of all tickets in the commune tied to that user.
* **get '/ticketsByUser':** Takes authorization token from a logged in user to return all tickets registered by said user.
* **get '/event/:id':** Takes in a event-id to return information about the event (Title, description, image-url, date and time, commune where the event is taking place, category)
* **get '/events':** Takes a authorization token, if available, and returns all events from the logged in users desired communes. If no user is logged in, all events from all communes will be returned.
* **get '/ticketcat':** Returns a list of all available categories a ticket can be registered under.
* **get '/eventcat':** Returns a list of all available categories an event can be registered under.
* **get '/communes':** Returns a list of all communes available for receiving tickets.
* **get '/users':** Takes an authorization token to make sure the logged in user has an administrative level of admin. If that's the case, a list of all users who are not registered as admin, company or public worker will be returned. (id, email, username)
* **get '/admins':** Takes an authorization token to make sure the logged in user has an administrative level of admin. If that's the case, a list of all users registered as admin will be returned. (id, email, username)
* **get '/publicworkers':** Takes an authorization token to make sure the logged in user has an administrative level of admin. If that's the case, a list of all users registered as public workers will be returned. (id, email, username, commune of employment)
* **get '/followedCommunes':** Takes an authorization token from logged in user and returns all communes "followed" by said user.
* **get '/unfollowedCommunes':** Takes an authorization token from logged in user and returns all commune not "followed" by said user.
* **get '/communeByCoordinates/:lat/:lng':** Takes in a set of coordinates (lat, lng) and makes a request to google. Google then returns a dataset from which we extract the commune name and county in which the coordinates are located.
* **get '/comments/:ticket_id':** Takes in the id of a chosen ticket to return all it's registered comments. (comment text, submitters username, comment id)
* **get '/tokenValid':** Takes in a authorization token and verifie it. If the token is valid, the request returns a sttus 200. In case of an invalid token, a status 418 is returned.
* **get '/ticketAmountNationally':** Gets the number of all tickets ever published. 
* **get '/solvedTicketsNationally':** Gets the number of all tickets solved.
* **get '/getTicketAmountByCategoryNationally':** Gets the number of all tickets ever published in each different category.  
* **get '/getTicketAmountByMonthNationally':** Gets the number of all tickets ever published in each different month.
* **get '/ticketAmountLocally/:commune':** Gets the number of all tickets ever published in a certiain commune. A commune is needed in the request. 
* **get '/solvedTicketsLocally/:commune':** Gets the number of all tickets solved in a certain commune. A commune is needed in the request. 
* **get '/getTicketAmountByCategoryLocally/:commune':** Gets the number of all tickets ever published in each different category, in a certain commune. A commune is needed in the request. 
* **get '/getTicketAmountByMonthLocally/:commune':** Gets the number of all tickets ever published in each different month, in a certain commune. A commune is needed in the request. 
* **get '/image/:fileid':** Lets you fetch images from the /client/public/images/ folder, for the logo, and ticket-uploaded images. Used by img tags.
* **get '/*':** Whenever no other endpoint matches. If the request is for a file, it attempts to serve it from /client/public/. This serves bundle.js among others. If the request is not for a file, it will serve index.html, letting the React app load and parse the URL itself. For example, if the request is for "[server domain/ip]/ticket/15", this will serve index.html, which will request bundle.js. When bundle.js has loaded (and it will usually be cached) the react-app looks for a route, and should match "/ticket/:id" and render the component.
## Post requests:
* **post '/user':** Takes in a json object with information (email, username, password) about a new user and tries to create a new user with this information in the database. If successful, a confirmation email will be sent to the new user. If the user already exists, the request will return a status 422.
* **post '/login':** Takes in a josn object with login credentials from the login screen. The password is hashed, and with the username is used to find a matching pair in the database. If a match is found, a token containing the users id, email, administrative level and potential commune/company name will be created and returned.
* **post '/ticket':** Takes in a authorization token and a json object with information about the new ticket. The token is used to get the submitters id, and is sent to the database with the ticket information. (Submitter id, title, description, image url, coordinates, commune, category) 
* **post '/event':** Takes in an authorization token and a json object containing information about an upcoming event. The token is used to make sure the submitter of the event is a publicworker or admin as these are the only users who is authorized to register new events. If the correct user is logged in, a new event will be registered with the submitters id and the information in the json object. (Title, description, time, commune, submitter id, category, image url) 
* **post '/comment/:id':** Takes in an authorization token and a json object containing informatio about a comment. (Ticket id, description). Together wih this information, the username and id of the submitter is sent into the database and makes a new comment on the chosen ticket.
* **post '/eventcat':** Takes in an authorization token and a json object containing information about a new event category. The token is used to make sure an admin is logged in and  tries to create a new category. If successful, a new category to register events under is created in the database.
* **post '/ticketcat':** Takes in an authorization token and a json object containing information about a new ticket category. The token is used to make sure an admin is logged in and tries to create a new category. If successful, a new category to register tickets under is created in the database. 
* **post '/admin':** Takes in an authorization token and a json object containgin user information about a existing user. The token is used to make sure an admin is making the request. If successful the user in the object will be added to the list of administrators in the database.
* **post '/company':** Takes in a authorization token and a json object containing information about a new company. If the user logged in is a public worker of admin, the user in the object will be aded to the list of companies together with the company name.
* **post '/publicworker':** Takes in an authorization token and a json objet containing information about a existing user. If the logged in user is admin, the user in the object will be added to the list of public workers in the database together with the users commune of employment.
* **post '/followCommune/:commune':** Takes in a authorization token and a json object conatining a commune name. If a user is logged in, the token provides us with it's id, and together with the commune name it's added that users list of followed communes in the database.
* **post '/image:'** Takes in a authorization token and a formdata with ticket id and a file. Then it takes the the id of the ticket + image name to create a unique file name and then stores the image on the server side in a folder called images. Then it takes the name it is saved under in the images folder and updates the image column in the ticket with id in the database.
* **post '/imageEvent:'** Takes in a authorization token and a formdata with event id and a file. Then it takes the the id of the event + image name to create a unique file name and then stores the image on the server side in a folder called images. Then it takes the name it is saved under in the images folder and updates the image column in the event with id in the database. 
## Put requests:
* **put '/forgotPassword/:email':** Takes in an email and changes the password for the user. The new password is randomly generated and sent to the user's email.
* **put '/ticketedit/:id':** Takes in and id and uses it to edit a specific ticket. The new ticket data is sent via req.body. A token is also sent to make sure that the original poster of the ticket is the one doing the call
* **put '/usermail/:email':** Takes in an email and uses it to edit the user's mail. A token must also be sent, so that the server knows which user to edit. If this is done succssfully, an email will be sent to the new email.
* **put '/username:** Takes in a token and req.body to change a user's username.
* **put '/userpass:** Takes in a token and req.body to change a user's password. The server will also check that the password consists of at least 8 characters
* **put '/event/:id':** Takes in an id and uses it to edit a specific event. A token must be sent to ensure the user is either and admin or a public worker. A req.body must also be sent for the server to update the event with new data.
* **put '/ticketstatus/:ticket_id:** Takes in a ticket id and uses it to edit the status of a specific ticket. The user requesting this must be a public worker and therefore a token is sent in to ensure this. The new status is sent via req.body.
* **put '/ticketcomp/:ticket_id:** Takes in a ticket id and uses it to set a responsible company for a specific ticket. The user requesting this must be either an admin or a public worker, so a token must be sent to confirm this.

## Delete requests:
* **delete '/unfollowCommune/:commune:** Takes in a commune and removes it from the users followed communes. The token is used to determine which user wants to unsubscribe from the commune.
* **delete '/ticket/:id':** Takes an id and uses it to delete a ticket. A token has to be sent as well to ensure that the user doing the call is either an admin or a public worker.
* **delete '/user/:email':** Takes in an email and deletes the user with said email in the database. A token is also sent to ensure that the user doing the call is an admin.
* **delete '/event/:id':** Takes in an id and uses it to delete an event. A token is also sent in to make sure it's an admin or a public worker that is trying to delete the event.
* **delete '/ticketCategory/:name:** Takes in a name and uses it to delete a ticket category. A token must also be sent to ensure the user is an admin.
* **delete '/happeningCategory/:name:** Takes in a name and uses it to delete an event category. A token must also be sent to ensure that the user is an admin.