The site can use https at all times, making communication secure. We cannot set this up properly however without a CA certificate, which requires a proper domain. Once a domain has been secured, adding a CA certificate should be trivial. Without one, browsers will show users a page complaining about the site not being safe, and might refuse entry altogether.

Passwords are hashed by argon2id, one of the most secure password hashing algorithms as of 2019, using 64 byte hash and 64 byte salt, timecost 3, memorycost 4096.

Passwords are a minimum of 8 characters, but no other demands have been decided upon, since we find them to be annoying and mostly useless.

Login state is maintained through tokens, which are signed using among other things user id and user email. The server (and only the server) can then unsign these when they are sent with requests, and check that the user does indeed have the privilege required for a given request.

API requests with any sensitivity ensure you're using a valid token before continuing, so even a fake or modded client cannot access sensitive information without privilege.

We have focused on OWASP 2013 punkt 1 and 3, being SQL Injection and XSS respectively. To guard against SQL Injection, we use prepared statements for every dao call, which escapes all parameters so user data cannot be executed.
We have used React for the frontend, which is secured against Cross Site Scripting (XSS) in most cases. It should be noted that there are ways to perform XSS attacks against React code, but this is only if there has been used "dangerouslySet InnerHTML" properties or if there are props an attacker is allowed to define. We've therefore avoided these.

To test security, we've mainly done manual testing against pages where it's common to find mistakes. We've also used a tool called "owasp-zap" that scans a website for known risks. This tool found nothing of consequence.

Another security measure we've employed is securing critical info such as database passwords. These are stored in a private config file (private.config.js) local to the server. This file is not synced with git and is to be kept local.

There is also an API key used in the front-end, which means it's possible to dig it out of the source code. To make sure this key isn't misused, we've added a restriction so it can only be used from the server's IP, making it useless for others. 

