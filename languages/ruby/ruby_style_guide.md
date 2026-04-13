# Ruby Style Guide

## Core premise

Code is read far more than it is written. Every decision about naming, structure, and formatting should make the code more readable — without requiring any mental translation from the reader.

---

## Naming

### Names reveal intention, not type or structure

The name of a variable, method, or parameter must communicate **what it represents in the domain**, not what it technically is.

```ruby
# not acceptable
i, j, a, r, x, val, res, idx, tmp

# not acceptable — describes structure, not domain
list, array, hash, result, value, index, data, items

# correct — domain names
order, installment_count, active_users, due_date, allowed_roles
```

Single-letter names are not acceptable in any context — block variables, parameters, local variables, no exceptions.

```ruby
# not acceptable
users.map { |u| u.name }
[1, 2, 3].each { |i| puts i }

# correct
users.map { |user| user.name }
[1, 2, 3].each { |number| puts number }
```

Without real domain context, the right name does not exist. `list_a` and `list_b` are just as unacceptable as `a` and `b`.

```ruby
# not acceptable — no domain
list_a.intersection(list_b)

# correct — with domain
requested_permissions.intersection(allowed_permissions)
user_selected_dates.intersection(available_dates)
```

---

## Methods

### One responsibility per method

A method must do one thing. If it needs a name with "and" or "or", or that lists more than one action, it likely needs to be split.

Small methods have better names. A method that does three things never has a perfect name.

### Explicit methods over overloaded operators

When a named method equivalent to an operator exists, use the method. Overloaded operators require the reader to know what they mean in context — the method reveals the intention directly.

```ruby
# avoid — requires implicit knowledge
merged    = defaults | overrides
filtered  = allowed & requested
remaining = all - used

# correct — reads like prose
merged    = defaults.union(overrides)
filtered  = allowed.intersection(requested)
remaining = all.difference(used)
```

The same applies to hashes:

```ruby
# avoid
hash.key?(:name)
hash.value?(42)

# correct — EnforcedStyle: verbose
hash.has_key?(:name)
hash.has_value?(42)
```

Enforced via:
- `Style/PreferredHashMethods` with `EnforcedStyle: verbose`

---

## Inline vs. multiline

### The rule

**If it fits on one line, it must be inline. Multiline is not a style choice — it is a necessity.**

The definition of "fits" is determined by the `Max` value configured in the project's `Layout/LineLength`. If the project uses `Max: 120`, expressions up to 120 characters are inline. If it uses `Max: 90`, the limit is 90. The rule is agnostic to the configured value.

### Reorganise before breaking

When an expression does not fit on one line, the first question is not *"where do I break it?"* — it is *"if I put each method on its own line, does what remains fit on one line?"*

Multiline applies to the **smallest unit that genuinely did not fit**, not to the expression as it was originally written.

**Blocks:**

```ruby
# not acceptable — broke the block without trying to reorganise the chain
User.where('age > 18').where(gender: :male).find_each do |user|
  puts user.name
end

# correct — multiline chain, block fits inline
User
  .where('age > 18')
  .where(gender: :male)
  .find_each { |user| puts user.name }
```

**Arguments:**

```ruby
# not acceptable — broke only the arguments without reorganising the chain
User.where('age > 18').where(gender: :male).update_all(
  name: "Bruno",
  email: 'abc@123.com'
)

# correct — multiline chain, arguments fit inline
User
  .where('age > 18')
  .where(gender: :male)
  .update_all(name: "Bruno", email: 'abc@123.com')
```

### Consider extraction before accepting multiline

If the expression is still large even with each part on its own line, it may be a sign that it is doing too much — and the solution is not formatting, it is extraction.

The complete decision order is:

1. **Does it fit on one line?** — inline, mandatory
2. **If the chain is reorganised, does each part fit on its own line?** — reorganise, mandatory
3. **Still large after reorganising?** — consider extracting methods or variables with domain names
4. **Only then** accept multiline as necessary

**Extraction with hash shorthand** — when the variable or method has the same name as the key, it does not need to be repeated:

```ruby
# before — pointless repetition
{ email: user.email, name: user.name, role: user.role }

# extracting methods with shorthand
def email = user.email
def name  = user.name
def role  = user.role

{ email:, name:, role: }
```

**Extracting local variables with shorthand:**

```ruby
# expression still long after reorganising
Invoice.create(
  user: current_user,
  items: cart.confirmed_items,
  due_date: payment_policy.next_due_date,
  discount: loyalty_program.discount_for(current_user)
)

# extracting variables with domain names and using shorthand
items    = cart.confirmed_items
due_date = payment_policy.next_due_date
discount = loyalty_program.discount_for(current_user)

Invoice.create(user: current_user, items:, due_date:, discount:)
```

The result is twofold: the expression becomes smaller and each extracted variable has a domain name, documenting the code by itself. Extraction is not just a formatting technique — it is an opportunity to make the code more readable and the domain more explicit.

### Blocks

```ruby
# correct — fits on one line
people.each { |person| puts person.name }
numbers.map { |number| number * 2 }
users.select { |user| user.active? }

# correct — multiline only because it did not fit on one line
people.each do |person|
  puts "#{person.name} - #{person.email} - #{person.role} - #{person.department}"
end
```

### Arrays

```ruby
# correct — fits on one line
allowed_roles = [:admin, :manager]

# correct — multiline only because it did not fit
allowed_roles = [
  :admin,
  :manager,
  :supervisor,
  :coordinator
]
```

### Hashes

```ruby
# correct — fits on one line
options = { retries: 3, timeout: 30 }

# correct — multiline only because it did not fit
options = {
  retries: 3,
  timeout: 30,
  verbose: false,
  log_level: :info
}
```

### Method calls with arguments

```ruby
# correct — fits on one line
create_invoice(user, items, due_date)

# correct — multiline only because it did not fit
create_invoice(
  user,
  items,
  due_date,
  payment_method
)
```

### Multiline format

When multiline is necessary, the structure is always:
- Opens on the same line as the start of the expression
- Each element on its own line
- Closes alone on the last line

Enforced via:
- `Layout/MultilineArrayBraceLayout` with `EnforcedStyle: new_line`
- `Layout/MultilineHashBraceLayout` with `EnforcedStyle: new_line`
- `Layout/MultilineMethodCallBraceLayout` with `EnforcedStyle: new_line`

---

## Indentation and alignment

### Fixed indentation, not alignment with the start of the expression

When an expression spans multiple lines, elements use fixed indentation (2 spaces) relative to the previous line — never visual alignment with the start of the expression.

```ruby
# not acceptable — visual alignment
create_invoice(user,
               items,
               due_date)

# correct — fixed indentation
create_invoice(
  user,
  items,
  due_date
)
```

Visual alignment is fragile: if the method name changes, every argument needs to be realigned. Fixed indentation is stable by design.

### Each element on its own line in multiline

In a multiline expression, each argument, array element, hash pair, or method in a chain occupies its own line.

```ruby
# not acceptable — two arguments on the same line
create_invoice(
  user, items,
  due_date
)

# correct
create_invoice(
  user,
  items,
  due_date
)
```

### Multiline chains

```ruby
# not acceptable
object
  .method_one.method_two
  .method_three

# correct — each method on its own line
object
  .method_one
  .method_two
  .method_three
```

Enforced via:
- `Layout/ArgumentAlignment` with `EnforcedStyle: with_fixed_indentation`
- `Layout/FirstArgumentIndentation` with `EnforcedStyle: consistent`
- `Layout/FirstArrayElementIndentation` with `EnforcedStyle: consistent`
- `Layout/FirstHashElementIndentation` with `EnforcedStyle: consistent`
- `Layout/MultilineMethodCallIndentation` with `EnforcedStyle: indented`
- `Layout/MultilineMethodCallLineBreaks` (Vicenzo)
- `Layout/MultilineMethodArgumentLineBreaks`
- `Layout/MultilineArrayLineBreaks`
- `Layout/MultilineHashKeyLineBreaks`
- `Layout/FirstMethodArgumentLineBreak`
- `Layout/FirstArrayElementLineBreak`
- `Layout/FirstHashElementLineBreak`

### Parentheses required in multiline calls

When a method call with arguments spans multiple lines, parentheses are mandatory.

```ruby
# not acceptable
create_invoice user,
               items,
               due_date

# correct
create_invoice(
  user,
  items,
  due_date
)
```

Enforced via:
- `Vicenzo/Style/MultilineMethodCallParentheses`

---

## Case/when

```ruby
# when indentation aligned with end
case status
  when :pending   then process_pending
  when :confirmed then process_confirmed
  when :cancelled then process_cancellation
end
```

Enforced via:
- `Layout/CaseIndentation` with `EnforcedStyle: end`
- `Layout/EndAlignment` with `EnforcedStyleAlignWith: variable`

---

## RuboCop configuration

This style guide assumes the use of the `rubocop-vicenzo` gem. Add to your `Gemfile`:

```ruby
gem 'rubocop-vicenzo', require: false
```

The `.rubocop.yml` below can be added to an existing project or used as a base for a new one. Adjust only the `Max` value in `LineLength` to match the project's standard.

```yaml
plugins:
  - rubocop-vicenzo

##### LAYOUT #####

Layout/ArgumentAlignment:
  Enabled: true
  EnforcedStyle: with_fixed_indentation

Layout/CaseIndentation:
  Enabled: true
  EnforcedStyle: end

Layout/EndAlignment:
  Enabled: true
  EnforcedStyleAlignWith: variable

Layout/FirstArgumentIndentation:
  Enabled: true
  EnforcedStyle: consistent

Layout/FirstArrayElementIndentation:
  Enabled: true
  EnforcedStyle: consistent

Layout/FirstHashElementIndentation:
  Enabled: true
  EnforcedStyle: consistent

Layout/FirstMethodArgumentLineBreak:
  Enabled: true

Layout/FirstArrayElementLineBreak:
  Enabled: true

Layout/FirstHashElementLineBreak:
  Enabled: true

Layout/LineLength:
  Max: 120
  # (\A|\s)   -> start of line or whitespace
  # #         -> the hash character
  # (?!\{)    -> negative lookahead: NOT followed by `{` (prevents matching interpolation)
  AllowedPatterns: ['(\A|\s)#(?!\{)']

Layout/MultilineMethodArgumentLineBreaks:
  Enabled: true

Layout/MultilineMethodCallBraceLayout:
  Enabled: true
  EnforcedStyle: new_line

Layout/MultilineMethodCallIndentation:
  Enabled: true
  EnforcedStyle: indented

Layout/MultilineArrayLineBreaks:
  Enabled: true

Layout/MultilineArrayBraceLayout:
  Enabled: true
  EnforcedStyle: new_line

Layout/MultilineHashKeyLineBreaks:
  Enabled: true

Layout/MultilineHashBraceLayout:
  Enabled: true
  EnforcedStyle: new_line

##### STYLE #####

Style/PreferredHashMethods:
  Enabled: true
  Safe: false
  EnforcedStyle: verbose

##### VICENZO/LAYOUT #####

Vicenzo/Layout/MultilineMethodCallLineBreaks:
  Enabled: true

##### VICENZO/STYLE #####

Vicenzo/Style/MultilineMethodCallParentheses:
  Enabled: true
  AllowedMethods:
    - to
```

For RSpec cops, see the **RSpec Style Guide** — Vicenzo's RSpec cops are configured in the same `.rubocop.yml` but documented there.
