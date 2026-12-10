# Clean Code Cheatsheet

One-page reference. Rule names follow Robert C. Martin's terminology; the
explanations are original, condensed restatements. Smell codes use the
catalog's letter groups: **C** comments, **E** environment, **F** functions,
**G** general, **J** Java, **N** names, **T** tests.

## Rules at a Glance

| Area | Rule |
|---|---|
| Functions | Small. One thing. One level of abstraction. Read top-down. |
| Arguments | Fewer is better: 0, then 1, then 2. Three needs a strong reason. No flags, no outputs. |
| Side effects | A function does what its name says and nothing else. |
| Commands vs queries | Change state or return information, not both. |
| Names | Reveal intent. Pronounceable. Searchable. One word per concept. Length grows with scope. |
| Comments | Prefer expressing intent in code. Never leave commented-out code. |
| Errors | Exceptions over return codes. Add context. Don't return or pass null. |
| Boundaries | Wrap third-party APIs. Pin their behaviour with learning tests. |
| Classes | Small by responsibility. One reason to change. High cohesion. |
| Dependencies | Depend on abstractions. Build objects in `main` or factories, not in the code that uses them. |
| Tests | F.I.R.S.T. One concept per test. Test code gets the same care as production code. |
| Design | Passes tests, no duplication, expresses intent, fewest pieces — in that order. |
| Habit | Leave every file a little cleaner than you found it. |

## Formatting

- **Vertical openness** — blank lines separate distinct thoughts.
- **Vertical density** — lines that belong together sit together.
- **Vertical distance** — declare variables near their use; put a called function just below its caller; keep related functions close.
- **Newspaper order** — high-level summary at the top of the file, detail further down.
- **Horizontal** — keep lines short enough to read without scrolling; use spacing to show operator precedence and association; don't align columns of declarations.
- **Indentation** — always indent scopes, even one-line bodies.
- **Team rules** — the team agrees on one style and everyone follows it; consistency beats personal preference.

## Smell Codes

### C — Comments

| Code | Name | Meaning |
|---|---|---|
| C1 | Inappropriate Information | The comment holds what belongs elsewhere: change history, authorship, ticket metadata. |
| C2 | Obsolete Comment | The comment no longer matches the code. Update or delete it. |
| C3 | Redundant Comment | The comment repeats what the code already says clearly. |
| C4 | Poorly Written Comment | If a comment is worth keeping, write it carefully and briefly. |
| C5 | Commented-Out Code | Dead code nobody dares remove. Delete it; version control has it. |

### E — Environment

| Code | Name | Meaning |
|---|---|---|
| E1 | Build Requires More Than One Step | Checking out and building should be one simple command. |
| E2 | Tests Require More Than One Step | Running every test should be one simple command. |

### F — Functions

| Code | Name | Meaning |
|---|---|---|
| F1 | Too Many Arguments | More than three arguments is suspect; group them or split the function. |
| F2 | Output Arguments | Readers expect arguments to be inputs. Change the owning object's state instead. |
| F3 | Flag Arguments | A boolean argument means the function does two things. Split it. |
| F4 | Dead Function | A function nobody calls. Delete it. |

### G — General

| Code | Name | Meaning |
|---|---|---|
| G1 | Multiple Languages in One Source File | Keep the number of languages in a single file to a minimum, ideally one. |
| G2 | Obvious Behavior Is Unimplemented | A function should do what a reader would reasonably expect from its name. |
| G3 | Incorrect Behavior at the Boundaries | Don't trust intuition on edge cases; write a test for each one. |
| G4 | Overridden Safeties | Disabling warnings, failing tests, or checks hides the problem rather than fixing it. |
| G5 | Duplication | Every repeat is a missed abstraction: extract a function, use polymorphism, or apply a template. |
| G6 | Code at Wrong Level of Abstraction | Keep high-level concepts and low-level detail in separate places. |
| G7 | Base Classes Depending on Their Derivatives | A base class should know nothing about its subclasses. |
| G8 | Too Much Information | Keep interfaces narrow; expose few methods and hide data. |
| G9 | Dead Code | Code that can never run. Remove it. |
| G10 | Vertical Separation | Define variables and private functions close to where they're used. |
| G11 | Inconsistency | Do similar things the same way everywhere. |
| G12 | Clutter | Unused variables, empty constructors, pointless comments. Remove them. |
| G13 | Artificial Coupling | Don't tie together things that have no real dependency, such as a general constant parked in a specific class. |
| G14 | Feature Envy | A method that uses another class's data more than its own probably belongs there. |
| G15 | Selector Arguments | Arguments that pick which behaviour runs. Split into separate functions. |
| G16 | Obscured Intent | Dense expressions, cryptic abbreviations, magic numbers. Make the purpose visible. |
| G17 | Misplaced Responsibility | Put code where a reader would expect to find it. |
| G18 | Inappropriate Static | If a function might ever need polymorphic behaviour, make it an instance method. |
| G19 | Use Explanatory Variables | Break a calculation into well-named intermediate values. |
| G20 | Function Names Should Say What They Do | If you must read the body to know what a call does, rename it. |
| G21 | Understand the Algorithm | Know why the code works, not just that the tests pass. |
| G22 | Make Logical Dependencies Physical | If one module relies on another, state it in code rather than assuming it. |
| G23 | Prefer Polymorphism to If/Else or Switch/Case | Allow at most one switch per type selection; it creates polymorphic objects that replace the rest. |
| G24 | Follow Standard Conventions | Follow the team's coding standard; the code itself is the reference. |
| G25 | Replace Magic Numbers with Named Constants | Give raw literals a name that explains them. |
| G26 | Be Precise | Don't be lazy about decisions: handle nulls, concurrency, currency, and rounding deliberately. |
| G27 | Structure over Convention | Enforce design with structure the compiler checks, not with naming habits. |
| G28 | Encapsulate Conditionals | Extract a boolean expression into a function that names the condition. |
| G29 | Avoid Negative Conditionals | Positive conditions are easier to read than negated ones. |
| G30 | Functions Should Do One Thing | If a function has sections, each section is another function. |
| G31 | Hidden Temporal Couplings | When call order matters, make it explicit, for example by passing each result to the next step. |
| G32 | Don't Be Arbitrary | Have a reason for the structure and make that reason visible. |
| G33 | Encapsulate Boundary Conditions | Put `+1` / `-1` adjustments in one named place. |
| G34 | Functions Should Descend Only One Level of Abstraction | Statements in a function sit one level below the function's name. |
| G35 | Keep Configurable Data at High Levels | Defaults and constants live at the top and are passed down. |
| G36 | Avoid Transitive Navigation | A module should know only its direct collaborators; avoid `a.getB().getC()`. |

### J — Java

| Code | Name | Meaning |
|---|---|---|
| J1 | Avoid Long Import Lists by Using Wildcards | Prefer a package wildcard to a long list of single imports. |
| J2 | Don't Inherit Constants | Don't implement an interface just to get its constants; use a static import. |
| J3 | Constants versus Enums | Prefer enums to integer constants; they carry meaning and behaviour. |

### N — Names

| Code | Name | Meaning |
|---|---|---|
| N1 | Choose Descriptive Names | Names carry most of the readability; revisit them as the code changes. |
| N2 | Choose Names at the Appropriate Level of Abstraction | Name the concept, not the implementation behind it. |
| N3 | Use Standard Nomenclature Where Possible | Use known pattern names and the project's shared vocabulary. |
| N4 | Unambiguous Names | A name should leave no doubt about what the thing does. |
| N5 | Use Long Names for Long Scopes | Short names suit tiny scopes; wide scopes need fuller names. |
| N6 | Avoid Encodings | No type or scope prefixes in names. |
| N7 | Names Should Describe Side-Effects | If a getter also creates, say so in the name. |

### T — Tests

| Code | Name | Meaning |
|---|---|---|
| T1 | Insufficient Tests | Test everything that could break. |
| T2 | Use a Coverage Tool | Coverage reports show the gaps in your testing. |
| T3 | Don't Skip Trivial Tests | Cheap to write, and they document behaviour. |
| T4 | An Ignored Test Is a Question about an Ambiguity | Record unclear requirements as disabled tests rather than leaving them unstated. |
| T5 | Test Boundary Conditions | Bugs gather at the edges. |
| T6 | Exhaustively Test Near Bugs | Where you find one bug, look hard for more. |
| T7 | Patterns of Failure Are Revealing | Which tests fail together points at the cause. |
| T8 | Test Coverage Patterns Can Be Revealing | What a failing test does and doesn't execute narrows the search. |
| T9 | Tests Should Be Fast | Slow tests don't get run. |
