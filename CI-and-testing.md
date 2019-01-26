We use Jest for testing.

For CI we use [Travis](https://travis-ci.org/hverdagshelt-4-2019/hverdagshelt), which runs the tests.

Travis pushes Jest coverage for the server to [Coveralls](https://coveralls.io/github/hverdagshelt-4-2019/hverdagshelt)

We made tests for both backend and frontend, to test methods and Components work as intended.

For backend we wrote tests for the server REST services and dao as a whole. We do this by doing fetches and checking responses (for example, getting back a list of tickets, or getting a 401 Unauthorized or 403 Forbidden). These tests run against a separate database (aleksjoh by default, but can be changed in private.config.js) and not an injected mock database, though this could be done as well in the future. 

These tests run a script to set up the database and expected test data, so **do not** run tests on a production database. 

Some requests were harder to test, for example uploading of images, and weren't prioritized.
