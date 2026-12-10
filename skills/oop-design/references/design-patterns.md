# Design Patterns

The 23 Gang of Four patterns, grouped by purpose. Each entry says what the
pattern does and when to reach for it.

A pattern is a named answer to a recurring problem. Start from the problem,
not the pattern: if the code has no such problem today, don't add the pattern.

## Choosing by problem

| Problem | Pattern |
| --- | --- |
| A `switch` on type picks an algorithm | Strategy |
| Behavior changes with an object's internal state | State |
| Callers must not know which concrete class they get | Factory Method, Abstract Factory |
| A constructor has many optional parameters | Builder |
| Add behavior to an object without subclassing | Decorator |
| A third-party interface does not match yours | Adapter |
| A subsystem is too complicated to call directly | Facade |
| Other objects must react when something changes | Observer |
| Requests need queueing, logging, or undo | Command |
| Treat single items and groups the same way | Composite |
| Control or defer access to an object | Proxy |
| Several handlers may each deal with a request | Chain of Responsibility |
| An algorithm has fixed steps with variable parts | Template Method |
| Save and restore an object's state | Memento |

## Creational: how objects get made

- **Factory Method:** a method that subclasses override to decide which class
  to create. Use when a base class knows *when* to create something but not
  *what*.
- **Abstract Factory:** an interface that creates a family of related objects.
  Use when products must be used together (all widgets from one UI theme).
- **Builder:** constructs a complex object step by step. Use when a
  constructor would take many parameters, or the object must be valid only
  once fully assembled. In languages with named or default arguments, those
  usually suffice.
- **Prototype:** creates objects by copying an existing one. Use when setup is
  expensive or the concrete type is only known at runtime.
- **Singleton:** guarantees one instance with global access. Avoid by default:
  it is global state, hides dependencies, and makes testing hard. Create one
  instance at startup and pass it in instead.

## Structural: how objects fit together

- **Adapter:** wraps an object to give it the interface a caller expects. Use
  at the boundary with code you cannot change.
- **Bridge:** separates an abstraction from its implementation so each varies
  independently. Use when two dimensions of variation would otherwise multiply
  subclasses (shape × renderer).
- **Composite:** a tree in which leaves and containers share one interface.
  Use for hierarchies such as file systems, UI trees, or nested expressions.
- **Decorator:** wraps an object in another with the same interface to add
  behavior. Use for stackable, optional features (buffering, logging,
  compression).
- **Facade:** one simple entry point over a complex subsystem. Use when
  callers need only a small part of what the subsystem offers.
- **Flyweight:** shares common state between many small objects to save
  memory. Use only when profiling shows object count is the problem.
- **Proxy:** a stand-in with the same interface that controls access to the
  real object. Use for lazy loading, caching, access checks, or remote calls.

Adapter, Decorator, and Proxy all wrap an object. Adapter changes the
interface, Decorator adds behavior, Proxy controls access.

## Behavioral: how objects communicate

- **Strategy:** puts each algorithm behind a common interface so they can be
  swapped. Use to replace conditionals that choose behavior. If there is one
  method, a plain function often does the job.
- **State:** an object delegates to a state object that it swaps as its state
  changes. Use when many methods branch on the same status field.
- **Observer:** subjects notify registered listeners of changes. Use to
  decouple the thing that changes from the things that react. Watch for
  listener leaks and hard-to-follow update chains.
- **Command:** a request wrapped as an object. Use for undo, queues, retries,
  and audit logs.
- **Template Method:** a base class fixes the steps of an algorithm and
  subclasses fill in some of them. Use for a stable skeleton with small
  variations. Prefer Strategy when the variation should change at runtime.
- **Chain of Responsibility:** passes a request along handlers until one deals
  with it. Use for middleware and event bubbling.
- **Iterator:** walks a collection without exposing its structure. Most
  languages build this in; use the language's own protocol.
- **Mediator:** a central object coordinates a group so members do not refer
  to each other. Use when many-to-many links tangle. Take care it does not
  become a god object.
- **Memento:** captures an object's state so it can be restored, without
  exposing its internals. Use for undo and snapshots.
- **Visitor:** adds operations to a fixed set of classes without editing them.
  Use when the classes are stable and operations change often (syntax trees).
  Avoid when new classes are added often.
- **Interpreter:** represents a grammar as classes and evaluates sentences in
  it. Use only for small, simple languages; otherwise use a parser library.

## Beyond the Gang of Four

- **Dependency Injection:** an object receives its collaborators instead of
  creating them. Constructor injection needs no framework.
- **Repository:** a collection-like interface over data storage, keeping
  persistence out of domain classes.
- **Null Object:** a do-nothing implementation that replaces `null` checks.
- **Value Object:** a small immutable object compared by value (`Money`,
  `DateRange`), replacing bare primitives.

## Using patterns well

- Refactor toward a pattern when duplication or a growing conditional shows
  the need. Don't design it in up front.
- Name classes after the domain first; add the pattern name only if it helps
  the reader (`PricingStrategy` is fine, `AbstractStrategyFactoryManager` is
  not).
- Follow the language. First-class functions replace many single-method
  Strategy, Command, and Observer classes; modules replace Singleton.
- A pattern that adds more classes than the problem had branches has probably
  cost more than it saved.
