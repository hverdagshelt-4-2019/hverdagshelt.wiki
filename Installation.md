Compile bundle.js:
```
cd client;
npm install;
npm run build-prod;
```

Set up server:

copy example_private.config.js and name the copy private.config.js

Fill in all the fields (between the quotes) in private.config.js, keeping the quotes

If https is desired, edit /server/src/index.js and change
`let isProd = false;`
to say
`let isProd = true;`

Set ports in private.config.js, and set up forwarding so calls to port 80 go to the first port, and calls to port 443 go to port 8080

Get a valid CA certificate

NOTE: Argon2, the module used for hashing, needs python installed to run. To install run this command:
```
npm --add-python-to-path i -g windows-build-tools
```

Run the following to set up the server's dependencies: 

```
cd server
sudo npm install -g node-gyp; 
npm install;
cd sslcert;
./ssl_setup.sh;
```
To start the server, run the following:
```
cd server;
npm run start-prod
``` 