# OAUTH2.0
### OAuth is “an open standard for access delegation” … In other words, OAuth serves as a way to give users the ability to grant application access to services, without giving the application their password.

### Google Example 
**When you “Login with Google”, you’ve actually given the application (or website) the keys to some of your personal information and access levels at Google. Generally, sites and apps use this as a simplified way of having you login through one system … but if they’ve asked for it (and you agreed to it), the application can also do things such as create or delete documents or access other services “as you”. When you “Login with Google” the application that requested that, for all intents and purposes, Is You … which means it can effectively do things at Google (or facebook, or wherever) as though it was you at the keyboard.**

# How does OAuth work?
Through a series of “handshakes”, an application such as an Express Web Server asks the user if it’s ok to login as them at some remote service, and then begins the process of authentication and access.

1. Application spawns the “Login Using xxx” window, asking for specific permissions
2. User Agrees to allow this to happen
3. Remote service (i.e. Google) contacts the application with a one-time-use Code
4. The application calls back to a special address on the remote service to exchange that Code for a Token
5. Once the token has been granted, the application will then be able to contact the remote service, using that Token to access information on behalf of the user.

# Access Code
* First the client needs to grant the application permission. To do this you need to provide an <a> tag that will take them to the service’s authorization page.
* This <a> tag should pass the following information through a query string to the authorization server : 
1. **response_type=code **indicates that your server wants to receive an authorization code
2. **client_id=<your client id> **tells the authorization server which app the user is granting access to
3. **redirect_uri=<your redirect uri>** tells the auth server which server endpoint to redirect to
4. **scope=<list of scopes>** tells the auth server what you want the user to give access to
5. **state=<anything you want>** a place where you can store info to pass to your server if you want 

# Access Token
* If the users grants access to the application, the authorization server will redirect to a provided redirect URI callback with a “code”. 
* Once you have this code, you can exchange it for an access token by making a POST request to the authorization server and providing the following information:
1. **grant_type=authorization_code**
2. **code=<the code your received**
3. **redirect_uri=REDIRECT_URI** must be same as the redirect URI your client provided
4. **client_id=<your client id> **tells the authorization server which application is making the requests
5. **client_secret=<your client secret>** authenticates that the application making the request is the application registered with the client_id
6. Once you get an access token, you can use it to make API calls to the service on behalf of that user

P.S: I read the attached articles and watched the video. // amazing  






