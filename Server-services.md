## Definitions:
**Ticket:** A complaint about a problem/fault/shortcoming registered by a user of the website.

**Company:** The company set as to have responsibility for fixing the problems described in the ticket assigned to it.

**Commune:** The commune in which a tickets problem/fault/shortcoming is located.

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
* **get '/ticketsMap/:commune':** @brage will do this.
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
* **get '/comments/:ticket_id':** 
* **get '/tokenValid':** 
* **get '/ticketAmountNationally':** Gets the number of all tickets ever published. 
* **get '/solvedTicketsNationally':** Gets the number of all tickets solved.
* **get '/getTicketAmountByCategoryNationally':** Gets the number of all tickets ever published in each different category.  
* **get '/getTicketAmountByMonthNationally':** Gets the number of all tickets ever published in each different month.
* **get '/ticketAmountLocally/:commune':** Gets the number of all tickets ever published in a certiain commune. A commune is needed in the request. 
* **get '/solvedTicketsLocally/:commune':** Gets the number of all tickets solved in a certain commune. A commune is needed in the request. 
* **get '/getTicketAmountByCategoryLocally/:commune':** Gets the number of all tickets ever published in each different category, in a certain commune. A commune is needed in the request. 
* **get '/getTicketAmountByMonthLocally/:commune':** Gets the number of all tickets ever published in each different month, in a certain commune. A commune is needed in the request. 


