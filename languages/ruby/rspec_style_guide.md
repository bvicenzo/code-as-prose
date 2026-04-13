# RSpec Style Guide

## Core premise

Tests are not just verification — they are the living specification of the system. A well-structured test suite tells anyone reading it exactly what the system does, under which conditions, and why. If the tests pass but mislead the reader, they have failed their most important purpose.

---

## The decision tree

### Structure mirrors the code flow

The spec tree is not a flat list of scenarios. It is a decision tree that mirrors the execution flow of the code being tested. Every early return, every guard clause, every conditional branch has a corresponding place in the tree.

- `describe` — **what**: the method, feature, or behaviour being described
- `context` — **state**: the conditions under which the behaviour occurs
- `it` — **behaviour**: what the system does under those conditions

These three are not interchangeable. Mixing them at the same level is not acceptable.

```ruby
# not acceptable — mixing it with context at the same level
RSpec.describe Order do
  it "is valid"
  context "when status is cancelled" do
    it "does not allow update"
  end
end

# not acceptable — mixing describe with context at the same level
RSpec.describe User do
  describe "#admin?" do ... end
  context "when user is logged in" do ... end
end

# correct — consistent siblings
RSpec.describe Order do
  describe "#cancel" do
    context "when order is already cancelled" do
      it "refuses cancellation"
    end

    context "when order is not cancelled" do
      it "cancels the order"
    end
  end
end
```

Enforced via:
- `Vicenzo/RSpec/InconsistentSiblingStructure`

### Early returns are the outermost contexts

The tree follows the same order as the code. Conditions that cause an early return or a guard clause are placed in the outermost contexts. The happy path — where all conditions are met and the code executes correctly — is always last.

```ruby
def cancel
  return refused(:already_cancelled) if cancelled?         # early return — outermost
  return refused(:items_delivered)   if all_items_delivered?  # early return — next
  perform_cancellation                                      # happy path — last
end
```

```ruby
describe "#cancel" do
  context "when order is already cancelled" do      # early return — outermost
    it "refuses cancellation"
  end

  context "when order is not cancelled" do
    context "and all items have been delivered" do  # early return — inner
      it "refuses cancellation"
    end

    context "and items have not been delivered" do  # happy path — last
      it "cancels the order"
    end
  end
end
```

### The happy path is always last

Within any group, the example or context that represents a successful outcome is always the last one. This is not a convention — it is a consequence of mirroring the code flow. The happy path is the one that survives all the guard clauses.

### Nested contexts use `and` and `but` as logical conjunctions

A nested context is always a conjunction of its parent's premise and its own. Using `when` again at a nested level implies independence — as if the parent premise did not exist. Use `and` when both premises are true, and `but` when the parent is true and the nested condition introduces a contrasting constraint.

```ruby
# not acceptable — nested when implies independence
context "when order is not cancelled" do
  context "when items have not been delivered" do  # reads as if independent
    it "cancels the order"
  end
end

# correct — and makes the conjunction explicit
context "when order is not cancelled" do
  context "and items have not been delivered" do  # clearly a conjunction
    it "cancels the order"
  end
end

# correct — but introduces a contrasting constraint
context "when product is available" do
  context "but stock is reserved" do
    it "refuses the purchase"
  end
end
```

Enforced via:
- `Vicenzo/RSpec/NestedContextImproperStart`

### Boundary cases are first-class citizens

The case that sits exactly at the boundary of a rule is not redundant — it is the most important case. It is where bugs live. Every boundary must be an explicit example.

```ruby
describe "length" do
  context "when name is sent" do
    context "and name has less than 2 characters" do
      it "requires at least 2 characters"
    end

    context "and name has exactly 2 characters" do   # boundary — not redundant
      it "accepts the given name"
    end

    context "and name has more than 2 characters" do
      it "accepts the given name"
    end
  end
end
```

### When a validation does not apply, document it explicitly

When a condition makes a subsequent validation irrelevant, that irrelevance is documented as an explicit example — not omitted. This makes the tree complete and prevents future developers from wondering whether the case was forgotten or intentional.

```ruby
describe "length" do
  context "when name is not sent" do
    it "does not validate name length"  # explicit — length is irrelevant here
  end

  context "when name is sent" do
    context "and name has less than 2 characters" do
      it "requires at least 2 characters"
    end

    context "and name has exactly 2 characters" do
      it "accepts the given name"
    end

    context "and name has more than 2 characters" do
      it "accepts the given name"
    end
  end
end
```

---

## `let` and `subject`

### Defined once, at the exact node where their premise is introduced

Every `let` and `subject` belongs to exactly one node in the tree — the node where the premise it represents is introduced. Not above it, not below it.

```ruby
# not acceptable — subject defined too high, let redefined below
describe "#authorized?" do
  subject(:action) { create(:action) }
  let(:user) { create(:user, :admin) }         # hidden context: assumes admin

  it { expect(action).to be_authorized(user) }

  context "when user is not admin" do
    let(:user) { create(:user, :analyst) }     # redefining — signals hidden context above

    it { expect(action).not_to be_authorized(user) }
  end
end

# correct — each let lives at the node where its premise is introduced
describe "#authorized?" do
  subject(:action) { create(:action) }

  context "when user is admin" do              # the hidden context is now explicit
    let(:user) { create(:user, :admin) }

    it { expect(action).to be_authorized(user) }
  end

  context "when user is not admin" do
    let(:user) { create(:user, :analyst) }

    it { expect(action).not_to be_authorized(user) }
  end
end
```

### A redefined `let` or `subject` is always a symptom

A `let` or `subject` that needs to be redefined in a nested context is never the problem — it is the signal of one of two things:

- There is a **hidden context** that was never named. The outer `let` silently assumed a state that was never declared as a premise.
- The `let` is **in the wrong position** — it was placed at a parent node, but it only makes sense inside a specific child context.

The hidden context may be several levels above the redefinition. Finding where it belongs requires reading the entire tree, not just the point where the symptom appeared.

Enforced via:
- `Vicenzo/RSpec/NestedLetRedefinition`
- `Vicenzo/RSpec/NestedSubjectRedefinition`

---

## Keeping the tree honest

### The tree is always a whole

The spec tree represents the current behaviour of the system. Any change to the code — adding a rule, removing a rule, changing a condition — requires evaluating the entire tree, not just the affected leaf.

Sometimes a change only adds a new leaf. Sometimes it restructures a branch. Sometimes it reaches the first contexts directly under `describe`. The scope of the change in the tree is determined by reading the tree as a whole — not by finding the closest `context` and appending to it.

A well-structured tree makes this evaluation straightforward, even when the change is large. A poorly structured tree makes even small changes dangerous — because the tree no longer reflects the code, and there is no reliable way to know where a change belongs.

### When code changes, obsolete contexts must be removed

When a condition is removed from the code — a feature flag is retired, a rule is simplified, a guard clause is deleted — any context in the tree that existed solely to represent that condition must also be removed. Its children do not stay wrapped in a now-meaningless shell. They are promoted, and their conjunctions are updated accordingly.

```ruby
# a feature flag is removed — the flag no longer exists in the code
# not acceptable — the shell context is left behind
describe "#my_method" do
  context "when toggle X is enabled" do  # this premise no longer exists
    context "and user is admin" do
      it "grants access"
    end

    context "and user is not admin" do
      it "denies access"
    end
  end
end

# correct — shell removed, children promoted, and becomes when
describe "#my_method" do
  context "when user is admin" do
    it "grants access"
  end

  context "when user is not admin" do
    it "denies access"
  end
end
```

Leaving an obsolete context is not a minor omission — it is misinformation. Anyone reading the test will believe the condition still exists in the system. The tests pass, but they are lying.

The work required to promote the children and rename the conjunctions is small. The only obstacle is the willingness to treat the tree as a whole.

---

## Clean examples

### No conditionals inside examples

A conditional inside an `it` block is a hidden context. Each branch must be an explicit context with its own example.

```ruby
# not acceptable — hidden context inside an example
it "grants or denies access" do
  if user.admin?
    expect(result).to eq(:granted)
  else
    expect(result).to eq(:denied)
  end
end

# correct — each branch is an explicit context
context "when user is admin" do
  let(:user) { create(:user, :admin) }
  it "grants access" do
    expect(result).to eq(:granted)
  end
end

context "when user is not admin" do
  let(:user) { create(:user, :client) }
  it "denies access" do
    expect(result).to eq(:denied)
  end
end
```

Enforced via:
- `Vicenzo/RSpec/ConditionalInSpec`

### No dynamic example generation

Iterating over a list to generate contexts or examples hides the structure. Each case must be explicit.

```ruby
# not acceptable — structure is hidden inside an iteration
[:admin, :manager].each do |role|
  context "when role is #{role}" do
    it "grants access" do ... end
  end
end

# correct — each case is explicit and readable
context "when role is admin" do
  let(:role) { :admin }
  it "grants access" do ... end
end

context "when role is manager" do
  let(:role) { :manager }
  it "grants access" do ... end
end
```

Enforced via:
- `Vicenzo/RSpec/DynamicExampleGeneration`

### No `expect` inside iterations

An `expect` inside a loop produces a single example that hides multiple assertions. Either build the data in the iteration and assert once outside, or create one explicit example per attribute.

```ruby
# not acceptable — expect inside iteration
it "returns the expected attributes" do
  response_body[:items].first.each do |attribute, value|
    expect(value).to eq(item.send(attribute).to_s)
  end
end

# correct — iteration builds data, single expect outside
it "returns the expected column names" do
  columns = Item.column_names.map { |column| column.gsub('_cents', '') }
  first_item = response_body[:items].first
  expect(first_item.keys).to match_array(columns.map(&:to_sym))
end

# correct — one explicit example per attribute
it "returns the correct name" do
  first_item = response_body[:items].first
  expect(first_item[:name]).to eq(item.name)
end

it "returns the correct value" do
  first_item = response_body[:items].first
  expect(first_item[:value]).to eq(item.value.to_s)
end
```

Enforced via:
- `Vicenzo/RSpec/IterationInsideExample`

### No method, class, or module definitions inside spec files

Helper methods, stubs, and setup logic defined directly in a spec file leak across examples in unpredictable ways. They belong in `spec/support`.

```ruby
# not acceptable
describe Order do
  def build_order_with_items
    # ...
  end
end

# correct — in spec/support or using let/before
describe Order do
  let(:order) { create(:order, :with_items) }
end
```

Enforced via:
- `Vicenzo/RSpec/LeakyDefinition`

---

## RuboCop configuration

Add the following to the same `.rubocop.yml` from the Ruby Style Guide:

```yaml
##### VICENZO/RSPEC #####

Vicenzo/RSpec/InconsistentSiblingStructure:
  Enabled: true

Vicenzo/RSpec/NestedContextImproperStart:
  Enabled: true

Vicenzo/RSpec/NestedLetRedefinition:
  Enabled: true

Vicenzo/RSpec/NestedSubjectRedefinition:
  Enabled: true

Vicenzo/RSpec/ConditionalInSpec:
  Enabled: true

Vicenzo/RSpec/DynamicExampleGeneration:
  Enabled: true

Vicenzo/RSpec/IterationInsideExample:
  Enabled: true

Vicenzo/RSpec/LeakyDefinition:
  Enabled: true
```
