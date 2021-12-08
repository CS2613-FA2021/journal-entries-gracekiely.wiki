# Introduction

---
# Syntax and Semantics

## References
---
# Data Structures and Libraries

## References
---
# Supported Paradigms
MATLAB is a multi-paradigm language.  It supports functional, imperative, procedural, and object-oriented programming.
However, it is optimized for imperative and procedural paradigms.


### Functional Programming
Functional programming enables working with functions of functions for concise and powerful code.
We can do things such as conditionals, loops, and recursion.

```MATLAB
% Factorial of n example using a loop

factorial = 1;
for k = 1:n
    factorial = k*factorial;
end
```


### Imperative Programming
Imperative programs focus on how a program should operate instead of what it should do.  MATLAB is mainly imperative.

**Pros:** Better readability, easy to learn.
**Cons:** Harder to optimize, easier for errors to arise when editing.


### Procedural Programming
Procedural programs focus on the steps that must be executed. to reach a desired result.  Data is represented as individual variables or fields of a structure.  Procedural programs usually call a sequence of functions that perform operations on the data.

```MATLAB
% Procedural function that sets an object's
% age and displays the updated object

function setName(obj, nameIn)
    obj.name = nameIn;
    display(obj)
end
```


### Object Oriented Programming
OOP allows us to combine data and methods/functions into objects. The OOP features that MATLAB supports are objects, classes, polymorphism, inheritance, abstraction, and encapsulation.

**Pros:** Makes managing tasks/functions easier if we have a large number of them, increased security because of encapsulation.
**Cons:** In MATLAB, OOP can be slower and more inefficient in comparison to the other paradigms available.

```MATLAB
% OOP example

classdef Person
    properties
        name
        age
    end

    methods
        function displayName(obj)
            disp(obj.name)
        end
    end
end

person1 = Person();
person1.name = 'Anna';
person1.age = 21;
person1.displayName()
```

## References
---
# Under the Hood

## References