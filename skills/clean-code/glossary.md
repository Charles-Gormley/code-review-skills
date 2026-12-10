# Clean Code Glossary

Short, original definitions of the terms used in [SKILL.md](SKILL.md).
Alphabetical.

**Abstraction level** — How far a piece of code sits from implementation
detail. Statements in one function should all sit at the same level.

**Adapter** — A thin class that converts an interface you don't control into
the one your code wants to call.

**Boundary** — The place where your code meets code you don't own: a library,
a framework, another team's service, or a module not yet written.

**Boy Scout Rule** — Check code in a little cleaner than you checked it out.

**Cohesion** — How strongly the methods of a class use the same fields. High
cohesion means the class is one idea; low cohesion means it wants to split.

**Command Query Separation (CQS)** — A function either changes state (a
command) or returns information (a query), never both.

**Coupling** — How much one module must know about another. Less is better.

**Data structure** — A type that exposes its data and has little behaviour.
Easy to add new functions over it, hard to add new variants.

**Data Transfer Object (DTO)** — A data structure with public fields and no
behaviour, used to carry data across a boundary.

**Dependency Injection (DI)** — Giving an object its collaborators from
outside rather than letting it create them.

**Dependency Inversion Principle (DIP)** — High-level code depends on
abstractions; details depend on those same abstractions, not the other way
round.

**DRY (Don't Repeat Yourself)** — Each piece of knowledge has one
representation in the code.

**Feature envy** — A method more interested in another class's data than its
own (smell G14).

**F.I.R.S.T.** — The five properties of a clean test: Fast, Independent,
Repeatable, Self-Validating, Timely.

**Flag argument** — A boolean parameter that selects between two behaviours
(smell F3).

**Four Rules of Simple Design** — In priority order: passes all tests, has no
duplication, expresses intent, uses the fewest classes and methods.

**Hybrid** — A type that is half object and half data structure: it has
behaviour and also exposes its internals. It gets the costs of both.

**Intention-revealing name** — A name that tells you why the thing exists and
how it is used without reading its implementation.

**Law of Demeter** — A method calls only methods on itself, its fields, its
parameters, and objects it creates.

**Learning test** — A test written against a third-party API to check your
understanding of it and to flag changes in later versions.

**LeBlanc's Law** — "Later equals never." Cleanup that is postponed does not
happen.

**Magic number** — A literal whose meaning is not evident from context
(smell G25).

**Object** — A type that hides its data and exposes behaviour. Easy to add
new variants, hard to add new functions across all of them.

**Open-Closed Principle (OCP)** — A class is open to extension and closed to
modification: new behaviour arrives as new code, not edits to old code.

**Output argument** — A parameter the function writes its result into
(smell F2).

**Refactoring** — Changing the structure of code without changing its
behaviour, in small steps, with tests passing after each one.

**Separation of concerns** — Keeping unrelated responsibilities, such as
business rules and wiring, in separate places.

**Side effect** — Something a function does beyond what its name promises.

**Single Responsibility Principle (SRP)** — A class or module has one reason
to change.

**Special Case object** — An object that stands in for an exceptional case,
such as "no customer", so callers need no null check or special branch.

**Stepdown Rule** — Order functions so the file reads top to bottom, each
function followed by those one level of abstraction below it.

**Successive refinement** — Get a working draft, then improve its structure
in repeated small passes while keeping the tests green.

**Tell, Don't Ask** — Tell an object what to do rather than asking for its
data and deciding for it.

**Temporal coupling** — A hidden requirement that calls happen in a certain
order (smell G31).

**Test-Driven Development (TDD)** — Writing a failing test first, then just
enough production code to pass it, then cleaning up.

**Three Laws of TDD** — Write no production code without a failing test;
write no more of a test than is needed to fail; write no more production code
than is needed to pass.

**Train wreck** — A chain of calls through several objects, such as
`a.getB().getC().doIt()`. A Law of Demeter violation.

**Unchecked exception** — An exception a caller is not forced to declare or
catch, so adding one does not ripple through every signature above it.
