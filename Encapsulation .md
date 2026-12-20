# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
class Rectangle:
    def __init__(self, length: float = 5.0, breadth: float = 3.0) -> None:
        self.__length = length
        self.__breadth = breadth
        self.display_dimensions()

    def display_dimensions(self) -> None:
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")


if __name__ == "__main__":
    rect = Rectangle(10, 4)
## Output
Length: 10
Breadth: 4
## Result
Encapsulation is demonstrated using Python's double-underscore name mangling on __length and __breadth, which are initialized in __init__() and printed from inside Rectangle upon instantiation.
