# Syntax and Semantics
- heavy use of the end command to match if, for, function, and other control statements
- makes for nesting to be very easy to understand
- Most math equations come just seem to work without imports or special ways, such as "^2" for exponent and abs() for absolute
- uses 1 as the base index which can be confusing as no other language uses this
## for loops
- for loops have a slightly different syntax than expected
- relies on the end command
- follows syntax like 
```javascript
for i = 0:5
  i
end
```
- which outputs 0,1,2,3,4,5 so 6 values
- Can change the step value by setting a value in the middle of the range
```javascript
for i = 0:-1:5
  i
end
```
- outputs 5,4,3,2,1,0

## plots
- plots are built using the `plot` function
- many different types of plots are supported
- many plots can be combined into one using the hold command
- very useful and a special feature of Matlab to have plotting so tightly tied in

## functions
- also depend on the end keyword
- can return multiple values like python which is nice
- built using this syntax
```javascript
function [name] = stat(inp,cities)
    name = "test"
end
```
- must be declared at the end of a file which is odd
- pretty straight forward and used like functions in other languages
# Data Structures and Libraries
- Very heavy use of array like structures
- 1 indexed for all arrays
- has all standard data types and ways of representing Strings-ints - floats, etc
- arrays have extra functionality to them such as column names
- this allows easy indexing using the column names
- You can tell Matlab is built around heavy use of table/array structures as there is deep support for them and many convenient functions
- Structures which act like objects are very freeform and any attribute can be created and assigned in the moment without the need of being predefined
- makes objects very easy to use as attributes can be added after the definition


# Supported Paradigms
- There are many different ways of using Matlab
## Quick analysis
- seems to support being able to iterativley add code and do analysis using matlab
- similar to Jupiter notebooks or R
- This can be seen in the matlab ide how the data and variables persist between runs and can be explored on the right hand side
## Programs
- Similar to what we have done as part of the assignment
- Works well for developing a program and running it through 
## Large Scale Simulations
- Similar to programs Matlab can be used for large class based simulations
- With many packages it can have great ui that is easy to interact with and understand
- I have a friend that has worked for over 2 years on a electric network simulation all built-in Matlab


# Under-the-hood
- Runs just like every other programming language
- has a very easy to use and tightly tied IDE
- majority of the time programs are run using this IDE
- however can aso be run on its own for other use cases


Overall it is an interesting language however not one I would use again.
It seems elementry in some ways and too specific in others, I would prefer racket over matlab