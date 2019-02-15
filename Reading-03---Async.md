**Continuation-Passing Style (CPS):**
<br> A continuation function (callback) is passed as an argument to be called once the rest of that code has been run.

**Error-First Callbacks:**
<br> A pattern to standardize the style of callbacks in Node to help keep understanding and execution of functions clear and fast. The first argument of the callback is reserved for an error object, the second argument is reserved for any successful result data. Check for your error first before trying to work with success data, then do work if no error is thrown/encountered. These functions allow you to customize how you handle error states. Does the whole program need to shut down or can a message be logged and operations continued?

**Asynchronous:**
<br> Asynchronous does not mean parallel. Asynchronous refers to gaps in time (now and later) while parallel refers to actions being taken simultaneously. The event loop gathers tasks in its queue that are asynchronous in terms of where in you r code the tasks originated from, but the event loop executes these tasks in a serial order. Asynchronous execution of code allows for some of the benefits of multi-threaded execution on a single-thread. In asynchronous code, waiting for actions to complete is up to us, in synchronous code that is the only way it will run (blocking). Callback functions are a feature and technique to control the flow of tasks in asynchronously running code.

**Promise:**
<br> An object that represents an asynchronous action that may complete in the future. .then() is a method of a Promise object that takes in a callback function to run when the Promise's value is available (resolved). You can chain these .then()s to run multiple callback functions. The .then() method returns another Promise object which resolves to the value returned in the method.
