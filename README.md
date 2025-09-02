# Flyweight Design Pattern – Java Example

The **Flyweight Pattern** is a structural design pattern that minimizes memory usage by sharing common objects instead of creating new ones repeatedly.  
It is especially useful when you need to create a **large number of similar objects** (e.g., shapes in a drawing program, characters in a text editor, trees in a forest simulation).

---

## 🎯 Intent

- Reduce memory footprint by **reusing shared objects**.
- Separate **intrinsic state** (shared, reusable data) from **extrinsic state** (unique data provided externally).
- Improve performance in applications with many fine-grained objects.

---

## 📂 Class Diagram (UML)

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +draw(x:int, y:int, width:int, height:int, color:Color)
    }

    class Line {
        +Line()
        +draw(x1:int, y1:int, x2:int, y2:int, color:Color)
    }

    class Oval {
        -fill: boolean
        +Oval(f: boolean)
        +draw(x:int, y:int, width:int, height:int, color:Color)
    }

    class ShapeFactory {
        -Map<ShapeType, Shape> shapes
        +getShape(type: ShapeType): Shape
    }

    Shape <|.. Line
    Shape <|.. Oval
    ShapeFactory o-- Shape
