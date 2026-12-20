# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def calculate_area(self) -> float:
        pass


class Rectangle(Shape):
    def __init__(self, length: float = 5.0, breadth: float = 3.0) -> None:
        self.length = length
        self.breadth = breadth

    def calculate_area(self) -> float:
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius: float = 4.0) -> None:
        self.radius = radius

    def calculate_area(self) -> float:
        return math.pi * (self.radius ** 2)


if __name__ == "__main__":
    rect = Rectangle()
    circle = Circle()

    print(f"Rectangle Area: {rect.calculate_area():.2f}")
    print(f"Circle Area: {circle.calculate_area():.2f}")
## Output
Rectangle Area: 15.00
Circle Area: 50.27
## Result
The abstract class Shape enforces the calculate_area() contract using Python's abc module, and both Rectangle (default 5.0 × 3.0) and Circle (default radius 4.0) successfully override it to compute their respective areas.
