An example transmission and attempted tampering of a JSON Web Token (JWT).

**Alice**:
- Creates a JWT to transmit to Bob
- *Header* - details about the token
- *Payload* - data to be transmitted
- *Signature* - `hash(encode(header) + '.' + encode(payload), SECRET)` This takes an encoded copy of the header and payload concatenated together and creates a hash of the whole thing based on the SECRET. It looks like the content that is hashed to become the signature can vary depending on the user, some look like they prefer to only hash the payload rather than the header and payload.

**Mallory**:
- Has intercepted the JWT
- Creates a change to the payload
- Is not able to generate a valid signature because she does not know the SECRET that Alice used to create the signature hash string.

**Bob**:
- Receives the token and knows the SECRET Alice used
- Uses the SECRET to create a hash string of the encoded header and payload just like Alice did.
- This new hash string is compared to the signature of the JWT (which is also hash string) to make sure that the contents of the header and payload have not been changed. If there is a difference in the two hash strings, someone made a change to the token and was not able to generate a matching/valid signature. That token would be considered invalid.

Because JWTs are not concerned with secure encryption, nothing sensitive should ever be included in a JWT. They rely on HTTPS to encrypt and decrypt the JWT during transmission to avoid interception. If someone were able to gain access to a JWT, they could use it to impersonate another user. This is why it is important to include some sort of expiration property in the payload to limit the window in which a person would be able to impersonate another user.