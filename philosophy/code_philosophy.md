# Code Philosophy

## Core premise

Code is read far more than it is written. The primary audience of any piece of code is not the machine that executes it — it is the human who will read it next. Every decision about naming, structure, and formatting is a communication decision.

Good code does not require mental translation. It says what it does, at the level of the domain it belongs to, without forcing the reader to decode structure, infer intent, or trace execution to understand meaning.

This philosophy is not tied to any language. The principles apply wherever code is written.

---

## Naming

### Names belong to the domain, not to the structure

The name of any identifier — variable, function, parameter, constant — must communicate what it represents in the domain of the problem being solved. Not what type it is, not what data structure holds it, not its position in an algorithm.

```
// not acceptable — describes position or structure
i, j, a, r, x, val, res, idx, tmp
list, array, result, value, index, data, items
listA, listB

// correct — describes domain
installment_count, active_users, due_date, allowed_roles
requested_permissions, pending_orders, available_slots
```

Single-letter names are not acceptable in any context. A block variable, a loop counter, a lambda parameter — all of them carry meaning and all of them deserve a name that reveals it.

Without real domain context, the right name does not exist. `listA` and `listB` are as meaningless as `a` and `b` — they describe a relationship between two structures, not what those structures represent.

### Names as documentation

When a name is chosen carefully, it eliminates the need for a comment. When a name requires a comment to be understood, it is not the right name.

```
// requires a comment to be understood
const d = 86400  // seconds in a day

// self-documenting
const SECONDS_IN_A_DAY = 86400
```

A function that has a perfect name is a function that cannot be misused. If calling it with the wrong intent feels wrong just by reading the call site, the name is doing its job.

### Extracted identifiers give boundaries to anonymous constructs

Anonymous functions, inline callbacks, and unnamed expressions have no boundaries. When one is nested inside another, the reader cannot tell where each begins and ends, or what each is responsible for.

Assigning a name to an anonymous construct gives it an identity, a boundary, and a documented responsibility.

```javascript
// not acceptable — nested anonymous functions with no boundaries
fetchUser(userId, (error, user) => {
  if (!error) {
    fetchOrders(user.id, (error, orders) => {
      if (!error) {
        orders
          .filter(order => order.status === 'pending')
          .forEach(order => {
            sendNotification(order.id, user.email, (error, result) => {
              console.log(result)
            })
          })
      }
    })
  }
})

// correct — each function has a name, a boundary, and one responsibility
const notifyPendingOrder = (order, user) => sendNotification(order.id, user.email)

const notifyPendingOrders = (orders, user) =>
  orders
    .filter(order => order.status === 'pending')
    .forEach(order => notifyPendingOrder(order, user))

const handleUserOrders = (user) =>
  fetchOrders(user.id, (error, orders) => {
    if (!error) notifyPendingOrders(orders, user)
  })

fetchUser(userId, (error, user) => {
  if (!error) handleUserOrders(user)
})
```

The same principle applies to any anonymous construct in any language: if it does not have a name, it does not have a documented responsibility.

---

## Methods and functions

### One responsibility per unit

A method or function must do one thing. If it needs a name with "and" or "or", or that lists more than one action, it is doing too much and needs to be split.

Small units have better names. A function that does three things never has a perfect name — because there is no single word or phrase that accurately describes three unrelated actions.

### Explicit over implicit

When a named method equivalent to an operator or shorthand exists, use the method. Operators and shorthands require the reader to know what they mean in context. A named method reveals the intention directly, without requiring translation.

```ruby
# requires implicit knowledge
merged    = defaults | overrides
filtered  = allowed & requested
remaining = all - used

# reads like prose
merged    = defaults.union(overrides)
filtered  = allowed.intersection(requested)
remaining = all.difference(used)
```

This applies to any language and any operator that has a named equivalent. The question is always: *does the reader need to know what this symbol means in this specific context, or does the method name tell them directly?*

---

## Inline vs. multiline

### The rule

**If it fits on one line, it must be inline. Multiline is not a style choice — it is a necessity.**

The threshold for "fits" is defined by the line length limit configured for the project. The rule is agnostic to the specific value — whatever the project defines as the limit is the objective criterion.

### Reorganise before breaking

When an expression does not fit on one line, the first question is not *"where do I break it?"* — it is *"if I put each part on its own line, does what remains fit on one line?"*

Multiline applies to the smallest unit that genuinely did not fit, not to the expression as it was originally written.

```javascript
// not acceptable — broke the callback without reorganising the chain
user.orders.filter(order => order.status === 'pending').forEach(order => {
  console.log(order.id)
})

// correct — multiline chain, callback fits inline
user
  .orders
  .filter(order => order.status === 'pending')
  .forEach(order => console.log(order.id))
```

### Consider extraction before accepting multiline

If the expression is still large even with each part on its own line, it may be doing too much. The solution is not formatting — it is extraction.

The complete decision order is:

1. **Does it fit on one line?** — inline, mandatory
2. **If reorganised, does each part fit on its own line?** — reorganise, mandatory
3. **Still large after reorganising?** — consider extracting functions or variables with domain names
4. **Only then** accept multiline as necessary

Extraction is not just a formatting technique. Every extracted identifier has a name, and that name documents what it represents. The code becomes smaller and more readable at the same time.

### Multiline format

When multiline is necessary, the structure is always consistent: opens on the same line as the start of the expression, each element on its own line, closes alone on the last line. Every element in a multiline expression occupies its own line — no two elements share a line.

Fixed indentation is used — never visual alignment with the start of the expression. Visual alignment is fragile: any rename of the opening identifier forces realignment of every element. Fixed indentation is stable by design.

```
// not acceptable — visual alignment
createInvoice(user,
              items,
              dueDate)

// correct — fixed indentation
createInvoice(
  user,
  items,
  dueDate
)
```

---

## Delimiters and boundaries

### Explicit delimiters make boundaries unambiguous

When a construct spans multiple lines, its boundaries must be unambiguous. Parentheses, braces, and brackets that are required by the language should be present and visible — not omitted in favour of implicit parsing rules.

A reader should be able to identify where any expression begins and ends without tracing the execution or counting indentation levels.

### Every unit is delimited by its name

The most powerful delimiter in any codebase is a name. A function with a name has a clear beginning (its definition) and a clear end (its closing brace or equivalent). An anonymous function nested inside another has neither.

Giving a name to any unit that would otherwise be anonymous is the most reliable way to make its boundaries explicit.

---

## Code that reads like prose

The goal of all the principles in this guide is code that reads like prose — where the reader follows the logic naturally, without stopping to decode, infer, or trace.

This is not an aesthetic preference. It is a practical standard. Code that reads like prose is code that can be reviewed, debugged, extended, and maintained by anyone who understands the domain — regardless of how familiar they are with the specific implementation.

When every name belongs to the domain, every unit does one thing, every boundary is explicit, and every expression is as concise as the language allows — the code speaks for itself.
