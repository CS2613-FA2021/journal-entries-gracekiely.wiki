# Introduction
The following journal entry is organized as follows:

1. Variables
2. Arithmetic
3. Functions
4. Conditionals
5. Looping
6. Object Oriented Programming
7. Input/output
8. GUI
9. Running and memory
10. Extra Notes

**ADD MORE TOPICS**
*add lists and dictionaries
[Learn about f-strings](https://realpython.com/python-f-strings/)

_For Python 3_

---
# Variables

### Data Types
No doubles. float has same precision

### Casting

## References

---
# Arithmetic
### Operators:
- `+` for addition, `-` for subtraction, and `*` for multiplication
- Division: `/` performs division and returns a floating-point value, `//` rounds the result down and returns a whole number **OR INT?**
> `5 / 2` = 2.5, `5 // 2` = 2
- `**` performs exponentiation
- `^` is a bitwise operator that performs XOR

![Arithmetic Operators](https://i.imgur.com/P5AAJYVm.png)
![Bitwise Operators](https://i.imgur.com/f76eFONm.png)

 

## References
- [Think Python ch 1.4](https://greenteapress.com/thinkpython2/thinkpython2.pdf)
- [Division operators in Python](https://www.educative.io/edpresso/what-are-division-operators-in-python)
- [Python Operators](https://www.w3schools.com/python/python_operators.asp)
---
# Functions
- [print()]()
- [type()]()


## References
---
# Conditionals

## References
---
# Looping

## References
---
# Object Oriented Programming

- The init (initialization) method when an object is instantiated example (from textbook ch 17.5):
```Python
def __init__(self, hour=0, minute=0, second=0):
   self.hour = hour
   self.minute = minute
   self.second = second
```


### Inheritance:
- Inheritance is when we define a new class with little or no modification to an existing class
- The new **derived (child) class** inherits from the **base (parent) class**
```
class BaseClass:
  Body of base class
class DerivedClass(BaseClass):
  Body of derived class
```

## References
- [Python Inheritance](https://www.programiz.com/python-programming/inheritance)
---
# Input/output

### Print statements:
- `print('Hello, World!')` or `print("Hello, World!")` print the string _Hello World!_
- `print(5+2)` prints _7_ (the result of 5 + 2).


- Use `'\n'` to print a new line
- **The default value of the `end` parameter of `print()` in Python is `\n` (like Java's `println()`)**
> To print without a new line:
> `print("Hello World", end="")`



## References
- [Think Python textbook](https://greenteapress.com/thinkpython2/thinkpython2.pdf)
- [Python New Line](https://www.freecodecamp.org/news/python-new-line-and-how-to-python-print-without-a-newline/)
---
# Extra Notes:

- No semicolons
- Scripting language

### Comments: 
- `#` before a single-line comment
- Technically Python doesn't have support for multi-line comments, however multiple single-line comments can be used or we can use a _multi-line string:_
```Python
"""
Example comment
"""
```

## References
- [Commenting Python Code](https://stackabuse.com/commenting-python-code/)
- [Python Multi-line Comments](https://dbader.org/blog/python-multiline-comment)

