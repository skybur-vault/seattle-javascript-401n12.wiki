## OAuth Terms
- **Client**: The application attempting to gain access.
- **Resource Server**: The API server used to access user information.
- **Authorization Server**: The interface in which the user approves/denies access to their information. In smaller setups this could also be the Resource 'API' Server.
- **Resource Owner**: The user granting permission.
- You have to register your app with OAuth before you can utilize it for authorization.
- **Redirect URI**: The address a user is redirecte to after a successful login. For web, this must be a registered HTTPS URI to avoide interception of the token.
- **Client ID**: Issued to a registered app to build their login URL.
- **Client SECRET**: Issued to a registered app to help exchange an authorization code for a token.
## Web Server Application
The code base is run off a server whose code base is not public to the user. This allows the server to use its secret when communicating with the authorization server to avoid some attacks. The URL to the auth server can include:
- *response_type*: We're expecting an authorization code so the value is *code*.
- *client_id*: Your app's registered ID.
- *redirect_uri*: Where to return the user to when the process is completed.
- *scope*: Which parts of the user's profile you wish to gain access to.
- *state*: A random string used to verify responses from the authorization server.

The authorization server, on success, will return the user to your redirect URI along with an authorization code and the state you sent over so you can verify the response from the authorization server.

Your server then exchanges the authorization code to receive a token by sending the following back to the authorization server, from the server side.
- *grant_type*: Authorization_code in this example
- *code*: The authorization code that you received from the authorization server.
- *redirect_uri*: Should match the URI you sent to the authorization server in the first request.
- *client_id*: Your app's registered ID.
- *client_secret*: Your app's registered SECRET, safe since this request is made server-side.

## Single Page Apps
Usually run completely in the browser and expose al of their code to the user so the SECRET is not used to gain a token.

## Mobile Apps
Also cannot hide their code base and do not use their SECRET. These apps also have the additional option of using a native app to assist their logins. Example: Facebook native app assisting your app.