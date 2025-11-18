# OOPS and SOLID Principles with Code Examples

## OOPS (Object-Oriented Programming System)

### 1. Class & Object

``` python
class Car:
    def __init__(self, brand, color):
        self.brand = brand
        self.color = color

    def start(self):
        print(f"{self.color} {self.brand} is starting...")

car1 = Car("BMW", "Black")
car1.start()
```

### 2. Encapsulation

``` python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance   # private

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance

acc = BankAccount(1000)
acc.deposit(500)
print(acc.get_balance())
```

### 3. Inheritance

``` python
class Animal:
    def speak(self):
        print("Animal speaks")

class Dog(Animal):
    def speak(self):
        print("Dog barks")

d = Dog()
d.speak()
```

### 4. Polymorphism

``` python
class Cat:
    def sound(self):
        return "Meow"

class Dog:
    def sound(self):
        return "Bark"

for animal in (Cat(), Dog()):
    print(animal.sound())
```

### 5. Abstraction

``` python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def start(self):
        pass

class Car(Vehicle):
    def start(self):
        print("Car starts with key")

v = Car()
v.start()
```

------------------------------------------------------------------------

# SOLID Principles

## S --- Single Responsibility Principle (SRP)

### Good Example

``` python
class Report:
    def generate(self):
        print("Report generated")

class ReportSaver:
    def save(self):
        print("Saving to file")
```

## O --- Open/Closed Principle (OCP)

``` python
from abc import ABC, abstractmethod

class Discount(ABC):
    @abstractmethod
    def calculate(self, amount):
        pass

class NormalDiscount(Discount):
    def calculate(self, amount):
        return amount * 0.90

class VIPDiscount(Discount):
    def calculate(self, amount):
        return amount * 0.70
```

## L --- Liskov Substitution Principle (LSP)

``` python
class Bird:
    def fly(self):
        print("Flying")

class Sparrow(Bird):
    pass
```

## I --- Interface Segregation Principle (ISP)

``` python
class Workable:
    def work(self):
        pass

class Eatable:
    def eat(self):
        pass
```

## D --- Dependency Inversion Principle (DIP)

``` python
class Database(ABC):
    @abstractmethod
    def connect(self):
        pass

class MySQL(Database):
    def connect(self):
        print("Connected to MySQL")

class App:
    def __init__(self, db: Database):
        self.db = db

    def start(self):
        self.db.connect()

app = App(MySQL())
app.start()
```
