# Introduction

---
# Syntax and Semantics


### Colon Operator
- `A(:,n)` is the nth column of matrix A.
- `A(m,:)` is the mth row of matrix A.
- `A(:,:,p)` is the pth page of three-dimensional array A.
- `A(:)` reshapes all elements of A into a single column vector. This has no effect if A is already a column vector.
- `A(:,:)` reshapes all elements of A into a two-dimensional matrix. This has no effect if A is already a matrix or vector.
- `A(j:k)` uses the vector j:k to index into A and is therefore equivalent to the vector [A(j), A(j+1), ..., A(k)].
- `A(:,j:k)` includes all subscripts in the first dimension but uses the vector j:k to index in the second dimension. This returns a matrix with columns [A(:,j), A(:,j+1), ..., A(:,k)]

## References
- [colon MathWorks](https://www.mathworks.com/help/matlab/ref/colon.html)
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
- [Object Oriented Programming (OOPs) in MATLAB](https://www.geeksforgeeks.org/object-oriented-programming-oops-in-matlab/)
- [Declarative and imperative definitions](https://ptolemy.berkeley.edu/eecs20/week3/declarative.html)
- [Functional Programming Constructs](https://www.mathworks.com/matlabcentral/fileexchange/39735-functional-programming-constructs?s_tid=srchtitle)
- [MATLAB for beginners](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html#matlab-features)
- [Why Use Object-Oriented Design](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html)
---
# Under the Hood
- `clc` clears all text from the command window
- `clear` removes all variables from the current workspace, which releases them from the system memory

## References
- [MathWorks clc](https://www.mathworks.com/help/matlab/ref/clc.html)