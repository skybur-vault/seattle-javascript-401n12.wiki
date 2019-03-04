## `router.param`
- `router.param(paramName, callback(request, response, next, paramValue, paramName));`
- These callback functions are specific to the router in which they are defined.
- Param callback functions are only called once, even if the request URL matches multiple routes.
### Custom `router.param` Callback Functions
- Route --> Trigger --> Callback --> Route
#### The Custom Callback Function
`router.param((paramName, option) => {`<br>
&emsp; `return (request, response, next, value) => {`<br>
&emsp;&emsp; `if(value === option) {`<br>
&emsp;&emsp;&emsp; `next()`<br>
&emsp;&emsp; `} else {` <br>
&emsp;&emsp;&emsp; `res.sendStatus(403);`<br>
&emsp;&emsp; `}`<br>
&emsp; `}` <br>
`});`
#### The Trigger for the Callback
`router.param('id', 1337);`<br>
- `'id'` is the name of the param we want to capture
- `1337` is the option we're passing to the custom callback function to use as a value to validate against the value of `'id'`
#### The Route Requiring the Param
`router.get('/users/:id', (request, response) => {`<br>
&emsp; `response.send('OK');`<br>
`};`
- This route will cause the trigger above to capture the param and send it to the custom callback function
#### `router.param` with a Validating Function
- The example above uses a static value as the `option` to validate the value of the param against. You can also plug in the name of a function into the place of `option` to call the validating function instead of performing the validating operations within your middleware. <br>
`router.param((paramName, validatorFunction) => {`<br>
&emsp; `return (request, response, next, value) => {`<br>
&emsp;&emsp; `if(validatorFunction(value)) {`<br>
&emsp;&emsp;&emsp; `next()`<br>
&emsp;&emsp; `} else {`<br>
&emsp;&emsp;&emsp; `response.sendStatus(403);`<br>
&emsp;&emsp; `}`<br>
&emsp; `}`<br>
`});`
### `router.route`
#### Targeting HTTP Methods
`router.route('/users/:id')`<br>
&emsp; `.all((request, response, next) => {`<br>
&emsp;&emsp; `// Hits all methods on this route first, route-specific middleware`<br>
&emsp; `})`<br>
&emsp; `.get(() => {...})`<br>
&emsp; `.post(() => {...})`<br>
&emsp; `.put(() => {...})`<br>
&emsp; `.delete(() => {...});`<br>

## Mongoose Middleware
- Middleware is sometimes referred to as pre and post hooks.
- There are 4 types of middleware in Mongoose: document, model, aggregate, and query.
- **Document Middleware:**
  - `validate()`, `save()`, `remove()`, `init()`
  - `this` refers to the document
- **Query Middleware:**
  - `count()`, `deleteMany()`, `deleteOne()`, `find()`, `findOne()`, `findOneAndDelete()`, `findOneAndRemove()`, `findOneAndUpdate()`, `remove()`, `update()`, `updateOne()`, `updateMany()`
  - These functions also work for Models (double-check this fact)
- **Aggregate Middleware:**
  - `aggregate()`
  - For use with `MyModel.aggregate()`, executes when you call `exec()` on an Aggregate object.
  - `this` refers to the Aggregation object
- **Model Middleware:**
  - `insertMany()`
  - Supports the functions listed above in Query Middleware (double-check this fact)
  - `this` refers to the model
- Pre middleware functions are called in order using the `next()` call
- Post middleware functions are called after the hooked method and all of its pre middleware functions have been called.