Design patterns are essentially language-independent, but are often presented in a language-sensitive way, using either Smalltalk, C++ or Java to illustrate or explain how the pattern works.

The process of "looking for patterns" is called pattern mining. Patterns need to be "recognized" or "discovered", and new ones are "showing up" and being described continually. The original 23 design patterns of the Gang of Four are often grouped into the following three categories:


### Creational Patterns
This group of design patterns deals with the process of object creation: They create objects for you, and help you avoid having to instantiate objects directly. Your program gains more flexibility in deciding which objects need to be created for a given situation.
> 1. Simple Factory: this design pattern returns an instance of one of several possible classes, depending on the data provided to it.
> 2. Factory Method: this design pattern provides a simple decision-making class that returns one of several possible subclasses of an abstract base class, depending on the data that are provided to it.
> 3. Abstract Factory: this design pattern provides an interface to create and return one of several families of related objects.
> 4. Singleton: this design pattern represents a class of which there may be no more than one instance. It thus provides a single point of access to that > instance.
> 5. Builder: this design pattern separates the construction of a complex object from its representation, so that several different representations can 
> be created, depending on the needs of the program.
> 6. Prototype: this design pattern starts with an instantiated class, which it copies or clones to make new instances. These instances can then be further tailored using their public methods.

### Structural Patterns
This group of design patterns deals with the static composition and structure of objects and classes: They help you compose groups of objects into larger structures, such as complex user interfaces and accounting data.
> 1. Adapter: this design pattern can be used to make one class interface match another, for easier programming.
> 1. Bridge: this design pattern separates an object's interface from its implementation, so you can vary them separately.
> 1. Composite: this design pattern creates an object (a composition of objects), each of which may be a simple or composite object.
> 1. Decorator: this design pattern lets you add responsibilities to objects dynamically.
> 1. Façade
> 1. This design pattern is used to make a single class represent an entire subsystem.
> 1. Flyweight
> 1. This design pattern is used for sharing objects, where each instance does not contain its own state, but stores it externally. This approach allows efficient sharing of objects to save space when there are many instances, but only a few different types.
> 1. Proxy
> 1. This design pattern creates a simple object that takes the place of a more complex object which may be invoked later, such as when the program runs in a networked environment.

### Behavioral Patterns
This group of design patterns deals primarily with dynamic interaction among classes and objects: They help you define the communication between objects in your system and how the flow is controlled in a complex program.
Chain of Responsibility
This design pattern allows decoupling between objects by passing a request from one object to the next in a chain until the request is recognized.
Command
This design pattern utilizes simple objects to represent the execution of software commands, and allows you to support logging and undoable commands.
Interpreter
This design pattern provides a definition of how to include language elements within a program.
Iterator
This design pattern formalizes the way we move through a list of data within a class.
Mediator
This design pattern defines how communication between objects can be simplified by using a separate object to keep all objects from having to know about each other.
Observer
This design pattern defines how multiple objects can be notified of a change.
State
This design pattern allows an object to modify its behavior when its internal state changes.
Strategy
This design pattern encapsulates an algorithm inside a class.
Template Method
This design pattern provides an abstract definition of an algorithm.
Visitor
This design pattern adds polymorphic functions to a class non-invasively.


## The Parts of Any Design Pattern

At a minimum, any design pattern must provide the following:

The pattern name
The pattern "intent" (a description of the problem the design pattern is intended to solve)
A description of the solution (possibly with accompanying code and/or usage examples)
A description of the "consequences" (design decisions and compromises made, which may be of help to a user when deciding whether this particular design pattern meets the user's design goals)
There are more elaborate schemes. For example, Design Patterns uses the following sections in its descriptive scheme for each pattern:

Name
Intent
Also know as (alternate terminology)
Applicability
Structure (class or object diagram)
Participants
Collaborations
Consequences
Implementation
Sample Code
Known Uses
Related PatternsAt a minimum, any design pattern must provide the following:

The pattern name
The pattern "intent" (a description of the problem the design pattern is intended to solve)
A description of the solution (possibly with accompanying code and/or usage examples)
A description of the "consequences" (design decisions and compromises made, which may be of help to a user when deciding whether this particular design pattern meets the user's design goals)
There are more elaborate schemes. For example, Design Patterns uses the following sections in its descriptive scheme for each pattern:

* Name
* Intent
* Also know as (alternate terminology)
* Applicability
* Structure (class or object diagram)
* Participants
* Collaborations
* Consequences
* Implementation
* Sample Code
* Known Uses
* Related Patterns