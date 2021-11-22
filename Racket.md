# Introduction


---
# Syntax and Semantics

### Numbers
* `7` is the integer 7.
* `#b111` is 7 in binary.
* `#x111` is 273 in hexadecimal.
* `6.02e+23` is a real number.
* `1/2` is a rational number.

### Arithmetic Operations
* `(+ 5 4)` gives 9.
* `(- 5 4)` gives 1.
* `(* 5 4)` gives 20.
* `(/ 30 6)` gives 5.
* `(remainder 5 2)` gives 1.
* `(modulo 5 2)` gives 1.


### Comments
Single-line comments start with `;`.
Block comments start with `#|` and end with `|#`.
```Racket
;This is a comment
;;This is a comment too

#|This is a block comment.
|#
```

## References
* https://learnxinyminutes.com/docs/racket/
---
# Data Structures and Libraries

### Lists

### Libraries
Libraries in collections can be referenced in the code using `lib` paths:
```Racket
#lang racket
(require (lib "setup/getinfo.rkt")
         (lib "games/cards/cards.rkt"))
....
```

## References
* https://docs.racket-lang.org/reference/collects.html
---
# Supported Paradigms

Racket is a multi-paradigm language.  It supports functional, imperative, logic, meta, modular, object-oriented, and reflective paradigms.
However, most Racket programs follow functional programming.

### Functional Programming
The majority of Racket programs follow the functional programing paradigm.
Racket treats functions, variables, and numbers in a very similar way to math.
```Racket
(define (ball-speed time)(* 5 time)   ;calculates the speed of the ball at any given time
```

### Imperative Programming
Typed Racket supports imperative programming with mutable states. 
Mutable vectors, structs, and variables are allowed.
`begin` allows us to create a sequence of expressions to be evaluated in order.

Updating a mutable vector:
```Racket
(: vector-set! : (All (a) (Vectorof a) Integer a -> Void))
```

Using `begin` to create a function similar to a for statement available in other programming languages:
```Racket
    (define for-each
       (lambda (proc lst)
          (if (null? lst)
              'done
              (begin
                 (proc (first lst))
                 (for-each proc (rest lst))))))
```

### Object Oriented Programming
Although object-oriented programming is supported in Racket, only GUI-related code really utilizes it.
Classes can be created with specified fields, methods, initial value expressions, and initialization variables. 
Objects can also be created using 'make-object'.  An object is a collection of bindings for class fields.
Inheritance, overriding, and augmenting can be used to define a derived class from a superclass.
Class names end with `%`.

```Racket
(define jumper%
  (class object%
    (super-new)
    (define (skip) 'skip)
    (define (hop) 'hop)
    (public skip [hop jump])))
 
> (send (new jumper%) skip)
'skip
> (send (new jumper%) jump)
'hop
```

### Meta-Programming

Metaprogramming allows programs to treat other programs as their data.  It gives you the ability to automate error-prone and repetitive programming tasks.  Programs can read, analyze, generate, or transform other programs.
In Racket you can write robust macros with syntax-parse.


### Modular Programming
Modular programming is a technique that separates the functionality of a program into independent modules.
Each Racket module usually resides in its own file.
Modules can import functions from other modules.

## References
* https://bootstrapworld.org/blog/software/FunctionalLanguages.shtml
* http://people.cs.uchicago.edu/~adamshaw/cmsc15100-2017/typed-racket-guide/part-11.html
* https://www.cs.uni.edu/~wallingf/teaching/cs3540/readings/imperative-racket.html
* https://docs.racket-lang.org/guide/classes.html
* https://www.linuxjournal.com/article/9604
* https://en.wikipedia.org/wiki/Metaprogramming#:~:text=Metaprogramming%20is%20a%20programming%20technique,even%20modify%20itself%20while%20running.
* https://docs.racket-lang.org/medic/A_Metaprogramming_Language.html
* https://docs.racket-lang.org/guide/modules.html
* https://press.rebus.community/programmingfundamentals/chapter/modular-programming/
---
# Under the Hood

Racket is a dialect of Lisp and a descendant of Scheme.

## References
* https://cs.uwaterloo.ca/~plragde/flaneries/TYR/