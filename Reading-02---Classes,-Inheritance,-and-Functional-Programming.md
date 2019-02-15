## 3 Types of Prototypes:

**Delegation/ Differential Inheritance:**
<br> A delegate prototype is an object that serves as the base for another object. That new object gets a reference to the base object's prototype. The Prototype Chain is when you access an object's properties and it checks the object directly first and continues on to it's prototype if it doesn't find the property, and onward up the chain on inherited prototypes if needed. This form of inheritance is used by Classes, ES5 constructor functions (.prototype functions) and factory functions. Delegating methods in this fashion can help save memory since one copy of the function is being referenced by any objects that have inherited that method. 

**Concatenative Inheritance:**
<br> The process of copying the properties from one object to another without retaining a reference between the two objects. This relies of JavaScript's dynamic object extension feature.
Object.assign(object, prototype, uniqueProperties);

**Functional Inheritance:**
<br> A combination of factory functions and concatenative inheritance to create an object. Using functions to concatenate properties/methods to a new object allows you to create closures. These functions are referred to as Functional Mixins. Privileged methods are any methods that are defined within the closure's function scope, which gives them access to the private data.
<hr>

**Composition > Inheritance:** 
<br> Inheritance can lead to copying over references to more properties than needed. Composition allows you to more discretely decide on the sets of properties, mixins, that are a part of a newly instantiated object.

**Functional Programming:** 
<br> A style of writing programs by simply composing a set of functions and calling these functions, one after another, to get a result.  