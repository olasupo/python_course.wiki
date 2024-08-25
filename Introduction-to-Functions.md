# Python Programming: Introduction to Functions

## Overview

In Python, functions are essential building blocks of any program. They allow you to encapsulate code into reusable units, which makes your programs more organized, readable, and efficient. This document will introduce you to the concept of functions, from the basics of defining a simple function to more advanced topics like handling default arguments, keyword arguments, and working with variable-length argument lists using `*args` and `**kwargs`.

### What is a Function?

A function is a named block of code designed to perform a specific task. Functions allow you to divide your code into manageable sections, enabling you to write code once and reuse it multiple times, which is a fundamental principle of software development.

#### Key Benefits of Using Functions:
- **Reusability:** Write code once and use it multiple times.
- **Modularity:** Break down complex problems into simpler, smaller parts.
- **Maintainability:** Easier to update and manage code.
- **Readability:** Well-named functions make your code easier to understand.

### Defining a Function

A function in Python is defined using the `def` keyword, followed by the function name and parentheses. The general structure of a function definition is as follows:

```python
def function_name(parameters):
    """docstring"""
    statement(s)
    return expression
```

- **`function_name`**: This is the name of the function, used to call it later in the code.
- **`parameters`**: These are the inputs to the function. They are optional and can be omitted if the function doesn't need input.
- **`docstring`**: This is an optional description of what the function does. It’s a good practice to include a docstring.
- **`statement(s)`**: This is the block of code that performs the function's task.
- **`return`**: This statement is used to return the result from the function. It’s optional and can be omitted if the function doesn’t need to return a value.

### Example 1: Simple Functions

Let's start with two simple functions: one for addition and one for subtraction. These functions take two numbers as input, perform the respective operation, and return the result.

```python
# Example - Simple function 1
def addition(a, b):
    """This function adds two numbers and returns the result."""
    result = a + b
    return result

def subtraction(a, b):
    """This function subtracts the second number from the first and returns the result."""
    result = a - b
    return result

a = 10
b = 2

c = addition(a, b)  # Calling the addition function
d = subtraction(a, b)  # Calling the subtraction function

print(f"{a} + {b} = {c}")  # Output: 10 + 2 = 12
print(f"{a} - {b} = {d}")  # Output: 10 - 2 = 8
```

### Example 2: Functions with User Input

This example expands on the previous one by allowing users to input values and choose the operation they want to perform. The `while` loop allows the user to perform multiple operations without restarting the program.

```python
# Example - Simple function 2
def addition(a, b):
    """This function adds two numbers and returns the result."""
    result = a + b
    return result

def subtraction(a, b):
    """This function subtracts the second number from the first and returns the result."""
    result = a - b
    return result

while True:
    a = int(input("Please enter a value for a: "))
    b = int(input("Please enter a value for b: "))
    action = input("What do you want to do? [add, sub]: ").lower()  # Convert input to lowercase for consistency
    match action:
        case "add":
            c = addition(a, b)
            print(f"{a} + {b} = {c}")
        case "sub":
            c = subtraction(a, b)
            print(f"{a} - {b} = {c}")
        case _:
            print("Sorry, that's an invalid input")
            break  # Exit the loop on invalid input
```

### Example 3: Default Arguments

Default arguments allow a function to use a default value if no argument is provided. This is useful when you want to provide a common default behavior but still allow customization.

```python
# Example - Default arguments
def addition(a, b=2):
    """This function adds two numbers, with a default value of 2 for the second number."""
    result = a + b
    return result, b

def subtraction(a, b=4):
    """This function subtracts the second number from the first, with a default value of 4."""
    result = a - b
    return result, b

a = int(input("Please enter a value for a: "))
while True:
    action = input("What do you want to do? [add, sub]: ").lower()
    match action:
        case "add":
            c, b = addition(a)  # If the user doesn't provide b, it defaults to 2
            print(f"{a} +  {b} = {c}")
        case "sub":
            c, b = subtraction(a)  # If the user doesn't provide b, it defaults to 4
            print(f"{a} - {b} = {c}")
        case _:
            print("Sorry, that's an invalid input")
            break
```

### Example 4: Keyword Arguments

Keyword arguments, also known as named parameters, are arguments that you pass to a function with the name of the parameter explicitly stated. This makes the function calls more readable and avoids mistakes that could arise from incorrect ordering of arguments.

```python
# Example - Keyword arguments
def add(fname, lastname):
    """This function concatenates a first name and a last name to create a full name."""
    fullname = fname + " " + lastname
    return fullname

lname = input("Please enter your last name: ")

action = input("What do you want to do? [conc]: ").lower()
match action:
    case "conc":
        fullname = add("Adeyemi", lastname=lname)  # 'lastname' is a keyword argument
        print(f"My Fullname is {fullname}")
    case _:
        print("Sorry, that's an invalid input")
```

### Example 5: Positional Arguments and *args

Positional arguments are arguments that must be passed in the correct order. The `*args` parameter allows a function to accept any number of positional arguments, which are accessible as a tuple.

```python
# Example - Positional arguments and *args
def combiner(age, *name):
    """This function combines multiple name components into a full name and prints it along with the age."""
    print("My full name is ", end="")
    for i in name:
        if i == name[-1]:  # Check if this is the last item in the tuple
            print(f"{i}", end="\n")
            print(f"I am {age} years old")
        else:
            print(f"{i}", end=" ")

fname = input("Please enter your first name: ")
mname = input("Please enter your middle name: ")
lname = input("Please enter your last name: ")

fullname = combiner(12, fname, mname, lname)  # Multiple positional arguments
```

### Example 6: Keyword Arguments and **kwargs

The `**kwargs` parameter allows you to pass a variable number of keyword arguments to a function. These arguments are accessible as a dictionary within the function.

```python
# Example - Keyword arguments and **kwargs
def combiner(age, **name):
    """This function combines multiple name components into a full name using keyword arguments."""
    print("My full name is ", end="")
    for i, j in name.items():
        if i == list(name.keys())[-1]:  # Check if this is the last key in the dictionary
            print(f"{j}", end="\n")
            print(f"I am {age} years old")
        else:
            print(f"{j}", end=" ")

fname = input("Please enter your first name: ")
mname = input("Please enter your middle name: ")
lname = input("Please enter your last name: ")

fullname = combiner(12, firstName=fname, middleName=mname, lastName=lname)  # Using keyword arguments
```

### Example 7: Combining Positional Arguments, *args, and **kwargs

You can combine positional arguments, `*args`, and `**kwargs` in a single function. This gives you the flexibility to handle a variety of input types within one function.

```python
# Example - Positional arguments, *args, and **kwargs
def combiner(age, *args, **name):
    """This function combines full name components and languages spoken."""
    print("My full name is ", end="")
    for i, j in name.items():
        if i == list(name.keys())[-1]:
            print(f"{j}", end="\n")
            print(f"I am {age} years old")
        else:
            print(f"{j}", end=" ")

    print(f"My first and second languages are:", end=" ")
    for k in args:
        if k == args[-1]:
            print(f"{k}", end="\n")
            print("The End...")
        else:
            print(f"{k}", end=" and ")

fname = input("Please enter your first name: ")
mname = input

("Please enter your middle name: ")
lname = input("Please enter your last name: ")
flanguage = input("Please enter your first language: ")
slanguage = input("Please enter your second language: ")

fullname = combiner(12, flanguage, slanguage, firstName=fname, middleName=mname, lastName=lname)
```

### Example 8: Unpacking **kwargs

Unpacking `**kwargs` allows you to pass a dictionary of keyword arguments to a function. This can be particularly useful when the arguments are stored in a dictionary and you want to pass them to a function in one step.

```python
# Example - Unpacking **kwargs
def combiner(age, firstName, middleName, lastName):
    """This function combines the full name components and prints them along with the age."""
    print(f"My full name is {firstName}, {middleName}, {lastName}. I am {age} years old")

fname = input("Please enter your first name: ")
mname = input("Please enter your middle name: ")
lname = input("Please enter your last name: ")

person = {"firstName": fname, "middleName": mname, "lastName": lname}

fullname = combiner(12, **person)  # Unpacking the dictionary as keyword arguments
```


