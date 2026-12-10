---
name: oop-design
description: Apply the four core mechanisms of object-oriented programming (encapsulation, abstraction, inheritance, polymorphism), the design principles built on them (SOLID, cohesion and coupling, composition over inheritance, Tell Don't Ask, Law of Demeter), and common OOP anti-patterns when designing, writing, refactoring, or reviewing class-based code. Use for "design these classes", "model this domain", "is this good OOP", "refactor this class hierarchy", "is this a god object", or when explaining OOP fundamentals.
---

# OOP Design

Object-oriented systems rely on four core mechanisms. Get these right first,
then apply the design principles that build on them.

## The four mechanisms

### Encapsulation
Bundle data and the methods that operate on that data inside a single class,
hiding internal state from outside interference.

- Keep fields private; expose behavior, not raw state.
- Let the class enforce its own invariants. Callers should not be able to put
  an object into an invalid state.
- Avoid getters and setters that simply leak every field.

### Abstraction
Expose only essential features and high-level operations while hiding complex
implementation details.

- Name the public interface after what the caller wants, not how it is done.
- Callers should be able to use a class without reading its implementation.
- Don't leak implementation types (database rows, HTTP clients) through the
  interface.

### Inheritance
Allow a subclass to acquire attributes and behaviors from a parent superclass
to promote code reuse.

- Use it only for a true "is-a" relationship where the subclass can stand in
  for the parent everywhere.
- Prefer composition when the goal is only to share code.
- Keep hierarchies shallow.

### Polymorphism
Enable objects of different subclasses to be treated through a shared
superclass interface, each executing its own specific behavior.

- Replace `if`/`switch` chains on type with a method each type implements.
- Write calling code against the shared interface, never the concrete class.

## Design principles built on the mechanisms

### SOLID
- **Single responsibility:** a class has one reason to change.
- **Open/closed:** add behavior by adding code (a new implementation), not by
  editing code that already works.
- **Liskov substitution:** a subclass must work anywhere its parent is
  expected, without surprising the caller.
- **Interface segregation:** prefer several small interfaces over one large
  one; no caller should depend on methods it does not use.
- **Dependency inversion:** depend on abstractions, and pass dependencies in
  rather than constructing them inside the class.

### Assigning responsibilities
- **Information expert:** put a responsibility on the class that holds the
  data needed to carry it out.
- **High cohesion:** everything in a class relates to one focused purpose.
- **Low coupling:** minimise what each class knows about others, so a change
  in one has little effect elsewhere.
- **Tell, don't ask:** tell an object what to do instead of pulling out its
  state and deciding for it.
- **Law of Demeter:** talk only to immediate collaborators. Chains such as
  `order.customer.address.city` are the smell; fluent builders that return
  the same type are fine.
- **Composition over inheritance:** assemble behavior from collaborating
  objects by default. It couples less tightly and can change at runtime.

### Restraint
- **YAGNI and KISS:** don't add interfaces, base classes, or extension points
  for needs that do not exist yet. One implementation rarely needs an
  interface.
- Too many tiny classes is as much a problem as one huge one.

## Anti-patterns to flag

- **God object:** one class that knows or does too much. Split it by
  responsibility.
- **Anemic domain model:** classes that only hold data while the rules live in
  service classes. Move each rule next to the data it protects.
- **Feature envy:** a method that mostly uses another class's data. Move it to
  that class.
- **Yo-yo problem:** a hierarchy so deep the reader must jump up and down it
  to follow the flow. Flatten it or compose.
- **Call super:** subclasses must remember to call the parent method. Use a
  template method with a hook instead.
- **Circle-ellipse problem:** a subtype that cannot honor the parent's
  contract (a `Square` that inherits `setWidth` from `Rectangle`). The "is-a"
  does not hold; don't inherit.
- **Circular dependency:** two classes that each need the other. Extract the
  shared part or introduce an interface.

## Design patterns

When a design problem looks like a known one (choosing an algorithm by type,
creating objects without naming the class, adding behavior without
subclassing, reacting to changes), read
[references/design-patterns.md](references/design-patterns.md). It lists the
Gang of Four patterns by problem, with when to use and when to avoid each.

## How to apply

When designing or writing classes:

1. Identify the data and the operations that belong with it (encapsulation).
2. Define the smallest public interface that serves callers (abstraction).
3. Share behavior through a parent class only where "is-a" really holds;
   otherwise compose (inheritance).
4. Where behavior varies by type, dispatch through a shared interface
   (polymorphism).

When reviewing or refactoring, check each mechanism in turn and flag:

- **Encapsulation:** public mutable fields, invariants enforced by callers.
- **Abstraction:** interfaces that expose internals or mirror the
  implementation step by step.
- **Inheritance:** subclasses that override methods to do nothing or throw,
  deep hierarchies, inheritance used purely for reuse.
- **Polymorphism:** type checks (`instanceof`, type tags) deciding behavior
  that the types themselves should own.

Follow the conventions of the language and codebase in use. Not every problem
needs classes; don't force OOP structure onto simple functions or data.
