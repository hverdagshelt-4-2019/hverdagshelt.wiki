The site should use https at all times, making communication secure

Passwords are hashed by argon2id, one of the most secure password hashing algorithms as of 2019, using 64 byte hash and 64 byte salt, timecost 3, memorycost 4096.

Passwords are a minimum of 8 characters, but no other demands have been decided upon, since we find them to be annoying and mostly useless.

Login state is maintained through tokens, which are signed using among other things user id and user email, so tokens should be a safe way to identify incoming requests.

API requests with any sensitivity ensure you're using a valid token before continuing, so even a fake or modded client cannot access sensitive information without privilege.