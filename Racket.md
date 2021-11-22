# Introduction


---
# Syntax and Semantics

## References
---
# Data Structures and Libraries

## References
---
# Supported Paradigms

**Racket is a multi-paradigm language, however most programs follow functional programming.**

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


## References
* https://bootstrapworld.org/blog/software/FunctionalLanguages.shtml
* http://people.cs.uchicago.edu/~adamshaw/cmsc15100-2017/typed-racket-guide/part-11.html
* https://www.cs.uni.edu/~wallingf/teaching/cs3540/readings/imperative-racket.html
---
# Under the Hood

## References