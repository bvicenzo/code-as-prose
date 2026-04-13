# Testing Philosophy

## Core premise

Tests are not just verification — they are the living specification of the system. A well-structured test suite tells anyone reading it exactly what the system does, under which conditions, and why. If the tests pass but mislead the reader, they have failed their most important purpose.

The structure of a test suite is not a list of scenarios. It is a decision tree that mirrors the execution flow of the code being tested. This principle is not tied to any language or framework — it applies wherever tests are written.

---

## The decision tree

### Structure mirrors the code flow

Every test suite has a natural structure that mirrors the code it describes. Every early return, every guard clause, every conditional branch has a corresponding place in the tree.

The three levels of the tree serve distinct purposes:

- **Describe** — *what*: the unit, feature, or behaviour being described
- **Context** — *state*: the conditions under which the behaviour occurs
- **Example** — *behaviour*: what the system does under those conditions

These three levels are not interchangeable. Mixing them at the same level destroys the structure and makes the tree unreadable.

### Early returns are the outermost contexts

The tree follows the same order as the code. Conditions that cause an early return or a guard clause are the outermost contexts. The happy path — where all conditions are met and the code executes correctly — is always last.

This is not a convention. It is a direct consequence of mirroring the code. In the code, early returns are evaluated first. In the tree, they appear first. When the tree mirrors the code, a reader who knows one can navigate the other without effort.

```
cancel:
  → already cancelled?        early return — outermost context in the tree
  → all items delivered?      early return — next context in the tree
  → perform cancellation      happy path  — last context in the tree
```

### The happy path is always last

Within any group, the example or context that represents a successful outcome is always the last one. It is the one that survives all the guard clauses — so it appears after all of them.

### Nested contexts use conjunctions

A nested context is always a conjunction of its parent's premise and its own. It is never independent. Using the same opening word at a nested level implies independence — as if the parent premise did not exist.

Use `and` when both premises are true. Use `but` when the parent is true and the nested condition introduces a contrasting constraint.

```
when order is not cancelled        parent premise
  and items have not been delivered   conjunction — both are true
    → cancels the order               happy path

when product is available          parent premise
  but stock is reserved               conjunction — parent true, contrast introduced
    → refuses the purchase
```

### Boundary cases are first-class citizens

The case that sits exactly at the boundary of a rule is not redundant — it is the most important case. It is where bugs live. Every boundary must be an explicit example.

A test suite that covers only the failing case and a generic passing case is incomplete. The boundary between them is as important as either side.

### When a rule does not apply, document it explicitly

When a condition makes a subsequent rule irrelevant, that irrelevance is documented as an explicit example — not omitted. Omitting it leaves the reader wondering whether the case was forgotten or intentional.

```
length validation:
  when name is not sent
    → does not validate length       explicit — length is irrelevant here
  when name is sent
    and name has less than 2 characters
      → requires at least 2 characters
    and name has exactly 2 characters    boundary — explicit
      → accepts the given name
    and name has more than 2 characters
      → accepts the given name
```

---

## Definitions

### Defined once, at the exact node where their premise is introduced

Every definition — a test fixture, a shared variable, a subject under test — belongs to exactly one node in the tree: the node where the premise it represents is introduced. Not above it, not below it.

A definition placed above its natural node makes an assumption that was never declared as a premise. It creates a hidden context — a condition that affects the behaviour being tested but is never named in the tree.

### A redefined definition is always a symptom

A definition that needs to be redefined in a nested context is never the problem — it is the signal of one of two things:

- There is a **hidden context** that was never named. The outer definition silently assumed a state that was never declared as a premise.
- The definition is **in the wrong position** — it was placed at a parent node, but it only makes sense inside a specific child context.

The hidden context may be several levels above the redefinition. Finding where it belongs requires reading the entire tree, not just the point where the symptom appeared.

A redefinition anywhere in the tree is a signal to stop and evaluate the entire structure — not to accept the redefinition and move on.

---

## The tree is always a whole

### Any change requires evaluating the entire tree

The spec tree represents the current behaviour of the system. Any change to the code — adding a rule, removing a rule, changing a condition — requires evaluating the entire tree, not just the affected leaf.

Sometimes a change only adds a new leaf. Sometimes it restructures a branch. Sometimes it reaches the first contexts directly under the root. The scope of the change in the tree is determined by reading the tree as a whole — not by finding the nearest context and appending to it.

A well-structured tree makes this evaluation straightforward, even when the change is large. It is not necessarily a small amount of work — but it is always clear work. You can see exactly what changed, what still makes sense, and what needs to be restructured.

A poorly structured tree makes even small changes dangerous. When the tree does not reflect the code, there is no reliable way to know where a change belongs. In the worst case, it is easier to read the code and rewrite the tests from scratch than to understand a tree that was never honest about the system.

### When code changes, obsolete contexts must be removed

When a condition is removed from the code — a feature flag is retired, a rule is simplified, a guard clause is deleted — any context that existed solely to represent that condition must also be removed.

Its children do not stay wrapped in a now-meaningless shell. They are promoted, and their conjunctions are updated to reflect their new position in the tree.

```
# a feature flag is removed from the code

// not acceptable — the shell context is left behind
describe "my_method" do
  context "when feature flag X is enabled" do   # this premise no longer exists
    context "and user is admin" do
      → grants access
    end
    context "and user is not admin" do
      → denies access
    end
  end
end

// correct — shell removed, children promoted, conjunctions updated
describe "my_method" do
  context "when user is admin" do
    → grants access
  end
  context "when user is not admin" do
    → denies access
  end
end
```

Leaving an obsolete context is not a minor omission. It is misinformation. Anyone reading the test will believe the condition still exists in the system. The tests pass, but they are lying about the code they describe.

The work required to promote the children and rename the conjunctions is small. The only obstacle is the willingness to treat the tree as a whole.

---

## Clean examples

### No hidden contexts inside examples

A conditional inside an example is a hidden context. Each branch of a conditional represents a different state of the system — and each state deserves its own named context and its own example.

An example with a conditional is an example that cannot be read as a single, clear statement of behaviour.

### No hidden structure inside iterations

Generating examples or contexts through iteration hides structure. Each case must be explicit and readable on its own. A reader should be able to understand any individual example without tracing the iteration that produced it.

### One assertion, one behaviour

An example that loops through a collection and asserts on each element is testing multiple behaviours in a single example. Either the assertion is about the collection as a whole — in which case it belongs outside the loop — or each element deserves its own explicit example.

### No definitions leaking outside their scope

Helper functions, shared state, and setup logic defined directly in a test file can affect examples in unpredictable ways. Any reusable setup belongs in a shared support location, not inline in the file.

---

## The practical standard

A test suite built on these principles can be read by anyone who understands the domain — without requiring knowledge of the implementation. It tells the full story of the system: what it does, what it refuses to do, under which conditions, and where the boundaries are.

When the code changes, the tree changes with it — honestly, completely, and without leaving behind contexts that no longer exist.

That is what it means for tests to be a living specification.
