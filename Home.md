Welcome to the web wiki!

Bootstrap components 


## L2
use strict;

to avoid this.somevar inside a fn and making it global

person.dog.sayHello.call(person)// first arg is the object to which you want to set the context
this feature can help reduce code duplication by having method in only one object and using it for some other object

apply(thisArg, [a, b, c, d]) //same as call but with args as array

bind is same as apply i.e. thisArg with parameters, but it returns a method with context set.






context in which a method executes can be different from where its declared. e.g. setTimeout function will be executed in global context
one sol is in setTimeout (function(){//something here}.bind(this), timeoutinterval)

functino Person(firstName){
this.firstName = firstName
}
var person = new Person("Aamndeep") //changes the context of 'this' to Person object

every js function returns, so new keyword return 'this'

function Person(fn, ln){this.fn = fn; this.ln = ln;}
Person.prototype
{constructor: ƒ}constructor: ƒ Person(fn, ln)__proto__: Object
var per = new Person('a', 'b');
per.__proto__ === Person.prototype

Every constructor function has a property called prototype, this prototype object has property called constructor which point back to constructor function, for any new object created a new property __proto__ is created linking prototype function

instead of creating methods on each instance declare it as
Person.prototype.isRunning = function(){
 return true;
}

closure in 

Arrow function can help resolve problem of lexical scope 

https://nodejs.org/api/
https://www.npmjs.com