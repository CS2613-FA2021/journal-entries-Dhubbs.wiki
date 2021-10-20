# Syntax and Semantics 
## Variables
* many different ways to assign
  * var which is a typical global variable
  * let which is a block dependant variable
  * const which is a constant

* [Reference](https://www.w3schools.com/js/js_let.asp)
* The five primitive data types are string, number, boolean, null, and undefined. 
* both functions and objects can be assigned to variables


## Objects
* In JavaSctipt everything is treated as an object.
* Object are defined in similar ways as other languages
* uses the `this` keyword to refer to object attributese
* There are different ways of defining Objects
   * The simplest looks like `const car = {type:"Fiat", model:"500", color:"white"};`
   * But Objects can also have class functions that are defined like other functions
   * Objects can also have a constructor that must be set up as a function with the structure `constructor(id,title,CastMembers)`
* Once a Object has been defined you can interact with it through its functions or thtrough its attributes
* to call a Object function the syntax `Object.function()` is used
* to access attributes either `Object.property or `Object['property']` is used



## Functions
* follow same structure as in many other languages however there are some specialtys in javascript
* can be declared
  * `function a(){}`
  * `add = (a, b) => a + b;`
* any function can be assigned to a variable
  * `let test = a;` assigns the function a to test
  * `let test = a();` assigns the results of a to test
* uses the return keyword to return values

## Other
* Typically javascripts use a confusing structure of functions calling one another
* 
* Console interaction is awful
  * Output is done using console.log();
  * Input is a beast, best way I have found is to use 3rd party libraries
  * Specifically the library prompt-sync that allows you to take input in the format
```javascript
const prompt = require("prompt-sync")({ sigint: true });
let T1 = prompt("Title 1:");
```


# Data structures and Libraries 
* flexible variables like python
* uses the word let, can't tell the difference with var 

# Supported paradigms
* having never programmed in javascript it seems to follow traditional paradigms


# Under the hood