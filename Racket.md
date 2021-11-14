To start with Racket is like no programming language I have ever used. It has many different ways of tackling common programming tasks. When I first started learning the language it was overwhelming and frusturating however with a littel experience it did start to click. Although I still find the syntax absaloute insanity I do see the value in the language
# Syntax and Semantics
- All mathematical operations follow a version of polish notation with the operator preceding the operands 
```javascript
(+ 5 4)
```
```javascript
(/ 2 2)
```

```javascript
(+ (* 8 7 ) 3)
```

- Essentially the whole language is built around polish notation 

## Variables
- from what I can tell there is no sense of setting variable types
- Variables are defined using the same syntax as defining functions
- has expected types such as int,string,list but can also have images such as circles and squares assigned to variables
- Variables are set using the syntax 
`(define n 2)`
- Variables can be reassigned using the `set!` command
- List can be appended to using the `cons` command this means that to reasign a list with an append value you can use the syntax 
```javascript
(set! a (cons newval a))
```


## Functions 
- created using the syntax 
```javascript
(define (primes n)
```
- Called using the syntax 
```javascript
(primes 12)
```

- uses the first opening brace to show the beginning of the function all the way to the matching brace to show the end
- Does not have a return method but instead returns the last value in the function 
- for example
```javascript
((define (test x) (x*2))
```
will return whatever x*2 evaluates to 
- Functions can call themselves allowing recursion

## Looping
- Many different ways of doing looping
- recursion and for/ forlist are the main way
- for and for/list are implemented recursively but give a nicer interface
- for loops act similar to python some examples are
`for [i 10]` which set i to the values 0-9
`for [i (list 1 2 4)]` which sets i to the values in the list and iterates through them'


## Other
### if statement
- follow the same polish notation as the rest of the language and have syntax similar to the excel if statment
```javascript
(if (condition) true false)
```

-if statements require a else or false statement, when you have no use for the else you can just have it as the value 0 
```javascript
(if (= (length (trial_Division i)) 1)(set! outp (cons i outp))0)
```


### other
- Comments can be done using the `;` character
- if you need to call multiple commands in the same spot this can be done using the `begin` command ie 
```javascript
(begin (statement 1) (statement 2 ))
```



# Data Structures and Libraries
- numbers, strings, list, bool, char are the typical variable types
- numbers can be either ints, floats, fractions allowing different levels of percision
- strings can be manipulated with typical string manipulation functions found in other languages
- list can hold collections of all different variable types and can be n-dimensional by having list of lists
- bools are defined using #t for true and #f for false 
- chars are basic values and can be converted to ints to show there unicode value
- Another datatype is images, these can be circles square etc, their size + colour can all be modified
- Racket has a large set of libraries and can be easily installed using a package manager similar to pythons pip system
- In rackets IDE "DrRacket" a GUI to manage packages is built-in allowing even easier interaction with the package system
- A good example of some of the the packages can be found at this [link](https://github.com/avelino/awesome-racket)

# Supported Paradigms
- Racket is a multi-paradigm language
- it supports the majority of the common programming paradigms
- One interesting note on this is that you can use racket for many uncommon use cases
- such as slideshow,pdf and html generation built into the languages 
- as well as using it for Datalog which is deductive database programming using syntax like 
```javascript
    parent(john, douglas)

    ancestor(A, B) :-

        parent(A, B)

    ancestor(A, B) :-

        parent(A, C),

        ancestor(C, B)

```

# Under the hood
- Racket is a compiled language that is a descendant of lisp 
- it is built to allow other languages and large projects to be built on it
