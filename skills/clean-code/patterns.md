# Clean Code Techniques

Concrete moves for applying the principles in [SKILL.md](SKILL.md). Each has
when to use it, how, and what it costs. Original wording; smell codes refer to
[cheatsheet.md](cheatsheet.md).

## Functions

### Extract Function
- **When** — A function has sections, a comment introduces a block, or the body mixes abstraction levels (G30, G34).
- **How** — Move the block into a function named for what it does. Repeat until each function does one thing.
- **Trade-off** — More functions to navigate. Worth it only when the names are good; a badly named extraction hides more than it reveals.

### Split a Flag Argument
- **When** — A boolean or selector parameter picks the behaviour (F3, G15).
- **How** — Create one function per behaviour and have callers call the one they mean.
- **Trade-off** — A wider API. If the two paths share most of their code, extract the shared part first.

### Introduce Parameter Object
- **When** — Three or more arguments travel together (F1).
- **How** — Group them into a small type, then look for behaviour that belongs on it.
- **Trade-off** — One more type. Skip it if the grouping has no meaning of its own.

### Separate Command from Query
- **When** — A function both changes state and returns a result callers branch on.
- **How** — Split into a query that reports and a command that acts.
- **Trade-off** — Two calls instead of one, which can matter for atomic operations; keep those combined deliberately and name them clearly.

### Encapsulate Conditional
- **When** — A boolean expression needs thought to read (G28, G29).
- **How** — Extract it into a function or variable with a positive name.
- **Trade-off** — Almost none.

### Explanatory Variable
- **When** — One expression does several steps (G19).
- **How** — Name the intermediate results.
- **Trade-off** — More lines; do not name what is already obvious.

## Types and Classes

### Replace Conditional with Polymorphism
- **When** — The same `switch` or `if` chain on a type appears in several places (G23).
- **How** — Keep a single switch in a factory that creates the right subtype; move each branch into that subtype's method.
- **Trade-off** — Adding a new operation now touches every subtype. If operations change more often than types, a data structure with functions is the better fit.

### Extract Class
- **When** — A class has more than one reason to change, or a group of methods uses only some of the fields.
- **How** — Move those fields and methods into a new class and have the original hold it.
- **Trade-off** — More, smaller classes. Navigation gets longer; each piece gets easier to understand and test.

### Move Method
- **When** — A method uses another class's data more than its own (G14).
- **How** — Move it to the class whose data it uses.
- **Trade-off** — Can pull unwanted dependencies into the target class; sometimes the envy is the lesser problem.

### Hide Delegate
- **When** — Callers reach through one object to get another (G36).
- **How** — Add a method on the first object that does the work, so callers tell it what they want.
- **Trade-off** — The middle object gains pass-through methods. Stop if it becomes mostly delegation.

### Depend on an Abstraction
- **When** — A class is hard to test or change because it names a concrete detail such as a database or clock.
- **How** — Define an interface in terms the class needs, and pass an implementation in.
- **Trade-off** — Indirection. Do it where a real second implementation exists, counting test doubles; not everywhere by default.

## Errors and Boundaries

### Special Case Object
- **When** — Callers repeatedly check for null or catch an exception to handle an ordinary "nothing here" case.
- **How** — Return an object with the same interface whose behaviour is the default: an empty list, a zero-value, a guest user.
- **Trade-off** — Can hide a real error. Use it only when the absent case is normal and has a sensible default.

### Wrap a Third-Party API
- **When** — A library's types or exceptions appear across your code.
- **How** — Put one class in front of it that exposes only what you need and translates its exceptions into your own.
- **Trade-off** — A layer to maintain, and library features stay hidden until you expose them. Pays off on the first upgrade or swap.

### Learning Tests
- **When** — Adopting a library, or relying on behaviour its documentation leaves vague.
- **How** — Write small tests that call the library the way you intend to and assert what you expect.
- **Trade-off** — Tests for code you do not own. They are cheap and they tell you when a new version changes behaviour.

### Code to the Interface You Wish You Had
- **When** — You depend on something not yet built or not yet specified.
- **How** — Define the interface your code wants, build against a fake, and write an adapter when the real thing arrives.
- **Trade-off** — The real API may not fit; the adapter absorbs the difference.

### Extract Try/Catch Bodies
- **When** — Error handling is tangled with the main logic.
- **How** — Let one function handle errors and call another that does the work.
- **Trade-off** — An extra function per handled operation.

## Systems

### Separate Construction from Use
- **When** — Business logic creates its own collaborators with `new` or looks them up globally.
- **How** — Build the object graph in `main`, a factory, or a DI container, and pass dependencies in.
- **Trade-off** — Wiring lives away from the code that uses it. A container adds configuration to learn; start with plain constructors.

### Make Temporal Coupling Explicit
- **When** — Functions must run in a fixed order and nothing enforces it (G31).
- **How** — Have each step return what the next step needs as an argument.
- **Trade-off** — Slightly more verbose signatures.

## Tests

### Build-Operate-Check
- **When** — Any unit test.
- **How** — Three visible parts: set up the data, run the code, assert the result. One concept per test.
- **Trade-off** — Shared setup may need extracting into helpers to keep each test short.

### Test Helpers as a Small Language
- **When** — Tests repeat low-level setup or assertions and the intent gets lost.
- **How** — Write helper functions that read in domain terms and let tests use those.
- **Trade-off** — Helpers are code and need the same care. Keep them simple enough that a failing test is still easy to diagnose.

### Red-Green-Refactor
- **When** — Adding behaviour or fixing a bug.
- **How** — Write a failing test, make it pass with the least code, then clean up with tests green.
- **Trade-off** — Slower for throwaway exploration. Skipping the cleanup step loses most of the benefit.

## Refactoring Safely

### Successive Refinement
- **When** — Working code has grown messy.
- **How** — Change one small thing, run the tests, repeat. Never leave the code broken between steps.
- **Trade-off** — Takes longer than a rewrite looks like it will; fails less often.

### Characterize Before Changing
- **When** — The code has no tests.
- **How** — Write tests that record what it does now, then refactor under them.
- **Trade-off** — The tests may lock in existing bugs. Note those and fix them as separate changes.
