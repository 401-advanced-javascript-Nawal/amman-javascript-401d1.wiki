# User Modeling
1. ** Modern web applications need to model sensitive information about their users.**
2. ** When a users provides an applications with sensitive information, they are trusting that it will not be leaked are misused. **
3. ** This means that it is a developers responsibility to store that information responsibly. Some information, like emails, user names, and addresses can be stored in plain text, as long as the database is password protected and/or behind a firewall.**
4. ** Other information, like a users password, should be encrypted using a hashing algorithm before it is ever stored. this prevents anyone (including developers with database permissions) from ever getting access to their password. **
5. ** Safely using a second model will ensure that no users will accidentally (or maliciously) get access to sensitive information.**

# Cryptography
_1. Cryptography is the science which studies methods for encoding messages so that they can be read-only by a person who knows the secret information required for decoding, called the key._
_2. it includes cryptanalysis, the science of decoding encrypted messages without possessing the proper key, and has several other branches._

# Hash Algorithms
### A Cryptographic Hash Algorithm takes a piece of data and produces a hash that is deliberately difficult to reverse. If identical data is passed into the algorithm the same hash will always be produced. Hash algorithms are often used for checking the integrity of data.

*** In a User model, a hash password can be stored when the user signs up. When the user needs to login, they can resend their password and the server can hash the login password using the same hash algorithm.**
*** The server can then compare the hashed login password with a previously-stored hashed password to determine if the user should be authenticated.**

# Cypher Algorithms
### A Cryptographic Cypher Algorithm takes a piece of data and a key and produces encrypted data. Later the encrypted data can be reversed into the original data by decrypting it using the same key.

_* User tokens can be created by associated a random unique string (tokenSeed) with a user account and, in turn, encrypting the tokenSeed with a secret key that only the server knows. _
_* We can then send the encrypted token to a client application. When the client makes a future request they send back the token. _
_* The server can reverse the token into the tokenSeed by decrypting it with the secret key_
_* This is because the tokenSeed was unique to the database and can be queried to produce the user who made the request._


# Basic Authorization
### Basic Authorization is a common method used to send a username and password in an HTTP request. The username and password are joined with a ‘:’ then “base64 encoded” and placed after the string ‘Basic ‘. The resulting string is set to the value of an Authorization header.

### A Server can decode the Basic Authorization header to retrieve the username and password. If the combination is validated, the server generally responds back to the client with some sort of validation response (token or key) so that the client can re-authenticate without having to continually send the username:password combination in plain text over the internet.

# What is JSON Web Token?
### JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

## When should you use JSON Web Tokens?
_**Authorization**_: This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token.
_**Information Exchange**_:JSON Web Tokens are a good way of securely transmitting information between parties. Because JWTs can be signed—for example, using public/private key pairs—you can be sure the senders are who they say they are.

## What is the JSON Web Token structure?
* **Header**
* **Payload**
* **Signature**


### How To Safely Store A Password: Use bcrypt
_How? Basically, it’s slow as hell. It uses a variant of the Blowfish encryption algorithm’s keying schedule, and introduces a work factor, which allows you to determine how expensive the hash function will be. Because of this, bcrypt can keep up with Moore’s law. As computers get faster you can increase the work factor and the hash will get slower._

_How much slower is bcrypt than, say, MD5? Depends on the work factor. Using a work factor of 12, bcrypt hashes the password yaaa in about 0.3 seconds on my laptop. MD5, on the other hand, takes less than a microsecond._

_So we’re talking about 5 or so orders of magnitude. Instead of cracking a password every 40 seconds, I’d be cracking them every 12 years or so. Your passwords might not need that kind of security and you might need a faster comparison algorithm, but bcrypt allows you to choose your balance of speed and security. Use it._
























