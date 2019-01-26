
Full compilation:

copy example_private.config.js and name the copy private.config.js

Fill in all the fields (between the quotes) in private.config.js, keeping the quotes

Run the following: 



git clone https://github.com/hverdagshelt-4-2019/hverdagshelt/;

cd hverdagshelt/client;

npm install;

npm run build-prod;



cd .. ;



cd server;

sudo npm install -g node-gyp; 

npm install;

cd sslcert;

./ssl_setup.sh;

sudo npm run start-prod;
