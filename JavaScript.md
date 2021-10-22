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
## Data structures
* flexible variables like python meaning that you can resassign the type of a variable with no issues
```javascript
let foo = 42;    // foo is now a number
foo     = 'bar'; // foo is now a string
foo     = true;  // foo is now a boolean
```
* Has 6 primitave types and everything else is treated as a object
```javascript
bool;
null;
undefined;
number;
bigint;
string;
symbol;
Object;
```
* As javascript is a general-purpose language more advanced data structures can be built or used from preexisting implementation.
* Queues,Stacks,Linked list,etc can all be used and implemented

## Libraries
* One large advantage to javascript is its package system and its simplicity
* it is similar to the pip system but reffered to as npm standing for(node package manager)
* npm has over 1.3 million packages and over 11 million users
* packages can be installed with the syntax
```bash
npm install propmt-sync
```
* as packakges can depend on one another a single install can install many packages that are dependancys
* This can be seen as a security concern and has caused issues in the past



# Supported paradigms
* Javascript supports a wide variety of paradigms
* these include
```bash
functional
object-oriented
procedural
prototypal programming
```
* javascript has great support for all of these programming styles
* javascript object definitions was so popular that it has become a standard for passing data, json(javascript object notation)


# Under the hood
* Javascript runs on engines to process and run js code
* a few of the popular engines are 
```bash
Chakra, Microsoft IE/Edge
SpiderMonkey, FireFox
V8, Chrome
```