# Python Functions – Beginner Notes

## 1. `print()` vs `return()` – understand this first

When writing functions, one of the most important things to understand is the difference between `print()` and `return`.

### `print()` displays something

`print()` is used when you want to show information on the screen.

```python
def greet():
    print("Hello! Welcome to Python.")

greet()
```

**Output:**

```text
Hello! Welcome to Python.
```

The function displays the message, but it does not send that message back to the place where the function was called.

### `return` sends a value back

`return` gives a result back to the code that called the function. You can store that result in a variable or use it in another calculation.

```python
def add():
    return 10 + 20

result = add()
print(result)
```

**Output:**

```text
30
```

Here, `add()` calculates the result and returns it. The returned value is stored in `result`.

### What happens if we use `print()` instead of `return`?

```python
def add():
    print(10 + 20)

result = add()
print("Result:", result)
```

**Output:**

```text
30
Result: None
```

Why does this happen?

- `print(10 + 20)` displays `30` on the screen.
- The function does not return a value.
- Python automatically returns `None` when a function has no `return` statement.
- Therefore, `result` contains `None`.

### When should we use `print()` and `return`?

| Situation | Use |
|---|---|
| You only want to display a message or status | `print()` |
| You want to send a calculated value back | `return` |
| You want to use the result in another calculation | `return` |
| You are showing information directly to a user | Usually `print()` |

**Example: using a returned value again**

```python
def add(a, b):
    return a + b

def multiply_by_two(number):
    return number * 2

answer = add(10, 20)
final_result = multiply_by_two(answer)

print(final_result)
```

**Output:**

```text
60
```

Because `add()` returns a value, we can pass that value to another function.

> Remember: `print()` shows a value. `return` gives a value back.

---

## 2. What is a function?

A **function** is a reusable block of code that performs a particular task.

Instead of writing the same code again and again, we can write it once inside a function and call it whenever required.

### Without a function

```python
print("Good morning!")
print("Have a nice day!")

print("Good morning!")
print("Have a nice day!")
```

We are repeating the same code.

### With a function

```python
def wish():
    print("Good morning!")
    print("Have a nice day!")

wish()
wish()
```

**Output:**

```text
Good morning!
Have a nice day!
Good morning!
Have a nice day!
```

### Function syntax

```python
def function_name():
    # statements
    # statements

function_name()
```

- `def` is the keyword used to define a function.
- `function_name` is the name we give to the function.
- The parentheses `()` are used when defining and calling the function.
- The indented statements belong to the function.
- Calling the function executes its code.

---

## 3. Function without parameters

A function does not always need input. A function that does not accept any parameters is called a function without parameters.

```python
def show_message():
    print("Welcome to the Python class!")

show_message()
```

**Output:**

```text
Welcome to the Python class!
```

Another example:

```python
def show_even_numbers():
    for number in range(2, 11, 2):
        print(number)

show_even_numbers()
```

**Output:**

```text
2
4
6
8
10
```

The function performs the same task whenever we call it. We do not need to provide any input.

---

## 4. Function with parameters

Sometimes a function needs information to perform its task. We can provide that information through **parameters**.

```python
def greet(name):
    print("Hello", name)

greet("Hameed")
greet("Rahul")
```

**Output:**

```text
Hello Hameed
Hello Rahul
```

In this example:

- `name` is a **parameter**.
- `"Hameed"` and `"Rahul"` are **arguments**.
- The argument value is passed into the parameter when the function is called.

### Parameters vs arguments

| Parameter | Argument |
|---|---|
| A variable written in the function definition | The actual value supplied when calling the function |
| Receives the input | Provides the input |
| Example: `name` | Example: `"Hameed"` |

Example:

```python
def add(a, b):  # a and b are parameters
    print(a + b)

add(10, 20)     # 10 and 20 are arguments
```

**Output:**

```text
30
```

### More examples with parameters

**Example 1: Find the square of a number**

```python
def square(number):
    print(number * number)

square(5)
square(8)
```

**Output:**

```text
25
64
```

**Example 2: Check whether a number is even or odd**

```python
def check_number(number):
    if number % 2 == 0:
        print("Even number")
    else:
        print("Odd number")

check_number(10)
check_number(7)
```

**Output:**

```text
Even number
Odd number
```

**Example 3: Print numbers up to a given limit**

```python
def print_numbers(limit):
    for number in range(1, limit + 1):
        print(number)

print_numbers(5)
```

**Output:**

```text
1
2
3
4
5
```

---

## 5. Positional arguments

When we pass arguments based on their position, they are called **positional arguments**.

The first argument goes to the first parameter, the second argument goes to the second parameter, and so on.

```python
def student_details(name, age):
    print("Name:", name)
    print("Age:", age)

student_details("Hameed", 21)
```

**Output:**

```text
Name: Hameed
Age: 21
```

Here:

- `"Hameed"` is passed to `name`.
- `21` is passed to `age`.

### Order matters in positional arguments

```python
def introduce(name, city):
    print(name, "is from", city)

introduce("Hyderabad", "Hameed")
```

**Output:**

```text
Hyderabad is from Hameed
```

Python does not know that we intended to pass the person's name first. It assigns values according to position. So the output is logically incorrect, even though the code runs.

---

## 6. Keyword arguments

Instead of relying on the position of arguments, we can pass values by specifying the parameter names. These are called **keyword arguments**.

```python
def student_details(name, age):
    print("Name:", name)
    print("Age:", age)

student_details(age=21, name="Hameed")
```

**Output:**

```text
Name: Hameed
Age: 21
```

Notice that the order does not matter because we explicitly mention the parameter names.

### Positional vs keyword arguments

```python
def calculate_total(price, quantity):
    print(price * quantity)

# Positional arguments
calculate_total(100, 3)

# Keyword arguments
calculate_total(quantity=3, price=100)
```

Both calls produce:

```text
300
```

### Combining positional and keyword arguments

You can combine both types, but positional arguments must come before keyword arguments.

```python
def employee_details(name, age, city):
    print(name, age, city)

employee_details("Hameed", age=21, city="Nandyal")
```

**Output:**

```text
Hameed 21 Nandyal
```

This is invalid:

```python
employee_details(name="Hameed", 21, "Nandyal")
```

It causes a `SyntaxError` because positional arguments cannot follow keyword arguments.

---

## 7. Default parameters

A **default parameter** has a value already assigned in the function definition. If the caller does not provide an argument for it, Python uses the default value.

```python
def greet(name="Guest"):
    print("Hello", name)

greet()
greet("Hameed")
```

**Output:**

```text
Hello Guest
Hello Hameed
```

In the first call, no argument is provided, so Python uses `"Guest"`. In the second call, the supplied value `"Hameed"` replaces the default.

### Another example

```python
def calculate_bill(price, quantity=1):
    print("Total bill:", price * quantity)

calculate_bill(100)
calculate_bill(100, 3)
```

**Output:**

```text
Total bill: 100
Total bill: 300
```

### Important rule

Parameters without default values must come before parameters with default values.

Correct:

```python
def student(name, age=18):
    print(name, age)
```

Incorrect:

```python
def student(age=18, name):
    print(name, age)
```

The second definition causes a `SyntaxError` because a required parameter follows a default parameter.

---

## 8. `*args` – passing multiple positional arguments

What if we do not know how many positional arguments will be passed to a function?

We can use `*args` to accept a variable number of positional arguments.

```python
def add_numbers(*args):
    total = 0

    for number in args:
        total = total + number

    print("Total:", total)

add_numbers(10, 20)
add_numbers(10, 20, 30)
add_numbers(5, 10, 15, 20)
```

**Output:**

```text
Total: 30
Total: 60
Total: 50
```

What is happening?

- `*args` allows the function to receive any number of positional arguments.
- Inside the function, `args` behaves like a tuple.
- We can use a `for` loop to process the received values.
- The name `args` is a convention. You could use another name, but the `*` is what matters.

### Another example

```python
def find_largest(*numbers):
    largest = numbers[0]

    for number in numbers:
        if number > largest:
            largest = number

    print("Largest number:", largest)

find_largest(10, 50, 20, 80, 30)
```

**Output:**

```text
Largest number: 80
```

This example expects at least one number. If no numbers are passed, `numbers[0]` will cause an error.

---

## 9. `**kwargs` – passing multiple keyword arguments

`**kwargs` allows a function to accept a variable number of keyword arguments.

```python
def student_details(**kwargs):
    for key, value in kwargs.items():
        print(key, ":", value)

student_details(name="Hameed", age=21, city="Nandyal")
```

**Output:**

```text
name : Hameed
age : 21
city : Nandyal
```

What is happening?

- `**kwargs` accepts multiple keyword arguments.
- Inside the function, `kwargs` behaves like a dictionary.
- Each keyword becomes a key, and its supplied value becomes the value.
- We use `.items()` to access each key-value pair.
- The name `kwargs` is a convention. The important part is `**`.

### Another example

```python
def employee_profile(**details):
    print("Employee name:", details["name"])
    print("Department:", details["department"])

employee_profile(name="Hameed", department="Data Science")
```

**Output:**

```text
Employee name: Hameed
Department: Data Science
```

This function expects both `name` and `department` to be supplied. If either key is missing, accessing it this way raises a `KeyError`.

### Difference between `*args` and `**kwargs`

| Feature | `*args` | `**kwargs` |
|---|---|---|
| Accepts | Multiple positional arguments | Multiple keyword arguments |
| Available inside the function as | Tuple | Dictionary |
| Example call | `show(10, 20, 30)` | `show(name="Hameed", age=21)` |
| Typical use | When the number of values can vary | When the number of named values can vary |

### Using both together

```python
def show_details(*args, **kwargs):
    print("Positional values:")
    for value in args:
        print(value)

    print("Keyword values:")
    for key, value in kwargs.items():
        print(key, value)

show_details(10, 20, name="Hameed", city="Nandyal")
```

**Output:**

```text
Positional values:
10
20
Keyword values:
name Hameed
city Nandyal
```

---

## 10. A few important points about functions

### A function can have multiple parameters

```python
def calculate_average(mark1, mark2, mark3):
    total = mark1 + mark2 + mark3
    average = total / 3
    return average

result = calculate_average(80, 90, 70)
print("Average:", result)
```

**Output:**

```text
Average: 80.0
```

### A function can contain conditions and loops

```python
def check_marks(marks):
    if marks >= 40:
        print("Pass")
    else:
        print("Fail")

check_marks(75)
check_marks(30)
```

**Output:**

```text
Pass
Fail
```

### `return` ends the function

Once Python executes a `return` statement, the function stops running and sends the value back.

```python
def check_number(number):
    if number > 0:
        return "Positive"

    return "Zero or negative"

print(check_number(5))
print(check_number(-2))
```

**Output:**

```text
Positive
Zero or negative
```

The second `return` runs only if the first condition is false.

---

# Practice Section

Try solving these questions without looking at the examples above. Start with the easy questions and gradually move to the next level.

## A. Conceptual questions

1. What is a function in Python?
2. Why do we use functions?
3. Which keyword is used to define a function?
4. What is the difference between defining a function and calling a function?
5. What is a function without parameters?
6. What is a parameter?
7. What is an argument?
8. Explain the difference between parameters and arguments with an example.
9. What are positional arguments?
10. What are keyword arguments?
11. Does the order of keyword arguments matter?
12. Can we combine positional and keyword arguments in one function call? What rule should we follow?
13. What is a default parameter?
14. What happens when we do not provide a value for a parameter that has a default?
15. What is the difference between `print()` and `return`?
16. What does a function return if there is no `return` statement?
17. What happens after Python executes a `return` statement?
18. What is `*args` used for?
19. What type of data does `args` represent inside a function?
20. What is `**kwargs` used for?
21. What type of data does `kwargs` represent inside a function?
22. Explain the difference between `*args` and `**kwargs`.

## B. Predict the output

For each program, write the output before running it.

### Question 1

```python
def greet():
    print("Hello Python")

greet()
```

### Question 2

```python
def add(a, b):
    print(a + b)

add(5, 7)
```

### Question 3

```python
def multiply(a, b):
    return a * b

result = multiply(4, 5)
print(result)
```

### Question 4

```python
def display(name, city):
    print(name, city)

display(city="Nandyal", name="Hameed")
```

### Question 5

```python
def greet(name="Friend"):
    print("Hello", name)

greet()
greet("Ravi")
```

### Question 6

```python
def calculate(a, b):
    print(a + b)

result = calculate(10, 20)
print(result)
```

### Question 7

```python
def show_numbers(limit):
    for number in range(1, limit + 1):
        if number % 2 == 0:
            print(number)

show_numbers(6)
```

### Question 8

```python
def total(*args):
    result = 0
    for value in args:
        result += value
    return result

print(total(2, 4, 6))
```

### Question 9

```python
def profile(**kwargs):
    print(kwargs["name"])
    print(kwargs["age"])

profile(name="Hameed", age=21)
```

### Question 10

```python
def check(number):
    if number > 10:
        return "Greater than 10"
    print("10 or less")

print(check(5))
```

## C. Coding exercises

### Level 1 – Basic functions

1. Create a function named `welcome()` that prints `Welcome to Python`.
2. Create a function named `show_name()` that prints your name.
3. Create a function named `show_numbers()` that prints numbers from 1 to 10 using a `for` loop.
4. Create a function named `even_numbers()` that prints even numbers from 1 to 20.

### Level 2 – Functions with parameters

5. Create a function that accepts two numbers and prints their sum.
6. Create a function that accepts two numbers and returns their difference.
7. Create a function that accepts a number and prints whether it is positive, negative, or zero.
8. Create a function that accepts a person's name and age and displays both.
9. Create a function that accepts a number and prints its multiplication table from 1 to 10.

### Level 3 – Argument types

10. Create a function that accepts a person's name and city. Call it using positional arguments.
11. Call the same function using keyword arguments, but change the order of the arguments.
12. Create a function that accepts a product price and quantity. Give quantity a default value of `1`.
13. Create a function that accepts any number of numbers using `*args` and returns their sum.
14. Create a function that accepts any number of keyword details using `**kwargs` and prints each key and value.

### Level 4 – Think and build

15. Create a function named `calculate()` that accepts two numbers and an operator (`+`, `-`, `*`, `/`). Use `if-elif-else` to perform the correct operation and return the result. Handle division by zero.
16. Create a function that accepts marks in three subjects, calculates the average, and returns `Pass` if the average is at least 40; otherwise, return `Fail`.
17. Create a function that accepts a starting number and an ending number, then prints all numbers in that range that are divisible by 3.
18. Create a function that accepts a number and returns the sum of all numbers from 1 up to that number using a `for` loop.

---

## Quick revision

- A function is a reusable block of code.
- Use `def` to define a function.
- Call a function by writing its name followed by parentheses.
- Parameters are written in the function definition; arguments are passed during the function call.
- Positional arguments are assigned according to their position.
- Keyword arguments are assigned using parameter names.
- Default parameters provide a value when an argument is not supplied.
- `*args` accepts extra positional arguments and collects them into a tuple.
- `**kwargs` accepts extra keyword arguments and collects them into a dictionary.
- `print()` displays information; `return` sends a value back to the caller.
- A function without an explicit `return` statement returns `None`.
