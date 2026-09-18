# Improving Virtual Function Performance by Merging Calls

Calling a virtual function once is usually acceptable. However, if a program calls virtual functions repeatedly in a hot path, the accumulated cost can become unacceptable.

Therefore, the best way to optimize virtual function performance is usually not to make each individual virtual call slightly faster, but to:

> **Reduce the number of virtual function calls.**

In general, heterogeneous containers require some form of dynamic polymorphism. Whether a heterogeneous container is truly unavoidable depends on the business requirements, but this article assumes that one must be used and discusses how to reduce the number of virtual calls within that constraint.

## Merging Multiple Virtual Calls in One Operation

Consider a simple `print` example:

```cpp
#include <iostream>
#include <memory>
#include <numbers>
#include <vector>

class Shape {
public:
    virtual double area() const = 0;
    virtual double perimeter() const = 0;

    virtual ~Shape() = default;
};

class Circle final : public Shape {
public:
    explicit Circle(double radius)
        : radius_(radius)
    {
    }

    double area() const override
    {
        return std::numbers::pi * radius_ * radius_;
    }

    double perimeter() const override
    {
        return 2.0 * std::numbers::pi * radius_;
    }

private:
    double radius_;
};

class Rectangle final : public Shape {
public:
    Rectangle(double width, double height)
        : width_(width), height_(height)
    {
    }

    double area() const override
    {
        return width_ * height_;
    }

    double perimeter() const override
    {
        return 2.0 * (width_ + height_);
    }

private:
    double width_;
    double height_;
};

void print(const Shape& shape)
{
    std::cout << "area: " << shape.area() << '\n';
    std::cout << "perimeter: " << shape.perimeter() << '\n';
}
```

Every call to `print` invokes two virtual functions:

```cpp
shape.area();
shape.perimeter();
```

Instead, `print` itself can be made virtual, with a default implementation in the base class:

```cpp
class Shape {
public:
    virtual double area() const = 0;
    virtual double perimeter() const = 0;

    virtual void print() const
    {
        std::cout << "area: " << area() << '\n';
        std::cout << "perimeter: " << perimeter() << '\n';
    }

    virtual ~Shape() = default;
};
```

The concrete classes are declared `final`:

```cpp
class Circle final : public Shape {
public:
    explicit Circle(double radius)
        : radius_(radius)
    {
    }

    double area() const override
    {
        return std::numbers::pi * radius_ * radius_;
    }

    double perimeter() const override
    {
        return 2.0 * std::numbers::pi * radius_;
    }

private:
    double radius_;
};
```

The caller now performs one top-level operation:

```cpp
shape.print();
```

`Circle` does not need to override `print()`. The default implementation in `Shape` is sufficient.

Declaring leaf classes `final` gives the compiler more information for devirtualization and inlining. When optimization succeeds, the caller dynamically dispatches `print()` once, while the calls to `area()` and `perimeter()` inside it can be resolved and inlined for the concrete final type.

This is an optimization opportunity rather than an unconditional language guarantee, so generated assembly or benchmarks should be checked when the distinction matters.

A complete example follows:

```cpp
#include <iostream>
#include <memory>
#include <numbers>
#include <vector>

class Shape {
public:
    virtual double area() const = 0;
    virtual double perimeter() const = 0;

    virtual void print() const
    {
        std::cout << "area: " << area() << '\n';
        std::cout << "perimeter: " << perimeter() << '\n';
    }

    virtual ~Shape() = default;
};

class Circle final : public Shape {
public:
    explicit Circle(double radius)
        : radius_(radius)
    {
    }

    double area() const override
    {
        return std::numbers::pi * radius_ * radius_;
    }

    double perimeter() const override
    {
        return 2.0 * std::numbers::pi * radius_;
    }

private:
    double radius_;
};

class Rectangle final : public Shape {
public:
    Rectangle(double width, double height)
        : width_(width), height_(height)
    {
    }

    double area() const override
    {
        return width_ * height_;
    }

    double perimeter() const override
    {
        return 2.0 * (width_ + height_);
    }

private:
    double width_;
    double height_;
};

int main()
{
    std::vector<std::unique_ptr<Shape>> shapes;

    shapes.push_back(std::make_unique<Circle>(2.0));
    shapes.push_back(std::make_unique<Rectangle>(3.0, 4.0));

    for (const auto& shape : shapes) {
        shape->print();
    }
}
```

## Using `std::variant` and `std::visit`

Another option is to use `std::variant` and `std::visit` directly:

```cpp
#include <iostream>
#include <numbers>
#include <variant>
#include <vector>

class Circle {
public:
    explicit Circle(double radius)
        : radius_(radius)
    {
    }

    double area() const
    {
        return std::numbers::pi * radius_ * radius_;
    }

    double perimeter() const
    {
        return 2.0 * std::numbers::pi * radius_;
    }

private:
    double radius_;
};

class Rectangle {
public:
    Rectangle(double width, double height)
        : width_(width), height_(height)
    {
    }

    double area() const
    {
        return width_ * height_;
    }

    double perimeter() const
    {
        return 2.0 * (width_ + height_);
    }

private:
    double width_;
    double height_;
};

using Shape = std::variant<Circle, Rectangle>;

void print(const Shape& shape)
{
    std::visit(
        [](const auto& concrete_shape) {
            std::cout
                << "area: "
                << concrete_shape.area()
                << '\n';

            std::cout
                << "perimeter: "
                << concrete_shape.perimeter()
                << '\n';
        },
        shape
    );
}

int main()
{
    std::vector<Shape> shapes;

    shapes.emplace_back(Circle{2.0});
    shapes.emplace_back(Rectangle{3.0, 4.0});

    for (const auto& shape : shapes) {
        print(shape);
    }
}
```

`std::visit` performs one type dispatch. Inside the visitor, `concrete_shape` has a concrete static type, so calls such as `area()` and `perimeter()` can be inlined.

However, `std::variant` is a sum type with a fixed set of alternatives:

```cpp
using Shape = std::variant<Circle, Rectangle>;
```

Adding `Triangle` requires changing the type definition:

```cpp
using Shape = std::variant<Circle, Rectangle, Triangle>;
```

Therefore, `std::variant` is less flexible than an open virtual inheritance hierarchy. It works well for a closed set of types, but it cannot be extended with arbitrary new types without modifying the original type definition.

## Reducing Two Calls to One Is Usually Not Enough

The `print` example is trivial. In practice, the difference between one virtual call and two virtual calls is usually insignificant, especially when printing also involves formatting and I/O.

The important opportunity is to merge:

\[
N \text{ virtual calls}
\]

into:

\[
1 \text{ virtual call}
\]

To do that, the structure of the heterogeneous container must change.

# From `vector<shape>` to `vector<vector_of_shape>`

A traditional heterogeneous container is commonly represented as:

```cpp
std::vector<std::unique_ptr<Shape>>
```

For example:

```cpp
class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Circle final : public Shape {
public:
    explicit Circle(double radius)
        : radius_(radius)
    {
    }

    double area() const override
    {
        return std::numbers::pi * radius_ * radius_;
    }

private:
    double radius_;
};

class Rectangle final : public Shape {
public:
    Rectangle(double width, double height)
        : width_(width), height_(height)
    {
    }

    double area() const override
    {
        return width_ * height_;
    }

private:
    double width_;
    double height_;
};
```

The total area is calculated as follows:

```cpp
double sum_area(
    const std::vector<std::unique_ptr<Shape>>& shapes)
{
    double result = 0.0;

    for (const auto& shape : shapes) {
        result += shape->area();
    }

    return result;
}
```

For `N` shapes, this performs `N` virtual function calls.

It also has additional costs:

- The vector stores pointers rather than objects.
- Each access requires pointer indirection.
- Objects can be scattered across the heap.
- Adjacent objects can have different dynamic types.
- `area()` is difficult to inline into the loop.
- The loop is difficult to auto-vectorize.

In some applications, the heterogeneous container can instead be organized conceptually as:

```text
vector<vector_of_shape>
```

For example:

```text
[
    vector<Circle>,
    vector<Rectangle>,
    vector<Triangle>
]
```

Each inner vector contains shapes of one concrete type, while different inner vectors may contain different concrete types.

## A Complete Batch-Based Implementation

First, define an interface for a vector of shapes:

```cpp
class VectorOfShape {
public:
    virtual double sum_area() const = 0;
    virtual ~VectorOfShape() = default;
};
```

Then implement a homogeneous vector for any concrete shape type:

```cpp
template<class T>
class VectorOfShapeImpl final : public VectorOfShape {
public:
    explicit VectorOfShapeImpl(std::vector<T> values)
        : values_(std::move(values))
    {
    }

    double sum_area() const override
    {
        double result = 0.0;

        for (const T& value : values_) {
            result += value.area();
        }

        return result;
    }

private:
    std::vector<T> values_;
};
```

Here is the complete example:

```cpp
#include <iostream>
#include <memory>
#include <numbers>
#include <utility>
#include <vector>

class Circle {
public:
    explicit Circle(double radius)
        : radius_(radius)
    {
    }

    double area() const
    {
        return std::numbers::pi * radius_ * radius_;
    }

private:
    double radius_;
};

class Rectangle {
public:
    Rectangle(double width, double height)
        : width_(width), height_(height)
    {
    }

    double area() const
    {
        return width_ * height_;
    }

private:
    double width_;
    double height_;
};

class VectorOfShape {
public:
    virtual double sum_area() const = 0;
    virtual ~VectorOfShape() = default;
};

template<class T>
class VectorOfShapeImpl : public VectorOfShape {
public:
    explicit VectorOfShapeImpl(std::vector<T> values)
        : values_(std::move(values))
    {
    }

    double sum_area() const override
    {
        double result = 0.0;

        for (const T& value : values_) {
            result += value.area();
        }

        return result;
    }

private:
    std::vector<T> values_;
};

using ShapeVectors =
    std::vector<std::unique_ptr<VectorOfShape>>;

double sum_area(const ShapeVectors& vectors)
{
    double result = 0.0;

    for (const auto& vector : vectors) {
        result += vector->sum_area();
    }

    return result;
}

int main()
{
    std::vector<Circle> circles;
    circles.emplace_back(1.0);
    circles.emplace_back(2.0);
    circles.emplace_back(3.0);

    std::vector<Rectangle> rectangles;
    rectangles.emplace_back(2.0, 3.0);
    rectangles.emplace_back(4.0, 5.0);

    ShapeVectors vectors;

    vectors.push_back(
        std::make_unique<VectorOfShapeImpl<Circle>>(
            std::move(circles)
        )
    );

    vectors.push_back(
        std::make_unique<VectorOfShapeImpl<Rectangle>>(
            std::move(rectangles)
        )
    );

    std::cout << sum_area(vectors) << '\n';
}
```

The virtual call now occurs here:

```cpp
vector->sum_area();
```

It applies to an entire batch rather than one shape.

If there are one million shapes but only two batches, the number of virtual calls is reduced from one million to two.

After entering:

```cpp
VectorOfShapeImpl<Circle>::sum_area()
```

the implementation processes a concrete `std::vector<Circle>`:

```cpp
for (const Circle& circle : circles) {
    result += circle.area();
}
```

The compiler knows the concrete type, so `Circle::area()` can be inlined. The objects are also stored contiguously, which improves cache locality and creates better opportunities for prefetching, loop optimization, and auto-vectorization.

This is the case in which merging virtual calls can produce a substantial performance improvement.

## Business Constraints

Changing:

```text
vector<shape>
```

into:

```text
vector<vector_of_shape>
```

requires cooperation from the business logic because it changes how objects are organized. In many applications, however, such an adjustment is possible. Batch processing is already a common design pattern.

If a particular application cannot be reorganized this way, please show it and we can find a proper way together.

## SoA and DOP

After grouping objects by concrete type, the data layout can be optimized further with a Structure of Arrays approach. At that point, the design is moving from Object-Oriented Programming toward Data-Oriented Programming. The details of SoA and DOP are beyond the scope of this article.

## Sorting

The benefit can be even greater for sorting. With a traditional heterogeneous container, the comparison function repeatedly invokes virtual functions and may also perform additional type checks. With `vector<vector_of_shape>`, each homogeneous vector can be sorted without virtual calls or repeated dynamic type checks.

## The Interface-Explosion Problem

This design has an important drawback. To process an entire batch with one virtual call, operations such as `sum_area`, `sort_by_area`, and other combinations must be added to the virtual interface.

The number of possible combined operations is effectively unbounded, so an initially simple virtual interface can become large and unattractive.

## Existential Types and JIT Compilation

A language with existential types and JIT compilation could potentially express this structure more naturally. An existential type could hide the concrete element type of each batch, while the JIT compiler could specialize generic batch algorithms for the concrete type encountered at runtime.


# Conclusion

Calling a virtual function once is usually not a problem. The real performance issue appears when a hot loop performs dynamic dispatch separately for every object.

The simplest optimization is to merge several related operations into one virtual operation. For example:

```cpp
shape.area();
shape.perimeter();
```

can be organized as:

```cpp
shape.print();
```

with `final` helping the compiler devirtualize and inline the internal calls.

However, the difference between one and two virtual calls is usually small.

A much more important optimization is to change:

```text
vector<shape>
```

into:

```text
vector<vector_of_shape>
```

Each inner vector stores one concrete type, while different inner vectors may store different types. This changes dispatch from once per object to once per batch.

Inside a batch, the program operates on an ordinary `vector<T>`, enabling contiguous memory access, inlining, loop optimization, auto-vectorization, and possible SoA improvements. Sorting can benefit even more because repeated virtual calls and type checks can be removed from the comparison path.

The core principle is:

> **Do not make every object pay the cost of dynamic dispatch separately. Perform type dispatch once, then process as much data as possible using the concrete type.**
