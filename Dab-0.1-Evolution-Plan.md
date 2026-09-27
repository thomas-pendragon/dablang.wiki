# Dab 0.1 Evolution Plan

**Status:** active rolling implementation plan<br>
**Approach:** incremental modernization of the existing Dab implementation<br>
**Acceptance program:** [Provisional `wordfreq` Bare CLI](Wordfreq-Bare-CLI-Provisional)

## Objective

The repository baseline before this plan is treated conceptually as Dab
`0.0.0`. Dab `0.1.0` will be reached by evolving the existing parser, compiler,
assembler, bytecode, VM, standard library, Rings, and test corpus rather than
replacing them.

Dab `0.1.0` has one concrete finish line: the recorded canonical
`wordfreq.dabm` source compiles without source changes and passes its complete
behavioral acceptance contract.

The broader decisions recorded in
[Dab 0.x Language Design Decisions](Dab-0.1-Language-Design-Decisions) describe
the longer `0.x` direction. They are not all prerequisites for `0.1.0`.

## Syntax transition

- `.dabm` is the canonical modern, Ruby-esque syntax extension through Dab
  `0.1.0`.
- `.dab` continues to select the legacy syntax during this transition.
- Both syntaxes feed one shared semantic compiler pipeline, bytecode format,
  VM, and standard-library image. They are not separate language
  implementations.
- A later, separately reviewed migration will restore `.dab` as the canonical
  modern extension and retire or relocate the legacy syntax.
- Public documentation may temporarily label modern Dab specimens as another
  language for highlighting only. Before Dab 0.1, the site's syntax-highlighting
  pipeline must recognize Dab Modern under the `dab` fence name, and public Dab
  examples must use ```` ```dab ```` rather than ```` ```ruby ````.
- Legacy compatibility is not a product requirement. Existing legacy behavior
  and tests are retained as implementation scaffolding until they are
  deliberately replaced.

## Version and tracking rules

- `Code` is the immutable identifier assigned to every roadmap row. Codes use
  four stable namespaces: `OR-NNN` for the initial roadmap, `PL-NNN` for the
  executable program ladder, `IN-NNN` for ordinary inserted work, and `EX-NNN`
  for extra steps introduced by roadmap scope analysis.
- Initial implementation steps `1`–`220` map to `OR-001`–`OR-220`; the final
  `0.1.0` promotion is `OR-221`.
- The twenty-eight executable program milestones use immutable Codes
  `PL-001`–`PL-028`. Newly assigned `PL-016`–`PL-018` are intentionally
  delivered between existing `PL-012` and `PL-013`; newly assigned
  `PL-019`–`PL-028` are intentionally delivered between existing `PL-013` and
  `PL-014`. No existing program Code is renamed.
- Existing ordinary non-program insertions are assigned `IN-001`–`IN-019` in
  their roadmap insertion order. A future ordinary insertion receives the next
  unused `IN-NNN` code even when its delivery version is placed earlier.
- Existing scope-analysis expansions are assigned `EX-001`–`EX-038` in their
  approval order. A future step added specifically because scope analysis
  splits or fills a roadmap dependency receives the next unused `EX-NNN` code.
- A code is never reused or renumbered when work is inserted, removed,
  deferred, delivered, or reordered. The em dash is no longer an identifier.
- `Version` records the planned delivery version. It may move before delivery
  when an earlier version is inserted, without changing `Code`.
- Implementation and merge order do not have to follow `Code`. Independent
  rows may proceed in parallel, and the next ready owner-approved row may move
  into the next delivery slot.
- Root `VERSION` always advances monotonically and sequentially. A versioned
  merge uses the next free patch number; it never skips or decreases a number.
  Until a row is merged, its `Version` cell is provisional and may be reassigned
  to reflect the actual merge order while its `Code` remains unchanged.
- One version row represents one small, independently testable contract,
  normally delivered by one focused pull request.
- Each implementation task uses its own branch and isolated worktree.
- The next approximately ten rows may be treated as scheduled work. Later rows
  are a dependency-ordered backlog and may be split or reordered when evidence
  requires it.
- `PR` remains empty until a pull request exists for that row.
- `Date` remains empty until the behavior has been implemented, merged, and
  verified at the resulting default-branch commit.
- The current conceptual `0.0.0` baseline receives an actual version and date
  only after an immutable baseline tag and its evidence exist.
- A merged pull request does not by itself complete a row. The required focused
  tests and the applicable inherited regression gate must pass at the exact
  merged commit.

## Executable Modern program ladder

The `PL-NNN` rows below are executable integration milestones, ordered by
increasing language and runtime complexity in delivery order. Each program is
a source-level acceptance target, not evidence that its syntax or semantics
are already implemented. A program row is complete only when its exact source
is a primary sequential `test/modern_source/*.dabmtest` fixture that compiles,
assembles, and runs through the normal Modern harness with byte-exact
application output. RSpec may supplement that proof but never replace it.

Any syntax, capability, type, diagnostic, or compatibility question exposed by
one of these programs still requires the normal owner decision before mutable
work. The implementation for a program row must preserve earlier ladder
programs unchanged and add focused negative core fixtures for the newly opened
boundary.

### PL-001: call a helper

```dab
def emit()
  print("hello\n")
end

def main()
  emit()
end
```

Expected application stdout: `hello\n`.

### PL-002: bind and print a local

```dab
def main()
  let message = "hello\n"
  print(message)
end
```

Expected application stdout: `hello\n`.

### PL-003: reassign a local

```dab
def main()
  var message = "first\n"
  message = "second\n"
  print(message)
end
```

Expected application stdout: `second\n`.

### PL-004: use a typed local

```dab
def main()
  let message : String = "typed\n"
  print(message)
end
```

Expected application stdout: `typed\n`.

### PL-005: print a returned call value

```dab
def label() : String
  return "returned\n"
end

def main()
  print(label())
end
```

Expected application stdout: `returned\n`.

### PL-006: interpolate a parameter

```dab
def greet(name : String) : String
  return "Hello, #{name}!\n"
end

def main()
  print(greet("Dab"))
end
```

Expected application stdout: `Hello, Dab!\n`.

### PL-007: choose a value with if

```dab
def choose(flag : Boolean) : String
  if flag
    return "yes\n"
  else
    return "no\n"
  end
end

def main()
  print(choose(true))
end
```

Expected application stdout: `yes\n`.

### PL-008: use postfix guards

```dab
def announce(enabled : Boolean)
  print("enabled\n") if enabled
  print("disabled\n") unless enabled
end

def main()
  announce(false)
end
```

Expected application stdout: `disabled\n`.

### PL-009: run a finite while loop

```dab
def main()
  var running = true
  while running
    print("once\n")
    running = false
  end
end
```

Expected application stdout: `once\n`.

### PL-010: select with case

```dab
def label(value : Int32) : String
  case value
  when 1
    return "one\n"
  when 2, 3
    return "few\n"
  else
    return "many\n"
  end
end

def main()
  print(label(3))
end
```

Expected application stdout: `few\n`.

### PL-011: pass a block parameter

```dab
def main()
  3.times do |index|
    print(index)
  end
  print("\n")
end
```

Expected application stdout: `012\n`.

### PL-012: call a class-object method

```dab
class Greeter
  def self.message() : String
    return "hello\n"
  end
end

def main()
  print(Greeter.message())
end
```

Expected application stdout: `hello\n`.

### PL-016: construct and read a defaulted field

```dab
class Message
  public let @text : String = "hello\n"
end

def main()
  let message = Message.new()
  print(message.text)
end
```

Expected application stdout: `hello\n`.

### PL-017: initialize a required field

```dab
class Person
  public let @name : String

  def initialize(name : String)
    @name = name
  end
end

def main()
  let person = Person.new("Ada\n")
  print(person.name)
end
```

Expected application stdout: `Ada\n`.

### PL-018: use a generated field setter

```dab
class Message
  public writable var @text : String = "first\n"
end

def main()
  let message = Message.new()
  print(message.text)
  message.text = "second\n"
  print(message.text)
end
```

Expected application stdout: `first\nsecond\n`.

### PL-013: mutate an object

```dab
class Counter
  var @value : Int32 = 0

  def increment!()
    @value = @value + 1
  end

  def value() : Int32
    return @value
  end
end

def main()
  let counter = Counter.new()
  counter.increment!()
  counter.increment!()
  print(counter.value())
  print("\n")
end
```

Expected application stdout: `2\n`.

### PL-019: call with keyword arguments

```dab
def print_pair(first : String, second : String)
  print(first)
  print(second)
end

def main()
  print_pair(second: "second\n", first: "first\n")
end
```

Expected application stdout: `first\nsecond\n`.

### PL-020: omit a defaulted argument

```dab
def greet(name : String = "world\n")
  print(name)
end

def main()
  greet()
  greet(name: "Dab\n")
end
```

Expected application stdout: `world\nDab\n`.

### PL-021: narrow a nullable value

```dab
def label(value : String?) : String
  return "none\n" if value.nil?
  return value
end

def main()
  print(label(nil))
  print(label("some\n"))
end
```

Expected application stdout: `none\nsome\n`.

### PL-022: read through a const receiver

```dab
class Message
  public let @text : String = "safe\n"
end

def emit(message : const Message)
  print(message.text)
end

def main()
  emit(Message.new())
end
```

Expected application stdout: `safe\n`.

### PL-023: combine short-circuit values

```dab
def main()
  print(nil ?? "fallback\n")
  print(true && "yes\n")
end
```

Expected application stdout: `fallback\nyes\n`.

### PL-024: rescue an error

```dab
def main()
  begin
    raise Error.new("boom")
  rescue Error
    print("rescued\n")
  end
end
```

Expected application stdout: `rescued\n`.

### PL-025: run an ensure clause

```dab
def main()
  begin
    print("body\n")
  ensure
    print("ensure\n")
  end
end
```

Expected application stdout: `body\nensure\n`.

### PL-026: iterate over an Array

```dab
def main()
  for value in ["a", "b"]
    print(value)
  end
  print("\n")
end
```

Expected application stdout: `ab\n`.

### PL-027: mutate and inspect an Array

```dab
def main()
  var values = ["first\n", "second\n"]
  print(values.shift!())
  print(values.size)
  print("\n")
end
```

Expected application stdout: `first\n1\n`.

### PL-028: read and write a Map entry

```dab
def main()
  var values : Map[String, Int32] = {"dab": 1}
  values["dab"] = 2
  print(values["dab"])
  print("\n")
end
```

Expected application stdout: `2\n`.

### PL-014: count values in a collection

```dab
def main()
  let counts : Map[String, Int32] = {}
  ["dab", "vm", "dab"].each do |word|
    counts[word] = (counts[word] ?? 0) + 1
  end
  print(counts["dab"])
  print("\n")
end
```

Expected application stdout: `2\n`.

### PL-015: echo CLI arguments

```dab
def main()
  arguments.each do |argument|
    stdout.puts(argument)
  end
end
```

With application arguments `alpha beta`, expected application stdout is
`alpha\nbeta\n`.

## Planned evolution

| Code | Version | Date | PR | Description |
| --- | --- | --- | --- | --- |
| OR-001 | 0.0.1 | 2026-07-30 | [#12](https://github.com/thomas-pendragon/dablang/pull/12) | Add one authoritative version source and compiler `--version`. |
| OR-002 | 0.0.2 | 2026-07-30 | [#13](https://github.com/thomas-pendragon/dablang/pull/13) | Report the same version from the assembler, VM, and remaining shipped tools. |
| IN-001 | 0.0.3 | 2026-07-31 | [#14](https://github.com/thomas-pendragon/dablang/pull/14) | Build and test Dab on GitHub-hosted Windows and macOS runners in CI. |
| OR-003 | 0.0.4 | 2026-07-31 | [#15](https://github.com/thomas-pendragon/dablang/pull/15) | Add an automatically checked supported-toolchain preflight. |
| OR-004 | 0.0.5 | 2026-07-31 | [#16](https://github.com/thomas-pendragon/dablang/pull/16) | Provide one command that runs the complete inherited gate. |
| OR-005 | 0.0.6 | 2026-07-31 | [#17](https://github.com/thomas-pendragon/dablang/pull/17) | Run the real Ruby RSpec suite in the gate and remove the misleading `rake spec` meaning. |
| IN-002 | 0.0.7 | 2026-07-31 | [#18](https://github.com/thomas-pendragon/dablang/pull/18) | Reduce successful-test log verbosity while retaining full failure diagnostics and an explicit verbose mode. |
| OR-006 | 0.0.8 | 2026-07-31 | [#19](https://github.com/thomas-pendragon/dablang/pull/19) | Fix the active `readbin_spec` failure. |
| OR-007 | 0.0.9 | 2026-07-31 | [#20](https://github.com/thomas-pendragon/dablang/pull/20) | Make the test harness enforce declared timeouts. |
| OR-008 | 0.0.10 | 2026-07-31 | [#21](https://github.com/thomas-pendragon/dablang/pull/21) | Detect unintended generated-documentation churn during validation. |
| OR-009 | 0.0.11 | 2026-07-31 | [#22](https://github.com/thomas-pendragon/dablang/pull/22) | Record active, pending, and disabled test suites in a machine-checkable manifest. |
| OR-010 | 0.0.12 | 2026-07-31 | [#23](https://github.com/thomas-pendragon/dablang/pull/23) | Establish a reproducible legacy source-to-VM smoke test. |
| OR-011 | 0.0.13 | 2026-07-31 | [#24](https://github.com/thomas-pendragon/dablang/pull/24) | Add a dedicated AddressSanitizer build. |
| OR-012 | 0.0.14 | 2026-07-31 | [#25](https://github.com/thomas-pendragon/dablang/pull/25) | Add a dedicated UndefinedBehaviorSanitizer build. |
| IN-003 | 0.0.15 | 2026-07-31 | [#26](https://github.com/thomas-pendragon/dablang/pull/26) | Define and enforce a curated public-site publication boundary and navigation so repository-internal, generated, and validation documentation is not presented automatically as product content while preserving `dablang.net` as the canonical domain. |
| IN-004 | 0.0.16 | 2026-08-01 | [#27](https://github.com/thomas-pendragon/dablang/pull/27) | Use the Product Design workflow to produce exactly three visual directions, obtain an owner selection, implement the selected responsive and accessible public-site shell, and complete visual design QA. |
| IN-005 | 0.0.17 | 2026-08-01 | [#28](https://github.com/thomas-pendragon/dablang/pull/28) | Rewrite the README and homepage as concise summaries of the Dab 1.0 design vision, and add prominent dedicated pages for the planned Dab 0.1 contract and its canonical reference program. |
| OR-013 | 0.0.18 | 2026-08-01 | [#30](https://github.com/thomas-pendragon/dablang/pull/30) | Fix the known dangling-pointer runtime path. |
| OR-014 | 0.0.19 | 2026-08-01 | [#29](https://github.com/thomas-pendragon/dablang/pull/29) | Add a regression contract for correct multilevel Ring snapshot writing. |
| OR-015 | 0.0.20 | 2026-08-01 | [#31](https://github.com/thomas-pendragon/dablang/pull/31) | Validate the bytecode header and section table before loading. |
| OR-017 | 0.0.21 | 2026-08-01 | [#32](https://github.com/thomas-pendragon/dablang/pull/32) | Reject unknown opcodes deterministically. |
| OR-016 | 0.0.22 | 2026-08-01 | [#35](https://github.com/thomas-pendragon/dablang/pull/35) | Validate section ranges, lengths, and arithmetic overflow. |
| OR-018 | 0.0.23 | 2026-08-01 | [#36](https://github.com/thomas-pendragon/dablang/pull/36) | Reject malformed String and symbol data deterministically. |
| OR-019 | 0.0.24 | 2026-08-01 | [#34](https://github.com/thomas-pendragon/dablang/pull/34) | Mark FFI explicitly as an unsafe trusted-local capability. |
| OR-020 | 0.0.25 | 2026-08-02 | [#38](https://github.com/thomas-pendragon/dablang/pull/38) | Establish a combined sanitizer gate for supported trusted artifacts. |
| OR-021 | 0.0.26 | 2026-08-02 | [#39](https://github.com/thomas-pendragon/dablang/pull/39) | Add an explicit syntax-profile model to the parser API. |
| OR-022 | 0.0.27 | 2026-08-02 | [#40](https://github.com/thomas-pendragon/dablang/pull/40) | Add the explicit `--syntax=legacy` override. |
| OR-023 | 0.0.28 | 2026-08-02 | [#41](https://github.com/thomas-pendragon/dablang/pull/41) | Make `.dab` select legacy syntax automatically. |
| OR-024 | 0.0.29 | 2026-08-02 | [#42](https://github.com/thomas-pendragon/dablang/pull/42) | Make `.dabm` select modern syntax automatically. |
| OR-025 | 0.0.30 | 2026-08-02 | [#43](https://github.com/thomas-pendragon/dablang/pull/43) | Select syntax per source unit rather than through global compiler state. |
| OR-026 | 0.0.31 | 2026-08-02 | [#44](https://github.com/thomas-pendragon/dablang/pull/44) | Share scanner and source-location infrastructure between syntax parsers. |
| OR-027 | 0.0.32 | 2026-08-02 | [#45](https://github.com/thomas-pendragon/dablang/pull/45) | Add the modern-source fixture format. |
| OR-028 | 0.0.33 | 2026-08-02 | [#46](https://github.com/thomas-pendragon/dablang/pull/46) | Add exact diagnostic fixtures for modern syntax. |
| OR-029 | 0.0.34 | 2026-08-02 | [#47](https://github.com/thomas-pendragon/dablang/pull/47) | Compile a modern application against the compiled legacy standard-library Ring. |
| OR-030 | 0.0.35 | 2026-08-03 | [#48](https://github.com/thomas-pendragon/dablang/pull/48) | Compile and run a minimal modern `def main ... end` program. |
| OR-031 | 0.0.36 | 2026-08-03 | [#49](https://github.com/thomas-pendragon/dablang/pull/49) | Treat a newline as a modern statement separator. |
| IN-006 | 0.0.37 | 2026-08-03 | [#50](https://github.com/thomas-pendragon/dablang/pull/50) | Replace the JSON `.dabmtest` envelope with the repository-native section format: required `## SOURCE`, `## SCHEMA VERSION`, and `## STATUS`, plus `## STDOUT` or `## STDERR` only when the exact expected stream is non-empty. |
| OR-032 | 0.0.38 | 2026-08-03 | [#51](https://github.com/thomas-pendragon/dablang/pull/51) | Retain the semicolon as an optional modern statement separator. |
| OR-033 | 0.0.39 | 2026-08-03 | [#52](https://github.com/thomas-pendragon/dablang/pull/52) | Support modern `#` and `//` comments. |
| OR-034 | 0.0.40 | 2026-08-03 | [#55](https://github.com/thomas-pendragon/dablang/pull/55) | Support modern `nil`, Bool, and numeric literals. |
| OR-035 | 0.0.41 | 2026-08-04 | [#58](https://github.com/thomas-pendragon/dablang/pull/58) | Support basic single-line modern String literals: double quotes, valid UTF-8 excluding NUL, and exactly the `\"`, `\n`, and `\r` escapes, with no interpolation. |
| IN-007 | 0.0.42 | 2026-08-04 | [#60](https://github.com/thomas-pendragon/dablang/pull/60) | Reject invalid modern literal forms with exact source-attributed diagnostics and transactional failure. |
| IN-008 | 0.0.43 | 2026-08-04 | [#61](https://github.com/thomas-pendragon/dablang/pull/61) | Add complex String escape codes under a separately recorded closed escape contract. |
| IN-009 | 0.0.44 | 2026-08-06 | [#62](https://github.com/thomas-pendragon/dablang/pull/62) | Improve Modern structural diagnostics for invalid forms of the implemented fixed single-main shell while preserving the generic fallback for deferred grammar. |
| OR-036 | 0.0.45 | 2026-08-06 | [#63](https://github.com/thomas-pendragon/dablang/pull/63) | Allow callable identifiers ending in `?` or `!`. |
| OR-037 | 0.0.46 | 2026-08-06 | [#65](https://github.com/thomas-pendragon/dablang/pull/65) | Parse modern `def ... end`. |
| OR-038 | 0.0.47 | 2026-08-06 | [#66](https://github.com/thomas-pendragon/dablang/pull/66) | Parse `name : Type` parameters and optional return contracts. |
| OR-039 | 0.0.48 | 2026-08-07 | [#67](https://github.com/thomas-pendragon/dablang/pull/67) | Support ordinary parenthesized calls in modern syntax. |
| OR-040 | 0.0.49 | 2026-08-07 | [#68](https://github.com/thomas-pendragon/dablang/pull/68) | Support dot calls and argumentless property-style calls. |
| IN-010 | 0.0.50 | 2026-08-07 | [#69](https://github.com/thomas-pendragon/dablang/pull/69) | Allow an approved member-call result to be used as a value while keeping nested use as another call's argument deferred. |
| IN-011 | 0.0.51 | 2026-08-07 | [#70](https://github.com/thomas-pendragon/dablang/pull/70) | Allow an approved member-call result to be nested as an argument of another ordinary call. |
| IN-012 | 0.0.52 | 2026-08-07 | [#71](https://github.com/thomas-pendragon/dablang/pull/71) | Preserve Modern `print` source compatibility safely: lower zero literal arguments as no operation and multiple literal arguments as ordered unary print operations, while keeping M8 member-result calls exactly unary. |
| PL-001 | 0.0.53 | 2026-08-08 | [#72](https://github.com/thomas-pendragon/dablang/pull/72) | Pass executable ladder [PL-001](#pl-001-call-a-helper): call a zero-argument helper from `main` and print `hello\n`. |
| OR-041 | 0.0.54 | 2026-08-08 | [#73](https://github.com/thomas-pendragon/dablang/pull/73) | Add fixed local bindings with `let`. |
| PL-002 | 0.0.55 | 2026-08-08 | [#74](https://github.com/thomas-pendragon/dablang/pull/74) | Pass executable ladder [PL-002](#pl-002-bind-and-print-a-local): bind a String literal with `let` and print the local value. |
| OR-042 | 0.0.56 | 2026-08-08 | [#75](https://github.com/thomas-pendragon/dablang/pull/75) | Add reassignable local bindings with `var`. |
| PL-003 | 0.0.57 | 2026-08-08 | [#77](https://github.com/thomas-pendragon/dablang/pull/77) | Pass executable ladder [PL-003](#pl-003-reassign-a-local): reassign a `var` local and print its final value. |
| OR-043 | 0.0.58 | 2026-08-09 | [#78](https://github.com/thomas-pendragon/dablang/pull/78) | Add colon-form local type annotations. |
| PL-004 | 0.0.59 | 2026-08-09 | [#81](https://github.com/thomas-pendragon/dablang/pull/81) | Pass executable ladder [PL-004](#pl-004-use-a-typed-local): bind and print a `String`-typed local. |
| OR-044 | 0.0.60 | 2026-08-09 | [#82](https://github.com/thomas-pendragon/dablang/pull/82) | Diagnose reassignment to a `let` binding. |
| EX-001 | 0.0.61 | 2026-08-10 | [#83](https://github.com/thomas-pendragon/dablang/pull/83) | Add bare `return` as an immediate exit from the innermost Modern function, producing `nil`, without adding a returned-value expression. |
| EX-002 | 0.0.62 | 2026-08-11 | [#84](https://github.com/thomas-pendragon/dablang/pull/84) | Add `return value` for the existing Modern value subset and check each explicit returned value against the function's declared return contract. |
| OR-045 | 0.0.63 | 2026-08-11 | [#85](https://github.com/thomas-pendragon/dablang/pull/85) | Support value-returning and bare `return`. |
| EX-003 | 0.0.64 | 2026-08-11 | [#86](https://github.com/thomas-pendragon/dablang/pull/86) | Allow a same-document ordinary-call result to be produced and consumed as a one-level value or ordinary-call argument without admitting general expression nesting. |
| PL-005 | 0.0.65 | 2026-08-11 | [#87](https://github.com/thomas-pendragon/dablang/pull/87) | Pass executable ladder [PL-005](#pl-005-print-a-returned-call-value): return a String from a helper and print the nested call result. |
| IN-013 | 0.0.66 | 2026-08-12 | [#88](https://github.com/thomas-pendragon/dablang/pull/88) | Add simple Ruby-style String interpolation with `#{...}` for a separately bounded expression and text-conversion subset. |
| EX-004 | 0.0.67 | 2026-08-13 | [#89](https://github.com/thomas-pendragon/dablang/pull/89) | Allow earlier function parameters to be referenced in existing Modern value slots without admitting general expressions, receivers, assignment, or new call forms. |
| PL-006 | 0.0.68 | 2026-08-13 | [#90](https://github.com/thomas-pendragon/dablang/pull/90) | Pass executable ladder [PL-006](#pl-006-interpolate-a-parameter): interpolate a typed parameter in a returned greeting and print it. |
| IN-014 | 0.0.69 | 2026-08-13 | [#91](https://github.com/thomas-pendragon/dablang/pull/91) | Constant-fold statically resolvable String interpolation within the bounded interpolation subset, without opening or folding general literal expressions. |
| OR-046 | 0.0.70 | 2026-08-13 | [#92](https://github.com/thomas-pendragon/dablang/pull/92) | Support `if`, `else`, and `end`. |
| PL-007 | 0.0.71 | 2026-08-13 | [#93](https://github.com/thomas-pendragon/dablang/pull/93) | Pass executable ladder [PL-007](#pl-007-choose-a-value-with-if): choose and print a returned String through `if`/`else`. |
| OR-047 | 0.0.72 | 2026-08-14 | [#94](https://github.com/thomas-pendragon/dablang/pull/94) | Support `elsif`. |
| OR-048 | 0.0.73 | 2026-08-15 | [#95](https://github.com/thomas-pendragon/dablang/pull/95) | Support `unless`. |
| OR-049 | 0.0.74 | 2026-08-15 | [#96](https://github.com/thomas-pendragon/dablang/pull/96) | Support postfix `if` and `unless`. |
| PL-008 | 0.0.75 | 2026-08-15 | [#97](https://github.com/thomas-pendragon/dablang/pull/97) | Pass executable ladder [PL-008](#pl-008-use-postfix-guards): use postfix guards to print exactly one branch. |
| OR-050 | 0.0.76 | 2026-08-15 | [#98](https://github.com/thomas-pendragon/dablang/pull/98) | Support `while ... end`. |
| PL-009 | 0.0.77 | 2026-08-15 | [#99](https://github.com/thomas-pendragon/dablang/pull/99) | Pass executable ladder [PL-009](#pl-009-run-a-finite-while-loop): reassign a Bool guard so a `while` loop prints exactly once and terminates. |
| OR-052 | 0.0.78 | 2026-08-15 | [#100](https://github.com/thomas-pendragon/dablang/pull/100) | Support `break`. |
| OR-053 | 0.0.79 | 2026-08-16 | [#102](https://github.com/thomas-pendragon/dablang/pull/102) | Support `next`. |
| OR-054 | 0.0.80 | 2026-08-16 | [#103](https://github.com/thomas-pendragon/dablang/pull/103) | Evaluate a `case` subject exactly once. |
| OR-055 | 0.0.81 | 2026-08-16 | [#104](https://github.com/thomas-pendragon/dablang/pull/104) | Support literal `when` patterns. |
| OR-056 | 0.0.82 | 2026-08-16 | [#105](https://github.com/thomas-pendragon/dablang/pull/105) | Support comma-separated `when` alternatives. |
| PL-010 | 0.0.83 | 2026-08-16 | [#106](https://github.com/thomas-pendragon/dablang/pull/106) | Pass executable ladder [PL-010](#pl-010-select-with-case): return and print a label selected by literal `case` alternatives. |
| EX-009 | 0.0.84 | 2026-08-16 | [#107](https://github.com/thomas-pendragon/dablang/pull/107) | Define regular-expression literal lexing, delimiters, escaping boundaries, and exact malformed-source diagnostics without constructing a runtime Regex value. |
| EX-010 | 0.0.85 | 2026-08-16 | [#108](https://github.com/thomas-pendragon/dablang/pull/108) | Define the Regex object, select and pin its runtime engine, and close the supported flags, escaping, Unicode, compilation, and runtime-error contracts. |
| OR-057 | 0.0.86 | 2026-08-20 | [#109](https://github.com/thomas-pendragon/dablang/pull/109) | Add regular-expression literals. |
| OR-058 | 0.0.87 | 2026-08-23 | [#110](https://github.com/thomas-pendragon/dablang/pull/110) | Match regular expressions in `case`. |
| OR-059 | 0.0.88 | 2026-08-24 | [#111](https://github.com/thomas-pendragon/dablang/pull/111) | Give `case` an implicit `else nil`. |
| EX-011 | 0.0.89 | 2026-08-25 | [#112](https://github.com/thomas-pendragon/dablang/pull/112) | Allow one interpolation expression splice from the then-supported expression grammar, with exact source spans and evaluate-once ordering, without nested interpolation or an implicit text-conversion policy. |
| EX-012 | 0.0.90 | 2026-08-27 | [#113](https://github.com/thomas-pendragon/dablang/pull/113) | Add the nested interpolation scanner and delimiter-balancing diagnostics across supported nested expressions and String literals. |
| EX-038 | 0.0.91 | 2026-09-25 | [#114](https://github.com/thomas-pendragon/dablang/pull/114) | Define and enforce the runtime representation of Modern function results against their declared return types before value conversion, including numeric literals, parameters, locals, and calls; decide overflow, cross-width, and `nil` behavior in a separate semantic contract while preserving Legacy and established non-Modern behavior. |
| EX-036 | 0.0.92 | 2026-09-27 | [#115](https://github.com/thomas-pendragon/dablang/pull/115) | Add a distinct contextual `value to String` conversion for a bounded set of built-in value types, keeping `as` and `as?` as checked casts; define the minimal built-in conversion substrate and safety contract without admitting user-defined conversion declarations, interpolation conversion, or `to?`. |
| EX-013 | 0.0.93 |  |  | Define the explicit interpolation text-conversion contract, including supported value types, dispatch, nil behavior, failures, and evaluation guarantees. |
| EX-035 | 0.0.94 |  |  | Add a variadic VM `INTERPOLATE` opcode that consumes one template String followed by N integer insertion indices and N runtime values, represented as ordered `(index, value)` pairs, and define its bytecode encoding, validation, conversion handoff, evaluation order, String/encoding behavior, failures, and ownership contract. |
| IN-015 | 0.0.95 |  |  | Extend String interpolation to general supported expressions, nesting, and an explicit advanced text-conversion contract. |
| IN-016 | 0.0.96 |  |  | Support ordinary double-quoted multiline String literals under an exact newline and indentation contract. |
| EX-014 | 0.0.97 |  |  | Add a basic non-dedenting HEREDOC with an exact opener, delimiter grammar, terminator-matching rule, raw line capture, newline retention, and unterminated-source diagnostics, without escapes or interpolation. |
| EX-015 | 0.0.98 |  |  | Define HEREDOC dedentation, including the indentation baseline, blank lines, mixed space/TAB handling, closing-delimiter indentation, and preserved line endings. |
| EX-016 | 0.0.99 |  |  | Define HEREDOC escape and interpolation parity with established String contracts, including delimiter-controlled modes, nested scanning, conversion, and exact diagnostics. |
| OR-060 | 0.0.100 |  |  | Add dedenting HEREDOC String literals as a separate syntax contract. |
| OR-061 | 0.0.101 |  |  | Add the canonical trailing `do ... end` block representation and attach it to the preceding call form without yet defining invocation or yield. |
| OR-064 | 0.0.102 |  |  | Define the block invocation and yield contract. |
| OR-062 | 0.0.103 |  |  | Add block parameters with `do \|value\|`. |
| OR-063 | 0.0.104 |  |  | Preserve lexical captures in modern blocks. |
| EX-017 | 0.0.105 |  |  | Add the concrete `Int#times` block-dispatch and iteration contract required by PL-011 without opening general numeric or collection iteration dispatch. |
| PL-011 | 0.0.106 |  |  | Pass executable ladder [PL-011](#pl-011-pass-a-block-parameter): invoke `times`, consume its block parameter, and print `012\n`. |
| OR-065 | 0.0.107 |  |  | Parse modern `class ... end`. |
| OR-066 | 0.0.108 |  |  | Support one nominal superclass. |
| EX-018 | 0.0.109 |  |  | Install parsed Modern instance methods into their owning class with exact selector, signature, visibility-independent identity, duplicate handling, metadata, and artifact registration, without yet admitting receiver calls. |
| EX-019 | 0.0.110 |  |  | Add general calls on statically typed receivers against installed instance-method signatures, including evaluate-once receiver order, target resolution, arity, argument checks, and result typing, without virtual override dispatch. |
| EX-020 | 0.0.111 |  |  | Define virtual instance-method lookup through the nominal superclass chain and enforce override compatibility, ambiguity, duplicate, and runtime-dispatch guarantees. |
| OR-067 | 0.0.112 |  |  | Dispatch modern instance methods. |
| OR-068 | 0.0.113 |  |  | Support `self`. |
| OR-069 | 0.0.114 |  |  | Support class-object methods written as `def self.name`. |
| PL-012 | 0.0.115 |  |  | Pass executable ladder [PL-012](#pl-012-call-a-class-object-method): define a class-object method and print its returned String. |
| EX-037 | 0.0.116 |  |  | Add user-defined target-type conversions in Modern classes after class declarations, instance-method installation, inheritance, receiver calls, and virtual dispatch; decide the declaration syntax and specify ownership, override, result, and failure contracts separately. Do not retroactively expand the closed built-in `to String` scope or introduce `to?` without another decision. |
| EX-021 | 0.0.117 |  |  | Synthesize one bounded implicit CLI entry callable from non-declaration top-level statements in the designated entry source unit, without top-level bindings, explicit-main coexistence, or multi-unit semantics. |
| EX-022 | 0.0.118 |  |  | Define the collision and precedence policy between the implicit CLI entry, an explicit `main`, manifest-selected entrypoints, and reserved generated symbols. |
| EX-023 | 0.0.119 |  |  | Define top-level `let` and `var` binding initialization, scope, capture, persistence, and teardown within the designated implicit CLI entry. |
| EX-024 | 0.0.120 |  |  | Define designated-entry selection, declaration resolution, execution order, transactionality, and binding/object lifetime across multiple source units. |
| OR-070 | 0.0.121 |  |  | Normalize top-level CLI statements into the entry callable. |
| OR-071 | 0.0.122 |  |  | Verification-only: confirm the callable-name `!` lexical contract established by OR-036 remains active at this integration point; do not add a second suffix syntax. |
| OR-073 | 0.0.123 |  |  | Add `mutable def` for mutation-capable non-bang methods. |
| OR-074 | 0.0.124 |  |  | Preserve method-mutability metadata in compiled artifacts. |
| OR-075 | 0.0.125 |  |  | Parse declared fields written as `let @name` or `var @name`. |
| EX-026 | 0.0.126 |  |  | Store each declared field's type contract in class layout, compiler metadata, reflection, and artifacts without yet enforcing reads, writes, or construction completeness. |
| EX-027 | 0.0.127 |  |  | Enforce declared-field read and assignment contracts, including assignability, receiver access, and provably invalid uninitialized reads, without completing constructor-path analysis. |
| EX-028 | 0.0.128 |  |  | Parse, type-check, and store literal field defaults as immutable declaration metadata without applying them during object construction. |
| EX-029 | 0.0.129 |  |  | Add per-declaration `public`, `protected`, and `private` syntax plus visibility metadata without enforcing access. |
| EX-030 | 0.0.130 |  |  | Enforce private member access, inheritance visibility, generated-member access, and diagnostics. |
| EX-031 | 0.0.131 |  |  | Enforce protected member access through the exact subclass, receiver, inheritance, and generated-member rules. |
| OR-078 | 0.0.132 |  |  | Add `public`, `protected`, and `private` member visibility. |
| EX-032 | 0.0.133 |  |  | Generate ordinary field readers with the declared return contract and visibility, without Bool-specific naming or unresolved-selector acceptance. |
| EX-033 | 0.0.134 |  |  | Generate exact-Bool predicate readers with the `name?` selector while keeping nullable Bool, `any`, and other contracts on the ordinary reader name. |
| EX-034 | 0.0.135 |  |  | Validate generated reader selectors against declared, inherited, overridden, and other generated methods, rejecting collisions instead of overloading. |
| OR-079 | 0.0.136 |  |  | Generate public readers, including `name?` for exact Bool fields. |
| OR-080 | 0.0.137 |  |  | Generate setters for `public writable var` fields. |
| OR-081 | 0.0.138 |  |  | Parse construction-only `initialize`. |
| OR-082 | 0.0.139 |  |  | Exclude `initialize` from ordinary method dispatch. |
| OR-083 | 0.0.140 |  |  | Route normal construction exclusively through `Type.new`. |
| OR-084 | 0.0.141 |  |  | Synthesize a no-argument initializer when every field has a valid default. |
| OR-077 | 0.0.142 |  |  | Add literal field defaults. |
| OR-085 | 0.0.143 |  |  | Require every non-nullable field to be initialized on successful construction. |
| OR-076 | 0.0.144 |  |  | Add declared-field type contracts. |
| PL-016 | 0.0.145 |  |  | Pass executable ladder [PL-016](#pl-016-construct-and-read-a-defaulted-field): construct an object with a literal default and print it through the generated reader. |
| OR-086 | 0.0.146 |  |  | Allow a `let` field to be assigned only once during construction. |
| PL-017 | 0.0.147 |  |  | Pass executable ladder [PL-017](#pl-017-initialize-a-required-field): initialize a required `let` field through `initialize` and print it through the generated reader. |
| OR-087 | 0.0.148 |  |  | Add `autoinitialize`. |
| OR-088 | 0.0.149 |  |  | Materialize fresh collection defaults for each constructed object. |
| OR-089 | 0.0.150 |  |  | Let generated initializers accept positional and keyword arguments. |
| OR-090 | 0.0.151 |  |  | Construct `Counter` correctly from its defaulted `@counts` field. |
| PL-018 | 0.0.152 |  |  | Pass executable ladder [PL-018](#pl-018-use-a-generated-field-setter): construct a defaulted writable field, update it through the generated setter, and print both values. |
| PL-013 | 0.0.153 |  |  | Pass executable ladder [PL-013](#pl-013-mutate-an-object): construct a counter, call a bang mutator twice, and print the field-backed result. |
| OR-091 | 0.0.154 |  |  | Make every ordinary parameter addressable by its declared keyword name. |
| OR-092 | 0.0.155 |  |  | Bind positional arguments left to right. |
| OR-093 | 0.0.156 |  |  | Bind keyword arguments by name. |
| OR-094 | 0.0.157 |  |  | Accept keyword arguments in any order. |
| OR-095 | 0.0.158 |  |  | Reject a positional argument after the first keyword argument. |
| OR-096 | 0.0.159 |  |  | Diagnose duplicate, missing, and unknown arguments precisely. |
| PL-019 | 0.0.160 |  |  | Pass executable ladder [PL-019](#pl-019-call-with-keyword-arguments): bind two keyword arguments supplied out of declaration order and print them in parameter order. |
| OR-097 | 0.0.161 |  |  | Support immutable scalar literal parameter defaults. |
| PL-020 | 0.0.162 |  |  | Pass executable ladder [PL-020](#pl-020-omit-a-defaulted-argument): materialize an omitted scalar default and override it through an explicit keyword argument. |
| OR-098 | 0.0.163 |  |  | Support recursively literal Array, Map, and Set parameter defaults. |
| OR-099 | 0.0.164 |  |  | Add conditional keyword forwarding with `name?: value`. |
| OR-100 | 0.0.165 |  |  | Keep explicit `name: nil` distinct from omission through `name?: nil`. |
| OR-101 | 0.0.166 |  |  | Distinguish dynamic `any` from statically restricted `Object`. |
| OR-102 | 0.0.167 |  |  | Treat user classes as nominal types. |
| OR-103 | 0.0.168 |  |  | Parse union contracts written as `A \| B`. |
| OR-104 | 0.0.169 |  |  | Normalize union contracts. |
| OR-105 | 0.0.170 |  |  | Define `T?` as `T \| Nil`. |
| OR-106 | 0.0.171 |  |  | Check statically known call arguments. |
| OR-107 | 0.0.172 |  |  | Check dynamic call contracts at runtime. |
| OR-108 | 0.0.173 |  |  | Narrow control flow through `is`. |
| OR-109 | 0.0.174 |  |  | Add the reserved, non-overridable `nil?` predicate. |
| OR-110 | 0.0.175 |  |  | Narrow nullable values after `nil?`, including terminating postfix guards. |
| PL-021 | 0.0.176 |  |  | Pass executable ladder [PL-021](#pl-021-narrow-a-nullable-value): narrow a nullable String through a terminating `nil?` guard and print both result paths. |
| OR-111 | 0.0.177 |  |  | Parse `const T` reference contracts. |
| OR-112 | 0.0.178 |  |  | Enforce shallow const receiver access. |
| OR-113 | 0.0.179 |  |  | Treat ordinary methods as non-mutating by default. |
| OR-114 | 0.0.180 |  |  | Reject a bang call through a const receiver at compile time. |
| PL-022 | 0.0.181 |  |  | Pass executable ladder [PL-022](#pl-022-read-through-a-const-receiver): pass an object through a const contract and read its generated field accessor. |
| EX-025 | 0.0.182 |  |  | Enforce method-mutability compatibility across overrides and protocol requirements using the preserved metadata, without performing dynamic runtime enforcement. |
| OR-115 | 0.0.183 |  |  | Raise `MutabilityError` for a dynamically resolved mutable non-bang call through const. |
| OR-072 | 0.0.184 |  |  | Make every bang method mutation-capable by language guarantee. |
| OR-116 | 0.0.185 |  |  | Add `immutable class`. |
| OR-117 | 0.0.186 |  |  | Make String an immutable class. |
| OR-118 | 0.0.187 |  |  | Parse applied generic types as `Type[T]`. |
| OR-119 | 0.0.188 |  |  | Validate generic arity and preserve applied arguments as runtime metadata. |
| OR-120 | 0.0.189 |  |  | Give invariant applied types distinct identities. |
| OR-121 | 0.0.190 |  |  | Enforce element contracts for `Array[T]`. |
| OR-122 | 0.0.191 |  |  | Enforce element contracts for `Set[T]`. |
| OR-123 | 0.0.192 |  |  | Enforce key and value contracts for `Map[K, V]`. |
| OR-124 | 0.0.193 |  |  | Add the read projection `out T`. |
| OR-125 | 0.0.194 |  |  | Support the `const Array[out T]` read-only covariant view. |
| OR-126 | 0.0.195 |  |  | Implement the target `truthy?` contract. |
| OR-127 | 0.0.196 |  |  | Implement value-returning short-circuit `&&` and `\|\|`. |
| OR-128 | 0.0.197 |  |  | Implement nil-only coalescing with `??`. |
| PL-023 | 0.0.198 |  |  | Pass executable ladder [PL-023](#pl-023-combine-short-circuit-values): print values produced by nil coalescing and Boolean short-circuit evaluation. |
| OR-129 | 0.0.199 |  |  | Evaluate receiver and key exactly once in compound indexed assignment. |
| EX-005 | 0.0.200 |  |  | Constant-fold eligible literal expressions only after the supported operator set, precedence, and evaluation contracts are established, without changing runtime semantics. |
| OR-130 | 0.0.201 |  |  | Define comparator blocks through the negative, zero, positive contract. |
| OR-131 | 0.0.202 |  |  | Add the runtime error-handler stack. |
| OR-132 | 0.0.203 |  |  | Add the `Error` root class with an immutable message. |
| OR-133 | 0.0.204 |  |  | Add the `raise` opcode and compiler lowering. |
| OR-134 | 0.0.205 |  |  | Reject statically known non-Error raised values. |
| OR-135 | 0.0.206 |  |  | Support one `begin` and `rescue` clause. |
| OR-136 | 0.0.207 |  |  | Match rescued errors through nominal subtyping. |
| PL-024 | 0.0.208 |  |  | Pass executable ladder [PL-024](#pl-024-rescue-an-error): raise an Error, select its matching rescue clause, and continue with deterministic output. |
| OR-137 | 0.0.209 |  |  | Support union contracts in `rescue`. |
| OR-138 | 0.0.210 |  |  | Define the implicit rescue-local `error`. |
| OR-139 | 0.0.211 |  |  | Support an explicit rescue alias such as `rescue io_error : IOError`. |
| OR-140 | 0.0.212 |  |  | Test multiple rescue clauses in source order. |
| OR-141 | 0.0.213 |  |  | Add bare `raise` rethrow inside an active rescue. |
| OR-142 | 0.0.214 |  |  | Record the handled error automatically as a replacement error's cause. |
| OR-143 | 0.0.215 |  |  | Support `ensure`. |
| OR-144 | 0.0.216 |  |  | Unwind correctly through nested blocks and ensure clauses. |
| OR-145 | 0.0.217 |  |  | Standardize uncaught-Error diagnostics and process status. |
| PL-025 | 0.0.218 |  |  | Pass executable ladder [PL-025](#pl-025-run-an-ensure-clause): complete a protected body and run its ensure clause in observable order. |
| OR-146 | 0.0.219 |  |  | Introduce one unambiguous traced heap-object header. |
| OR-147 | 0.0.220 |  |  | Maintain a registry of allocated heap objects. |
| OR-148 | 0.0.221 |  |  | Trace VM registers as GC roots. |
| OR-149 | 0.0.222 |  |  | Trace call frames as GC roots. |
| OR-150 | 0.0.223 |  |  | Trace globals and class fields as GC roots. |
| OR-151 | 0.0.224 |  |  | Trace Array elements. |
| OR-152 | 0.0.225 |  |  | Trace Set elements. |
| OR-153 | 0.0.226 |  |  | Trace Map keys and values. |
| OR-154 | 0.0.227 |  |  | Trace closures and captured boxes. |
| OR-155 | 0.0.228 |  |  | Trace Error objects and cause chains. |
| OR-156 | 0.0.229 |  |  | Implement the GC mark phase. |
| OR-157 | 0.0.230 |  |  | Implement the GC sweep phase. |
| OR-158 | 0.0.231 |  |  | Add a safe allocation-trigger policy. |
| OR-159 | 0.0.232 |  |  | Collect an unreachable cyclic object graph. |
| OR-160 | 0.0.233 |  |  | Add a long-running sanitizer-backed memory stress gate. |
| OR-161 | 0.0.234 |  |  | Add the modern Array literal `[]`. |
| EX-006 | 0.0.235 |  |  | Define and implement the `for` iteration binder and its lexical scope independently of iterable dispatch and loop lowering. |
| EX-007 | 0.0.236 |  |  | Define the Modern iterable protocol and lower `for` through it after the block yield/call contract exists, without yet selecting a concrete iterable type. |
| EX-008 | 0.0.237 |  |  | Make Array the first concrete Modern iterable, with deterministic source-order iteration through the established iterable protocol. |
| OR-051 | 0.0.238 |  |  | Support `for value in collection`. |
| PL-026 | 0.0.239 |  |  | Pass executable ladder [PL-026](#pl-026-iterate-over-an-array): iterate over an Array in source order and print each bound value. |
| OR-162 | 0.0.240 |  |  | Define `{}` as the empty Map literal. |
| OR-163 | 0.0.241 |  |  | Add non-empty Map literals. |
| OR-164 | 0.0.242 |  |  | Add non-empty Set literals. |
| OR-165 | 0.0.243 |  |  | Define `{,}` as the empty Set literal. |
| OR-166 | 0.0.244 |  |  | Add `Array#shallow_copy`. |
| OR-167 | 0.0.245 |  |  | Add `Array#shift!`. |
| OR-168 | 0.0.246 |  |  | Add collection `empty?` and `size`. |
| PL-027 | 0.0.247 |  |  | Pass executable ladder [PL-027](#pl-027-mutate-and-inspect-an-array): remove the first Array element, print it, and observe the remaining size. |
| OR-169 | 0.0.248 |  |  | Add block-based `any?`. |
| OR-170 | 0.0.249 |  |  | Add typed Set insertion, uniqueness, and iteration. |
| OR-171 | 0.0.250 |  |  | Add Map `has?`, indexed getter, and indexed setter. |
| PL-028 | 0.0.251 |  |  | Pass executable ladder [PL-028](#pl-028-read-and-write-a-map-entry): replace a typed Map value through indexed assignment and print it through indexed lookup. |
| OR-172 | 0.0.252 |  |  | Add compound Map value assignment. |
| OR-173 | 0.0.253 |  |  | Add immutable `MapEntry`. |
| OR-174 | 0.0.254 |  |  | Make `Map#entries` return a fresh mutable snapshot. |
| OR-175 | 0.0.255 |  |  | Add comparator-block `Array#sort!`. |
| PL-014 | 0.0.256 |  |  | Pass executable ladder [PL-014](#pl-014-count-values-in-a-collection): count repeated Strings through Array iteration, Map indexing, coalescing, and assignment. |
| IN-017 | 0.0.257 |  |  | Move public variadic `print` into the standard library after blocks and collection iteration are available: support the required final positional rest parameter and define behavior equivalent to `def print(*args : Object); args.each do |arg|; __sys_print(arg.to_s); end; end`, where `__sys_print` is a private unary runtime primitive. Remove the temporary Modern compiler expansion while preserving zero-, one-, and multi-argument output exactly. |
| OR-176 | 0.0.258 |  |  | Define the CLI entry source unit and its runtime scope. |
| OR-177 | 0.0.259 |  |  | Provide const `arguments` and `program_name`. |
| OR-178 | 0.0.260 |  |  | Provide const `startup_directory`. |
| OR-179 | 0.0.261 |  |  | Provide a const startup snapshot of `env`. |
| OR-180 | 0.0.262 |  |  | Provide `stdin`, `stdout`, and `stderr`. |
| OR-181 | 0.0.263 |  |  | Convert the CLI entry result into process status. |
| OR-182 | 0.0.264 |  |  | Add immutable lexical `Path`. |
| OR-183 | 0.0.265 |  |  | Open a file through `File.open(Path)`. |
| OR-184 | 0.0.266 |  |  | Close block-scoped files on success and error unwinding. |
| OR-185 | 0.0.267 |  |  | Add `InputStream#each_chunk`. |
| OR-186 | 0.0.268 |  |  | Add `OutputStream#write` and `puts`. |
| PL-015 | 0.0.269 |  |  | Pass executable ladder [PL-015](#pl-015-echo-cli-arguments): iterate application arguments and write each one through `stdout.puts`. |
| OR-187 | 0.0.270 |  |  | Add `PathError` and `IOError`. |
| OR-188 | 0.0.271 |  |  | Add `BrokenPipeError < IOError` and silent CLI-boundary handling. |
| OR-189 | 0.0.272 |  |  | Add dynamic `current_directory`. |
| OR-190 | 0.0.273 |  |  | Freeze the exact wordfreq help text as a golden result. |
| OR-191 | 0.0.274 |  |  | Select an external Unicode provider and pin its data version. |
| OR-192 | 0.0.275 |  |  | Materialize a bounded Unicode adapter through a lower Ring. |
| OR-193 | 0.0.276 |  |  | Pass byte chunks without first converting them to String. |
| OR-194 | 0.0.277 |  |  | Add `UTF8.strict_decoder`. |
| OR-195 | 0.0.278 |  |  | Add the decoder `push!` and `process do` lifecycle. |
| OR-196 | 0.0.279 |  |  | Raise `UTF8DecodeError` for malformed or incomplete input. |
| OR-197 | 0.0.280 |  |  | Decode characters split across input chunks. |
| OR-198 | 0.0.281 |  |  | Add an explicit Unicode-scalar view of String. |
| OR-199 | 0.0.282 |  |  | Iterate String by extended-grapheme-cluster Character values. |
| OR-200 | 0.0.283 |  |  | Add `Character#letter?` and `Character#number?`. |
| OR-201 | 0.0.284 |  |  | Add the default Unicode word segmenter. |
| OR-202 | 0.0.285 |  |  | Preserve word segmentation across decoded chunk boundaries. |
| OR-203 | 0.0.286 |  |  | Flush the final word segment correctly. |
| OR-204 | 0.0.287 |  |  | Add `String#normalized_casefold`. |
| OR-205 | 0.0.288 |  |  | Add locale-independent `compare_unicode_scalars`. |
| IN-018 | 0.0.289 |  |  | Add Dab Modern support to the public site's syntax highlighter, register the `dab` fenced-code language, and render the canonical public program with ```` ```dab ```` instead of ```` ```ruby ````. |
| OR-206 | 0.0.290 |  |  | Parse the complete recorded `wordfreq.dabm` source. |
| OR-207 | 0.0.291 |  |  | Pass unit contracts for `CommandLine` and `CommandLineParser`. |
| OR-208 | 0.0.292 |  |  | Implement all `--top`, `-n`, duplicate, and invalid-value behavior. |
| OR-209 | 0.0.293 |  |  | Implement the confirmed `-` and `--` source-selection behavior. |
| OR-210 | 0.0.294 |  |  | Deduplicate selected sources through Set exactly as the recorded program specifies. |
| OR-211 | 0.0.295 |  |  | Preserve the default top limit through conditional keyword forwarding. |
| OR-212 | 0.0.296 |  |  | Aggregate standard input and multiple files into one result. |
| OR-213 | 0.0.297 |  |  | Process every source incrementally through `Counter`. |
| OR-214 | 0.0.298 |  |  | Count normalized segments through Map and compound assignment. |
| OR-215 | 0.0.299 |  |  | Sort by descending count and ascending Unicode scalar sequence. |
| OR-216 | 0.0.300 |  |  | Exit successfully on help without opening input or initializing Unicode. |
| OR-217 | 0.0.301 |  |  | Implement usage, input, output, and cause-chain error behavior. |
| OR-218 | 0.0.302 |  |  | Guarantee all-or-nothing result output and silent broken-pipe termination. |
| OR-219 | 0.0.303 |  |  | Pass large-input, chunk-boundary, invalid-UTF-8, and inherited legacy regression gates. |
| IN-019 | 0.0.304 |  |  | Add a simple application bundler that combines a compiled Dab program image with the native VM into one directly runnable executable per supported target, requiring no Dab toolchain or runtime installation and no non-system runtime libraries except application-declared FFI dependencies. |
| OR-220 | 0.0.305 |  |  | Ship installable wordfreq through the application bundler with one reproducible build-and-run command and the final release gate. |
| OR-221 | 0.1.0 |  |  | Promote the verified implementation without changing the recorded wordfreq source or its behavior. |

## Explicitly deferred beyond 0.1

The following accepted or proposed `0.x` design areas are not prerequisites for
the first wordfreq release:

- protocols and protocol defaults;
- the complete `exact` contract;
- commutative operator relations and the full equality-dispatch model;
- extension replacement, prepend, append, around, and deletion;
- dynamic `$` fields;
- namespaces and `using`;
- complete callable types, method references, and context blocks;
- full generic inference;
- general annotations and arbitrary external materialization;
- the complete `initialize` / `setup` / pure-function construction model;
- ARC;
- runtime language modification;
- the complete redesigned Rings model;
- the structured CLI layer and declarative `[cli]` DSL.

These remain candidates for later `0.x` milestones and must be selected through
new acceptance programs rather than silently joining the Dab `0.1.0` gate.
