# The Four Pillars of OOP in Python

## Introduction

Object-Oriented Programming (OOP) is a programming approach in which we
organize code using **classes and objects**.

A class groups related data (attributes) and functionality (methods).
Objects are individual instances created from classes.

OOP is commonly explained through four fundamental concepts, known as
the **four pillars of OOP**:

1.  Inheritance
2.  Encapsulation
3.  Abstraction
4.  Polymorphism

These concepts help us organize code, reuse functionality, manage data,
hide unnecessary complexity, and write flexible programs.

This lesson introduces each pillar using simple explanations, real-life
examples, and Python code.

------------------------------------------------------------------------

# 1. Inheritance

## What is inheritance?

**Inheritance is an OOP concept in which a child class can acquire
attributes and methods from a parent class.**

The class whose features are inherited is called the:

-   Parent class
-   Base class
-   Superclass

The class that inherits those features is called the:

-   Child class
-   Derived class
-   Subclass

Inheritance helps us reuse existing code instead of writing the same
functionality repeatedly.

## Real-life example

Imagine an ATM and a PlayZone card system.

Both may have some common functionality, such as:

-   Greeting the user
-   Checking a balance
-   Adding or deducting an amount

A PlayZone system may need additional functionality, such as purchasing
a game.

Instead of writing all the common functionality again, we can create an
`Atm` parent class and inherit it into a `PlayZone` child class.

## Python example

``` python
class Atm:
    def greeting(self):
        print("Welcome to ATM")

    def checkbalance(self):
        print("Checking account balance")


class PlayZone(Atm):
    def purchase_game(self):
        print("Purchasing a game")


p = PlayZone()

p.greeting()
p.checkbalance()
p.purchase_game()
```

Output:

``` text
Welcome to ATM
Checking account balance
Purchasing a game
```

## How does it work?

``` python
class PlayZone(Atm):
```

This means `PlayZone` inherits from `Atm`.

The `PlayZone` object can use the methods defined in `Atm`, even though
those methods are not written again inside `PlayZone`.

It can also define its own methods.

## What is `super()`?

`super()` is commonly used in a child class to call a method from its
parent class.

``` python
class Atm:
    def __init__(self, balance=0):
        self.balance = balance


class PlayZone(Atm):
    def __init__(self, balance=10000):
        super().__init__(balance)


p = PlayZone()
print(p.balance)
```

Output:

``` text
10000
```

Here:

``` python
super().__init__(balance)
```

calls the parent class's constructor to initialize the balance on the
current `PlayZone` object.

It does not create a separate `Atm` object.

## Types of inheritance

Python commonly illustrates five inheritance structures:

  Type           Meaning
  -------------- ------------------------------------------------
  Single         One child inherits from one parent
  Multiple       One child inherits from more than one parent
  Multilevel     A class inherits from a child class in a chain
  Hierarchical   Multiple child classes inherit from one parent
  Hybrid         A combination of inheritance structures

## Why do we use inheritance?

-   To reuse existing code
-   To reduce repeated code
-   To create relationships between classes
-   To extend existing functionality

**Remember:** Inheritance represents an "is-a" relationship in many
designs. For example, a `PlayZone` class may be designed as a
specialized type of `Atm` only if that relationship makes sense for the
application. In real software design, a PlayZone card system might be
better modeled separately from an ATM; the example is for learning
inheritance syntax.

------------------------------------------------------------------------

# 2. Encapsulation

## What is encapsulation?

**Encapsulation means bundling data and the methods that operate on that
data together, while providing controlled ways to access or modify it.**

A class is a common way to group data and related methods.

Encapsulation helps an object manage its own state and maintain valid
data.

## Real-life example: Bank account

Imagine a bank account with a balance of ₹10,000.

A customer should not be able to make an invalid withdrawal that causes
the balance to become negative.

The account should provide operations such as:

-   Deposit
-   Withdraw
-   Check balance

The account's methods can validate transactions before updating the
balance.

## Python example

``` python
class BankAccount:
    def __init__(self, balance=0):
        self.__balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            print("Deposit successful")
        else:
            print("Invalid deposit amount")

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            print("Withdrawal successful")
        else:
            print("Invalid amount or insufficient balance")

    def check_balance(self):
        print("Balance:", self.__balance)


account = BankAccount(10000)

account.deposit(2000)
account.withdraw(3000)
account.check_balance()
```

Output:

``` text
Deposit successful
Withdrawal successful
Balance: 9000
```

## Understanding `__balance`

``` python
self.__balance = balance
```

The double underscore triggers **name mangling** in Python.

It makes direct access through `account.__balance` fail in the usual
way, and helps prevent accidental access or name conflicts.

However, Python does not provide strict private attributes through
double underscores. The mangled name can still be accessed, so it is not
a security mechanism.

## Is using a method automatically encapsulation?

Not necessarily.

For example:

``` python
self.balance = balance
```

is a public attribute. A user can directly change it:

``` python
account.balance = -50000
```

Using methods such as `deposit()` and `withdraw()` is a useful
encapsulation pattern, especially when those methods validate changes.
Using `__balance` adds name hiding, but the important design idea is
that the object manages its own data through appropriate operations.

## Why do we use encapsulation?

-   To keep related data and methods together
-   To control how data is changed
-   To validate values before updating an object's state
-   To help maintain data consistency
-   To reduce accidental misuse of internal attributes

**Remember:** Encapsulation is not simply "put two underscores before a
variable." It is about designing an object so that its data is managed
through appropriate operations.

------------------------------------------------------------------------

# 3. Abstraction

## What is abstraction?

**Abstraction means exposing essential functionality while hiding
unnecessary implementation details.**

It focuses on:

-   What an object should do
-   Rather than all the details of how it does it

In Python, abstract base classes and abstract methods can be used to
define a common contract for child classes.

## Real-life example: ATM

When you use an ATM, you know how to:

-   Withdraw money
-   Deposit money
-   Check your balance

You do not need to understand how the ATM communicates with the bank
server, verifies the transaction, or operates its cash dispenser.

The ATM provides the functionality you need and hides the complex
internal process.

That is the idea of abstraction.

## Abstract classes in Python

Python provides the `abc` module for creating abstract base classes.

-   `ABC` is used as a base class for an abstract class.
-   `@abstractmethod` marks a method that concrete child classes must
    implement.

## Python example

``` python
from abc import ABC, abstractmethod


class Payment(ABC):

    @abstractmethod
    def pay(self, amount):
        pass


class UPI(Payment):
    def pay(self, amount):
        print("Paying through UPI:", amount)


class CreditCard(Payment):
    def pay(self, amount):
        print("Paying through Credit Card:", amount)


upi = UPI()
card = CreditCard()

upi.pay(1000)
card.pay(2000)
```

Output:

``` text
Paying through UPI: 1000
Paying through Credit Card: 2000
```

## How does it work?

The abstract parent class:

``` python
class Payment(ABC):
```

defines a common structure.

The abstract method:

``` python
@abstractmethod
def pay(self, amount):
    pass
```

specifies that a concrete payment class must provide a `pay()` method.

The child classes provide the actual implementation.

If we try to create an object of `Payment` directly, Python raises a
`TypeError` because its abstract method has not been implemented.

## Is an abstract class only a blueprint?

It is often described as a blueprint or contract, and that is a useful
beginner explanation.

An abstract class can also contain normal methods with actual logic. Not
every method in an abstract class needs to be abstract.

## Why do we use abstraction?

-   To define a common interface
-   To hide implementation complexity
-   To make different implementations follow a consistent structure
-   To help developers use functionality without needing to know every
    internal detail

**Remember:** Abstraction defines the required functionality; concrete
classes provide the implementation.

------------------------------------------------------------------------

# 4. Polymorphism

## What is polymorphism?

The word polymorphism means "many forms."

In OOP, **polymorphism means that the same interface or operation can
have different behaviors depending on the object or data type.**

The key idea is that the same code can work with different objects and
get the appropriate behavior.

## Real-life example

Imagine different payment methods:

-   UPI
-   Credit card
-   PayPal

Each payment method performs payment differently, but the application
can use the same operation, `pay()`.

## Python example: Method overriding

``` python
class Atm:
    def greeting(self):
        print("Welcome to ATM")


class PlayZone(Atm):
    def greeting(self):
        print("Welcome to PlayZone")


a = Atm()
p = PlayZone()

a.greeting()
p.greeting()
```

Output:

``` text
Welcome to ATM
Welcome to PlayZone
```

Here, `PlayZone` inherits from `Atm` and provides its own implementation
of `greeting()`.

This is called **method overriding**.

Method overriding is a common way to achieve polymorphism.

## Polymorphism through duck typing

Duck typing means that Python code uses an object based on the behavior
it provides, rather than requiring a particular class or inheritance
relationship.

The idea is:

"If an object has the method I need, I can use that object."

``` python
class Dog:
    def sound(self):
        print("Bow Bow")


class Robot:
    def sound(self):
        print("Beep Beep")


def make_sound(obj):
    obj.sound()


make_sound(Dog())
make_sound(Robot())
```

Output:

``` text
Bow Bow
Beep Beep
```

`Dog` and `Robot` do not inherit from a common parent class.

The function only expects the object to provide a `sound()` method.

This is duck typing.

## Polymorphism through operator overloading

Python's operators can also behave differently depending on the types of
objects.

``` python
print(10 + 20)
print("Hello " + "World")
```

Output:

``` text
30
Hello World
```

The `+` operator performs numeric addition for integers and
concatenation for strings.

This is an example of operator overloading.

## Why do we use polymorphism?

-   To write flexible code
-   To reduce repeated conditional logic
-   To allow different objects to be used through a common interface
-   To make it easier to add new implementations
-   To improve extensibility and maintainability

**Remember:** Polymorphism is not just having the same method name in
several classes. Its power is that the same code can work with different
objects and get the appropriate behavior.

------------------------------------------------------------------------

# 5. Difference between the four pillars

  -----------------------------------------------------------------------
  Pillar                  Main idea               Simple example
  ----------------------- ----------------------- -----------------------
  Inheritance             A child class reuses or `PlayZone` inherits
                          extends a parent class  from `Atm`

  Encapsulation           An object manages its   Account balance is
                          data through controlled changed through deposit
                          operations              and withdrawal methods

  Abstraction             Expose essential        Use an ATM without
                          functionality and hide  knowing its internal
                          implementation          banking process
                          complexity              

  Polymorphism            Same interface,         Different payment
                          different behavior      objects implement
                                                  `pay()` differently
  -----------------------------------------------------------------------

## A simple way to remember

-   **Inheritance:** What can I inherit from another class?
-   **Encapsulation:** How should I manage and protect my object's data?
-   **Abstraction:** What functionality should I expose, and what
    details can I hide?
-   **Polymorphism:** How can the same interface behave differently for
    different objects?

------------------------------------------------------------------------

# 6. Final recap

The four pillars help us design object-oriented programs:

1.  **Inheritance** allows classes to reuse and extend functionality
    from other classes.
2.  **Encapsulation** groups data and related methods, and supports
    controlled access to an object's state.
3.  **Abstraction** exposes essential functionality while hiding
    unnecessary implementation details.
4.  **Polymorphism** allows a common interface or operation to work with
    different objects in different ways.

These concepts are often used together in real applications. For
example, a payment application may use an abstract payment interface,
different payment classes, methods that manage their internal state, and
polymorphic calls to process different payment types.

OOP is a way to organize and design programs. Use these concepts when
they make your code clearer, easier to maintain, and easier to extend.
