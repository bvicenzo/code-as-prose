# code-as-prose

> Code that reads like prose. A philosophy for writing expressive, intentional code — and tests that document behaviour, not just verify it. Language-agnostic principles with concrete implementations.

---

## About

This repository is the result of over 25 years of writing, reading, maintaining, and refactoring code across multiple languages, teams, and projects.

Throughout that journey, one thing became increasingly clear: the languages change, the frameworks change, the tools change — but the principles that make code genuinely readable and maintainable do not. They are the same whether you are writing Ruby, JavaScript, Dart, or Rust.

**Bruno Vicenzo** has spent those 25 years refining a philosophy around a single question: *does this code say what it does, at the level of the domain it belongs to, without forcing the reader to decode, infer, or trace execution to understand meaning?*

This repository is where that philosophy lives — documented, with concrete examples, and ready to be applied.

---

## The core idea

Code is read far more than it is written. The primary audience of any piece of code is not the machine that executes it — it is the human who will read it next.

This means:

- **Names belong to the domain.** `installment_quantity` tells you what it is. `i` tells you nothing.
- **Every unit does one thing.** A method that does three things never has a perfect name.
- **Explicit over implicit.** `.intersection()` says what it does. `&` requires you to know what it means in context.
- **Multiline is a necessity, not a style choice.** If it fits on one line, it must be inline.
- **Tests document behaviour, not just verify it.** A test suite that passes but misleads the reader has failed its most important purpose.

---

## Structure

```
code-as-prose/
├── philosophy/
│   ├── code_philosophy.md       # language-agnostic code principles
│   └── testing_philosophy.md    # language-agnostic testing principles
└── languages/
    └── ruby/
        ├── ruby_style_guide.md  # Ruby-specific implementation
        ├── rspec_style_guide.md # RSpec-specific implementation
        └── .rubocop.yml         # ready-to-use RuboCop configuration
```

**Start with `philosophy/`** if you want to understand the principles and apply them to any language or framework.

**Go to `languages/`** if you want a concrete, ready-to-use implementation for a specific stack.

---

## Philosophy guides

### [Code Philosophy](philosophy/code_philosophy.md)

The universal principles behind expressive, intentional code. Covers naming, single responsibility, explicit over implicit, inline vs. multiline with the full decision order, and the role of extracted identifiers in making boundaries visible.

Applicable to any language. The syntax changes — the principles do not.

### [Testing Philosophy](philosophy/testing_philosophy.md)

The universal principles behind tests that document behaviour. Covers the decision tree that mirrors code flow, early returns as the outermost contexts, the happy path always last, definitions placed at exactly the right node, and the tree as a whole that must be re-evaluated with every change.

Applicable to any test framework. The DSL changes — the structure does not.

---

## Language implementations

### Ruby

| File | Description |
|---|---|
| [ruby_style_guide.md](languages/ruby/ruby_style_guide.md) | Naming, methods, inline vs. multiline, indentation, chains |
| [rspec_style_guide.md](languages/ruby/rspec_style_guide.md) | Tree structure, `let`/`subject`, clean examples, obsolete contexts |
| [.rubocop.yml](languages/ruby/.rubocop.yml) | Ready-to-use RuboCop configuration |

The Ruby implementation uses the [`rubocop-vicenzo`](https://bvicenzo.github.io/rubocop-vicenzo) gem, which codifies many of these principles as automated cops — including RSpec-specific rules for tree structure, hidden contexts, and definition placement.

---

## Using these guides

### As a reference

Read `philosophy/code_philosophy.md` and `philosophy/testing_philosophy.md` to understand the principles. Then use the language-specific guides as a concrete reference for your stack.

### In a Ruby project

1. Add `rubocop-vicenzo` to your `Gemfile`:
   ```ruby
   gem 'rubocop-vicenzo', require: false
   ```
2. Copy `languages/ruby/.rubocop.yml` to your project root, or merge it with your existing configuration.
3. Adjust `Layout/LineLength: Max` to match your project's standard.

### As a base for other languages

The philosophy guides are intentionally language-agnostic. Use them as the foundation to write a style guide for JavaScript, Dart, Rust, or any other language — mapping each principle to the idioms, tools, and conventions of that language.

The structure under `languages/` is designed for exactly this:

```
languages/
    ├── ruby/
    ├── javascript/
    │   ├── javascript_style_guide.md
    │   ├── jest_style_guide.md
    │   └── .eslintrc.yml
    └── dart/
        ├── dart_style_guide.md
        ├── test_style_guide.md
        └── analysis_options.yaml
```

---

## Contributing

If you apply these principles to a language not yet covered here and want to contribute a style guide, pull requests are welcome.

The only requirement: the guide must be grounded in the philosophy. Not a list of rules — a set of principles with the reasoning behind them, and examples that show both what to do and what not to do, and why.

---

## License

MIT
