## Router:
- Router is a part of Express that provides basic HTTP routing functionality (no views or settings).
- Make sure the 'main' property in your `package.json` file is the file you'd like your application to run off of, such as `server.js`.

### Setting Up Routes
- `let router = express.Router();` <-- Creates an instance of the Router object
- `router.get('/', (req, res) => {` <-- Apply routes to Router like we did to our app<br> 
&emsp; `res.send('success');` <br> 
`});`
- `app.use('/', router);` <-- This determines the root path for this particular instance of a Router object
- `app.use('/app', router);` <-- The root for this Router is /app, so it would respond to requests routed to /app/home, etc. Applying Routers to specific sections of our site allows us to make things more modular.

### Setting Up Middleware
- `router.use((req, res, next) => {` <br>
&emsp; `// Stuff you want to happen before request is sent to the route handler` <br>
&emsp; `next();` <-- Send the req and res to its next stop<br>
`});`

### Middleware for Params
- `router.param('name', (req, res, next, name) => {` <br>
&emsp; `// Intercepts the param specified above, 'name', before entering the route handler` <br>
&emsp; `// Do things like validation with the param` <br>
&emsp; `req.name = name;` <-- Save the param directly to the request object <br>
&emsp; `next();` <br>
`});`
- `router.get('/hello/:name', (req, res) => {` <-- The typical route handler that specifies a param<br>
&emsp; `res.send('Hello ' + name + '!');` <br>
`});`

### Multiple Actions on a Single Route
- `app.route('/login')` <-- Define the route, '/login'<br>
&emsp; `.get((req, res) => {` <-- Define an action for a given HTTP method<br>
&emsp;&emsp; `res.send('You reached the login page!');` <br>
&emsp; `})` <br>
&emsp; `.post((req, res) => {` <-- Define additional actions based on their HTTP method<br>
&emsp;&emsp; `res.send('Processing login...');` <br>
&emsp `});`

#### Summary
- We can use `express.Router()` multiple times to define groups of routes.
- Using `app.use` we can apply Routers to different sections of our site to make it more modular.
- Use route middleware to process requests
- Use route middleware to validate parameters using `.param()`.
- Use `app.route` to act as a shortcut to define multiple actions on the same route depending on the HTTP method being used with the request.

## Middleware:
- `app.use((req, res) => { ... next(); });`
- If a function is the only parameter in `app.use`, the function is run on every request. Add a route as the first parameter before the function to capture only requests sent to that specific route.
- `next()` sends the request and response objects on to the next function in the app's web request response cycle. This could be an additional layer of middleware or the route handler.
- **Req Received** --> (optional) Middleware --> **Route Handler** --> (optional) Middleware --> **Res Sent**
- Placement of middleware and route handlers can determine the order in which they are run, so make sure to pay attention to their order in your code.
