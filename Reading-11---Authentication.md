## Securing Passwords
- Don't save passwords in Plain Text, duh!
- Storing passwords as a simple hash is not secure; computers are fast enough to iterate through billions of potential passwords quickly.
- A fixed **Salt** (extra bits attached to a password before it goes through hashing) isn't completely secure. If someone gains access to your source code they will most likely gain access to your static/fixed Salt string. This is also not secure even if you were to create a unique Salt value for every user.
- Hashing in general was not meant for use with password storage.
- ***Bcrypt*** is a specific hash function that was designed to be `SLOW`. The benefit is that a user will not notice the time difference since a simple string is being run through the slower process, but a hacker trying to process billions of potential passwords will now have to spend a significant amount of time and CPU to run through their list at considerable cost and time. IT also utilizes a per-user Salt for each hash to eliminate the risk of *rainbow tables* (tables of resolved passwords and associated hashes). *Log-rounds* is the number of times Bcrypt will run the password through the hashing function. Add additional rounds to make it more secure or to offset significant gains in computer power.

## Basic Access Authentication
- Basic Access Authentication is a method for an HTTP User Agent (browser, app) to provide a username and password when making a request.
- In the HTTP Header it looks like `Authentication: Basic <encoded username:password>`. The username and password is separated by a colon and run through a base64 encoding before added to the header.
- This mechanism does not provide security, values are encoded only for transport purposes so this is usually used in tandem with HTTPS to add a level of security.

## JSON Web Tokens (JWT)
- An open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. These objects can be trusted because they are *signed* with either a secret or a public/private key-pair.
- **Signed Tokens** can verify the integrity of the *claims* contained within it.
- **Authorization**: Common use of JWT is to verify a user's actions after they have signed in. Subsequent requests after sign-in include the JWT. JWT has low overhead and can be used across many domains.
- **Information Transfer**: JWT is also popular with sending information to ensure that info received has come from the trusted party that has signed it.