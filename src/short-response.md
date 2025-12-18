# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Song` and a `MediaItem` have an inheritance relationship because "a song is a type of media item". Meanwhile a team and player have a composition relationship because "a team has many players".

1. A `Car` class and an `Engine` class, where a car contains an engine
2. A `Dog` class and an `Animal` class, where a dog is a type of animal
3. A `Classroom` class and a `Student` class, where a classroom contains multiple students
4. A `Rectangle` class and a `Shape` class, where a rectangle is a type of shape
5. A `Computer` class and a `CPU` class, where a computer contains a CPU
6. A `Manager` class and an `Employee` class, where a manager is a type of employee

### Response 1

1. This is an ***inheritance*** relationship because there is a car and Engine class. The engine is a part of car, not a type of car. A car depends on an engine to function, but an engine is not a car itself.
2. This is an ***inheritance*** relationship because a `Dog` is a type of `Animal`. A dog shares common characteristics with other animals and can inherit properties and behaviors from the Animal class.
3. This is a ***composition*** relationship because a `Classroom` has many `Student` objects. Students exist independently of the classroom, but the classroom is composed of students while they are enrolled.
4. This is an ***inheritance*** relationship because a `Rectangle` is a type of `Shape`. A rectangle shares general shape properties while also having its own specific characteristics.
5. This is a ***composition*** relationship because a `Computer` contains a `CPU`. The CPU is a piece that helps the computer function, but it is not a type of computer.
6. This is an example of an ***inheritance*** relationship because in order to be a `Manager` you must also be an `Employee`. A manager has all the core responsibilities of an employee, plus additional managerial duties.

---

## Question 2

In Problem 1, you are asked to implement a `Song`, `Podcast`, and `Audiobook` classes that all extend the `MediaItem` base class. Each class has their own `play()` method. This demonstrates **polymorphism**.

In your own words, explain what polymorphism means and why it is useful. Use the `MediaItem` example from this assignment to support your explanation.

### Response 2

**Polymorphism** is the ability for different classes to share the same method name but have different behavior depending on the object that is calling the method. It is useful because it allows us to write flexible and reusable code that can work with multiple related objects in the same way.

In this assignment,`MediaItem` is the base `class`, and `Song`, `Podcast`, and `Audiobook` all extend it. Each subclass overrides the `play()` method to provide its own specific behavior. Even though all of these classes use the same play() method name, the output is different based on the type of media item.

For example, the MediaItem class defines a general play() method:
```
play() {
    return `Playing: ${this.title}`;
}
```

The Song class overrides this method to include the artist:
```
play() {
    return `Playing: ${this.title} by ${this.artist}`;
}
```

This demonstrates polymorphism because we can call `play()` on any `MediaItem` object—whether it is a `Song`, `Podcast`, or `Audiobook` and the correct version of the method will run automatically. This makes the code easier to extend and manage, since new media types can be added without changing how the method is called.

---

## Question 3

In JavaScript classes, properties and methods can be either **instance-level** or **static**.

a) What is the difference between an instance property and a static property?

b) Give an example of when you would want to use a static property or method instead of an instance property or method.

### Response 3

a) An ***instance*** property belongs to an individual object created from a class. Each time a new object is created, it gets its own copy of that property. Instance properties are accessed through the object itself.

A ***static*** property belongs to the class as a whole, not to any specific instance.

 It is accessed directly on the class and cannot be accessed through individual objects created from that class. Static properties are typically used for shared data or values that apply to all instances.

b) An example of when I would use a ***static*** property or method is when I need to access functionality that belongs to the class itself without creating a new instance. Static members are useful for shared logic or values that apply to all objects of that class.

 I would use an ***instance*** property or method when I want to create a new object and interact with data or behavior that is specific to that individual object.