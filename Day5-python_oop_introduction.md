# Introduction to OOP in Python

## 1. Introduction

In Python, we can write programs using different programming approaches.
One common approach is **Object-Oriented Programming (OOP)**.

OOP helps us organize code by grouping related data and functionality
together. It is especially useful when a program contains many related
entities, such as students, employees, bank accounts, products, or
vehicles.

In this introductory lesson, we will learn:

-   What OOP is
-   What a class is
-   What an object is
-   Why we use classes and objects
-   How `self` works
-   The four main concepts of OOP

This is a basic introduction. The four OOP concepts will be explored in
detail in separate lessons.

------------------------------------------------------------------------

## 2. What is OOP?

**Object-Oriented Programming (OOP)** is a programming approach in which
we organize a program around **classes and objects**.

An object can contain:

-   **Data** --- information or attributes
-   **Methods** --- functions that describe what the object can do

For example, a bank account has data such as its account holder and
balance. It can also perform operations such as depositing money,
withdrawing money, and checking the balance.

OOP allows us to keep related data and operations together in one
structure.

------------------------------------------------------------------------

## 3. What is a class?

A **class** is a blueprint or template used to create objects.

A class describes what data and functionality its objects can have.
Creating a class does not automatically create every object of that
class; objects are created from the class.

### Example

``` python
class Student:
    def study(self):
        print("The student is studying")
```

Here:

-   `class` is the keyword used to define a class.
-   `Student` is the class name.
-   `study()` is a method defined inside the class.

The class describes a type of object called `Student`.

------------------------------------------------------------------------

## 4. What is an object?

An **object** is an instance of a class.

We create an object by calling the class, similar to calling a function.

``` python
class Student:
    def study(self):
        print("The student is studying")


student1 = Student()
student2 = Student()

student1.study()
student2.study()
```

Output:

``` text
The student is studying
The student is studying
```

In this example:

-   `Student` is the class.
-   `student1` is an object of the `Student` class.
-   `student2` is another object of the `Student` class.

Both objects are created from the same class, but they are separate
objects.

### Class and object comparison

  -----------------------------------------------------------------------
  Class                               Object
  ----------------------------------- -----------------------------------
  Blueprint or template               Instance created from a class

  Defines attributes and methods      Has its own instance data and can
                                      use the class's methods

  Example: `Student`                  Example: `student1 = Student()`
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Why do we use classes and objects?

Imagine we want to store information about three students.

### Without using a class

``` python
student1_name = "Hameed"
student1_age = 21

student2_name = "Sandesh"
student2_age = 22

student3_name = "Hasti"
student3_age = 20
```

As the number of students increases, managing separate variables becomes
inconvenient. We also need to write separate functions to work with
their information.

### Using a class

``` python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print("Name:", self.name)
        print("Age:", self.age)


student1 = Student("Hameed", 21)
student2 = Student("Sandesh", 22)
student3 = Student("Hasti", 20)

student1.display()
student2.display()
student3.display()
```

Now the data and the related method are grouped together inside the
`Student` class.

### Advantages of using classes and objects

1.  **Organization** --- related data and methods are kept together.
2.  **Reusability** --- one class can be used to create many objects.
3.  **Maintainability** --- code is easier to understand and update when
    organized well.
4.  **Modularity** --- a program can be divided into classes that
    represent different responsibilities.
5.  **Modeling real-world entities** --- objects can represent students,
    accounts, employees, products, and many other things.

OOP is not always better than every other programming approach. For
small scripts or simple tasks, regular functions and variables may be
sufficient. Classes become especially useful when we need to manage many
related entities or organize a larger application.

------------------------------------------------------------------------

## 6. What is `__init__()`?

`__init__()` is a special method that Python calls when a new object is
initialized.

It is commonly used to set up the object's initial attributes.

``` python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age


student1 = Student("Hameed", 21)

print(student1.name)
print(student1.age)
```

Output:

``` text
Hameed
21
```

When we write:

``` python
student1 = Student("Hameed", 21)
```

Python creates a new `Student` object and calls its `__init__()` method
to initialize that object.

------------------------------------------------------------------------

## 7. What is `self` in Python?

`self` refers to the **current object** on which a method is being
called.

It allows the method to access or modify that particular object's
attributes and call its other methods.

`self` is not a Python keyword. It is the conventional name used for the
first parameter of an instance method.

### Example

``` python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print("Name:", self.name)
        print("Age:", self.age)


student1 = Student("Hameed", 21)
student2 = Student("Sandesh", 22)

student1.display()
student2.display()
```

Output:

``` text
Name: Hameed
Age: 21
Name: Sandesh
Age: 22
```

### How does `self` work here?

When we call:

``` python
student1.display()
```

Python passes `student1` as the first argument to the instance method.
Therefore, inside `display()`, `self` refers to `student1`.

When we call:

``` python
student2.display()
```

`self` refers to `student2`.

That is why the same method can display different information for
different objects.

### Understanding `self.name`

Inside the constructor:

``` python
self.name = name
```

-   `self.name` refers to the `name` attribute belonging to the current
    object.
-   `name` is the parameter receiving the value passed during object
    creation.

For example:

``` python
student1 = Student("Hameed", 21)
```

The value `"Hameed"` is assigned to `student1`'s `name` attribute.

### Is `self` mandatory as a name?

The first parameter of an instance method is required to receive the
object, but it can technically have another name. However, Python
programmers conventionally use `self`, and you should use it in your
code.

------------------------------------------------------------------------

## 8. Instance attributes and methods

### Instance attributes

Instance attributes store data associated with a particular object.

``` python
self.name = name
self.age = age
```

Each object can have different values.

### Instance methods

Instance methods are functions defined inside a class that operate on an
object. They normally take `self` as their first parameter.

``` python
def display(self):
    print(self.name)
```

Here, `display()` uses the current object's `name` attribute.

------------------------------------------------------------------------

## 9. A practical example: ATM class

Let's use a simple ATM example to combine the concepts of class, object,
attributes, methods, and `self`.

``` python
class Atm:
    def __init__(self, balance=0):
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > 0 and amount <= self.balance:
            self.balance -= amount
        else:
            print("Invalid amount or insufficient balance")

    def check_balance(self):
        print("Your balance is:", self.balance)


account1 = Atm(10000)
account2 = Atm(5000)

account1.deposit(2000)
account1.withdraw(1000)

account1.check_balance()
account2.check_balance()
```

Output:

``` text
Your balance is: 11000
Your balance is: 5000
```

### What does this example demonstrate?

-   `Atm` is a class.
-   `account1` and `account2` are objects.
-   `balance` is an instance attribute.
-   `deposit()`, `withdraw()`, and `check_balance()` are methods.
-   `self` refers to the particular account object being used.
-   Each object maintains its own balance.

This is one of the practical benefits of OOP: we can create multiple
independent objects from the same class.

------------------------------------------------------------------------

## 10. The four pillars of OOP

There are four commonly taught fundamental concepts, often called the
**four pillars of OOP**.

### 1. Inheritance

Inheritance allows a child class to acquire attributes and methods from
a parent class.

It supports code reuse and relationships between classes.

### 2. Encapsulation

Encapsulation means bundling data and the methods that operate on that
data together, while providing controlled ways to access or modify the
data.

### 3. Abstraction

Abstraction exposes essential functionality while hiding unnecessary
implementation details.

In Python, abstract base classes and abstract methods can be used to
define a common contract for child classes.

### 4. Polymorphism

Polymorphism means that the same interface or operation can have
different behaviors depending on the object.

Examples include method overriding, duck typing, and operator
overloading.

> Each of these four concepts will be explained in detail in its own
> lesson.

------------------------------------------------------------------------

## 11. Quick recap

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  OOP                                 Programming approach organized
                                      around classes and objects

  Class                               Blueprint used to create objects

  Object                              Instance of a class

  Attribute                           Data associated with an object or
                                      class

  Method                              Function defined inside a class

  `__init__()`                        Initializes a newly created object

  `self`                              Refers to the current object in an
                                      instance method

  Inheritance                         Acquiring functionality from
                                      another class

  Encapsulation                       Bundling data and methods with
                                      controlled access

  Abstraction                         Exposing essential functionality
                                      and hiding implementation details

  Polymorphism                        Same interface, different behavior
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Final conclusion

Object-Oriented Programming helps us organize programs by representing
related data and functionality using classes and objects.

A class defines the structure and behavior, while objects are individual
instances created from that class. The `self` parameter allows instance
methods to work with the specific object on which they are called.

As applications become larger, classes and objects can help make code
more organized, reusable, modular, and maintainable.

The four fundamental OOP concepts---in­heritance, encapsulation,
abstraction, and polymorphism---provide additional ways to structure and
design object-oriented programs.
