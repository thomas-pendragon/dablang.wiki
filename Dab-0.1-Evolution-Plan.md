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

- `Original #` is the immutable integer identifier assigned to each row in the
  initial roadmap: implementation steps `1`–`220` and the final `0.1.0`
  promotion as `221`. It is never renumbered when work is inserted, removed,
  deferred, or reordered.
- A row inserted outside the initial roadmap uses `—` for `Original #`.
- `Version` records the planned delivery version. It may move before delivery
  when an earlier version is inserted, without changing `Original #`.
- Implementation and merge order do not have to follow `Original #`. Independent
  rows may proceed in parallel, and the next ready owner-approved row may move
  into the next delivery slot.
- Root `VERSION` always advances monotonically and sequentially. A versioned
  merge uses the next free patch number; it never skips or decreases a number.
  Until a row is merged, its `Version` cell is provisional and may be reassigned
  to reflect the actual merge order while its `Original #` remains unchanged.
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

The inserted `P01`–`P15` rows below are executable integration milestones,
ordered by increasing language and runtime complexity. Each program is a
source-level acceptance target, not evidence that its syntax or semantics are
already implemented. A program row is complete only when its exact source is a
primary sequential `test/modern_source/*.dabmtest` fixture that compiles,
assembles, and runs through the normal Modern harness with byte-exact
application output. RSpec may supplement that proof but never replace it.

Any syntax, capability, type, diagnostic, or compatibility question exposed by
one of these programs still requires the normal owner decision before mutable
work. The implementation for a program row must preserve earlier ladder
programs unchanged and add focused negative core fixtures for the newly opened
boundary.

### P01: call a helper

```dab
def emit()
  print("hello\n")
end

def main()
  emit()
end
```

Expected application stdout: `hello\n`.

### P02: bind and print a local

```dab
def main()
  let message = "hello\n"
  print(message)
end
```

Expected application stdout: `hello\n`.

### P03: reassign a local

```dab
def main()
  var message = "first\n"
  message = "second\n"
  print(message)
end
```

Expected application stdout: `second\n`.

### P04: use a typed local

```dab
def main()
  let message : String = "typed\n"
  print(message)
end
```

Expected application stdout: `typed\n`.

### P05: print a returned call value

```dab
def label() : String
  return "returned\n"
end

def main()
  print(label())
end
```

Expected application stdout: `returned\n`.

### P06: interpolate a parameter

```dab
def greet(name : String) : String
  return "Hello, #{name}!\n"
end

def main()
  print(greet("Dab"))
end
```

Expected application stdout: `Hello, Dab!\n`.

### P07: choose a value with if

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

### P08: use postfix guards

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

### P09: run a finite while loop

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

### P10: select with case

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

### P11: pass a block parameter

```dab
def main()
  3.times do |index|
    print(index)
  end
  print("\n")
end
```

Expected application stdout: `012\n`.

### P12: call a class-object method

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

### P13: mutate an object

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

### P14: count values in a collection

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

### P15: echo CLI arguments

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

| Original # | Version | Date | PR | Description |
| --- | --- | --- | --- | --- |
| 1 | 0.0.1 | 2026-07-30 | [#12](https://github.com/thomas-pendragon/dablang/pull/12) | Add one authoritative version source and compiler `--version`. |
| 2 | 0.0.2 | 2026-07-30 | [#13](https://github.com/thomas-pendragon/dablang/pull/13) | Report the same version from the assembler, VM, and remaining shipped tools. |
| — | 0.0.3 | 2026-07-31 | [#14](https://github.com/thomas-pendragon/dablang/pull/14) | Build and test Dab on GitHub-hosted Windows and macOS runners in CI. |
| 3 | 0.0.4 | 2026-07-31 | [#15](https://github.com/thomas-pendragon/dablang/pull/15) | Add an automatically checked supported-toolchain preflight. |
| 4 | 0.0.5 | 2026-07-31 | [#16](https://github.com/thomas-pendragon/dablang/pull/16) | Provide one command that runs the complete inherited gate. |
| 5 | 0.0.6 | 2026-07-31 | [#17](https://github.com/thomas-pendragon/dablang/pull/17) | Run the real Ruby RSpec suite in the gate and remove the misleading `rake spec` meaning. |
| — | 0.0.7 | 2026-07-31 | [#18](https://github.com/thomas-pendragon/dablang/pull/18) | Reduce successful-test log verbosity while retaining full failure diagnostics and an explicit verbose mode. |
| 6 | 0.0.8 | 2026-07-31 | [#19](https://github.com/thomas-pendragon/dablang/pull/19) | Fix the active `readbin_spec` failure. |
| 7 | 0.0.9 | 2026-07-31 | [#20](https://github.com/thomas-pendragon/dablang/pull/20) | Make the test harness enforce declared timeouts. |
| 8 | 0.0.10 | 2026-07-31 | [#21](https://github.com/thomas-pendragon/dablang/pull/21) | Detect unintended generated-documentation churn during validation. |
| 9 | 0.0.11 | 2026-07-31 | [#22](https://github.com/thomas-pendragon/dablang/pull/22) | Record active, pending, and disabled test suites in a machine-checkable manifest. |
| 10 | 0.0.12 | 2026-07-31 | [#23](https://github.com/thomas-pendragon/dablang/pull/23) | Establish a reproducible legacy source-to-VM smoke test. |
| 11 | 0.0.13 | 2026-07-31 | [#24](https://github.com/thomas-pendragon/dablang/pull/24) | Add a dedicated AddressSanitizer build. |
| 12 | 0.0.14 | 2026-07-31 | [#25](https://github.com/thomas-pendragon/dablang/pull/25) | Add a dedicated UndefinedBehaviorSanitizer build. |
| — | 0.0.15 | 2026-07-31 | [#26](https://github.com/thomas-pendragon/dablang/pull/26) | Define and enforce a curated public-site publication boundary and navigation so repository-internal, generated, and validation documentation is not presented automatically as product content while preserving `dablang.net` as the canonical domain. |
| — | 0.0.16 | 2026-08-01 | [#27](https://github.com/thomas-pendragon/dablang/pull/27) | Use the Product Design workflow to produce exactly three visual directions, obtain an owner selection, implement the selected responsive and accessible public-site shell, and complete visual design QA. |
| — | 0.0.17 | 2026-08-01 | [#28](https://github.com/thomas-pendragon/dablang/pull/28) | Rewrite the README and homepage as concise summaries of the Dab 1.0 design vision, and add prominent dedicated pages for the planned Dab 0.1 contract and its canonical reference program. |
| 13 | 0.0.18 | 2026-08-01 | [#30](https://github.com/thomas-pendragon/dablang/pull/30) | Fix the known dangling-pointer runtime path. |
| 14 | 0.0.19 | 2026-08-01 | [#29](https://github.com/thomas-pendragon/dablang/pull/29) | Add a regression contract for correct multilevel Ring snapshot writing. |
| 15 | 0.0.20 | 2026-08-01 | [#31](https://github.com/thomas-pendragon/dablang/pull/31) | Validate the bytecode header and section table before loading. |
| 17 | 0.0.21 | 2026-08-01 | [#32](https://github.com/thomas-pendragon/dablang/pull/32) | Reject unknown opcodes deterministically. |
| 16 | 0.0.22 | 2026-08-01 | [#35](https://github.com/thomas-pendragon/dablang/pull/35) | Validate section ranges, lengths, and arithmetic overflow. |
| 18 | 0.0.23 | 2026-08-01 | [#36](https://github.com/thomas-pendragon/dablang/pull/36) | Reject malformed String and symbol data deterministically. |
| 19 | 0.0.24 | 2026-08-01 | [#34](https://github.com/thomas-pendragon/dablang/pull/34) | Mark FFI explicitly as an unsafe trusted-local capability. |
| 20 | 0.0.25 | 2026-08-02 | [#38](https://github.com/thomas-pendragon/dablang/pull/38) | Establish a combined sanitizer gate for supported trusted artifacts. |
| 21 | 0.0.26 | 2026-08-02 | [#39](https://github.com/thomas-pendragon/dablang/pull/39) | Add an explicit syntax-profile model to the parser API. |
| 22 | 0.0.27 | 2026-08-02 | [#40](https://github.com/thomas-pendragon/dablang/pull/40) | Add the explicit `--syntax=legacy` override. |
| 23 | 0.0.28 | 2026-08-02 | [#41](https://github.com/thomas-pendragon/dablang/pull/41) | Make `.dab` select legacy syntax automatically. |
| 24 | 0.0.29 | 2026-08-02 | [#42](https://github.com/thomas-pendragon/dablang/pull/42) | Make `.dabm` select modern syntax automatically. |
| 25 | 0.0.30 | 2026-08-02 | [#43](https://github.com/thomas-pendragon/dablang/pull/43) | Select syntax per source unit rather than through global compiler state. |
| 26 | 0.0.31 | 2026-08-02 | [#44](https://github.com/thomas-pendragon/dablang/pull/44) | Share scanner and source-location infrastructure between syntax parsers. |
| 27 | 0.0.32 | 2026-08-02 | [#45](https://github.com/thomas-pendragon/dablang/pull/45) | Add the modern-source fixture format. |
| 28 | 0.0.33 | 2026-08-02 | [#46](https://github.com/thomas-pendragon/dablang/pull/46) | Add exact diagnostic fixtures for modern syntax. |
| 29 | 0.0.34 | 2026-08-02 | [#47](https://github.com/thomas-pendragon/dablang/pull/47) | Compile a modern application against the compiled legacy standard-library Ring. |
| 30 | 0.0.35 | 2026-08-03 | [#48](https://github.com/thomas-pendragon/dablang/pull/48) | Compile and run a minimal modern `def main ... end` program. |
| 31 | 0.0.36 | 2026-08-03 | [#49](https://github.com/thomas-pendragon/dablang/pull/49) | Treat a newline as a modern statement separator. |
| — | 0.0.37 | 2026-08-03 | [#50](https://github.com/thomas-pendragon/dablang/pull/50) | Replace the JSON `.dabmtest` envelope with the repository-native section format: required `## SOURCE`, `## SCHEMA VERSION`, and `## STATUS`, plus `## STDOUT` or `## STDERR` only when the exact expected stream is non-empty. |
| 32 | 0.0.38 | 2026-08-03 | [#51](https://github.com/thomas-pendragon/dablang/pull/51) | Retain the semicolon as an optional modern statement separator. |
| 33 | 0.0.39 | 2026-08-03 | [#52](https://github.com/thomas-pendragon/dablang/pull/52) | Support modern `#` and `//` comments. |
| 34 | 0.0.40 | 2026-08-03 | [#55](https://github.com/thomas-pendragon/dablang/pull/55) | Support modern `nil`, Bool, and numeric literals. |
| 35 | 0.0.41 | 2026-08-04 | [#58](https://github.com/thomas-pendragon/dablang/pull/58) | Support basic single-line modern String literals: double quotes, valid UTF-8 excluding NUL, and exactly the `\"`, `\n`, and `\r` escapes, with no interpolation. |
| — | 0.0.42 | 2026-08-04 | [#60](https://github.com/thomas-pendragon/dablang/pull/60) | Reject invalid modern literal forms with exact source-attributed diagnostics and transactional failure. |
| — | 0.0.43 | 2026-08-04 | [#61](https://github.com/thomas-pendragon/dablang/pull/61) | Add complex String escape codes under a separately recorded closed escape contract. |
| — | 0.0.44 | 2026-08-06 | [#62](https://github.com/thomas-pendragon/dablang/pull/62) | Improve Modern structural diagnostics for invalid forms of the implemented fixed single-main shell while preserving the generic fallback for deferred grammar. |
| 36 | 0.0.45 | 2026-08-06 | [#63](https://github.com/thomas-pendragon/dablang/pull/63) | Allow callable identifiers ending in `?` or `!`. |
| 37 | 0.0.46 | 2026-08-06 | [#65](https://github.com/thomas-pendragon/dablang/pull/65) | Parse modern `def ... end`. |
| 38 | 0.0.47 | 2026-08-06 | [#66](https://github.com/thomas-pendragon/dablang/pull/66) | Parse `name : Type` parameters and optional return contracts. |
| 39 | 0.0.48 | 2026-08-07 | [#67](https://github.com/thomas-pendragon/dablang/pull/67) | Support ordinary parenthesized calls in modern syntax. |
| 40 | 0.0.49 | 2026-08-07 | [#68](https://github.com/thomas-pendragon/dablang/pull/68) | Support dot calls and argumentless property-style calls. |
| — | 0.0.50 | 2026-08-07 | [#69](https://github.com/thomas-pendragon/dablang/pull/69) | Allow an approved member-call result to be used as a value while keeping nested use as another call's argument deferred. |
| — | 0.0.51 | 2026-08-07 | [#70](https://github.com/thomas-pendragon/dablang/pull/70) | Allow an approved member-call result to be nested as an argument of another ordinary call. |
| — | 0.0.52 | 2026-08-07 | [#71](https://github.com/thomas-pendragon/dablang/pull/71) | Preserve Modern `print` source compatibility safely: lower zero literal arguments as no operation and multiple literal arguments as ordered unary print operations, while keeping M8 member-result calls exactly unary. |
| — | 0.0.53 | 2026-08-08 | [#72](https://github.com/thomas-pendragon/dablang/pull/72) | Pass executable ladder [P01](#p01-call-a-helper): call a zero-argument helper from `main` and print `hello\n`. |
| 41 | 0.0.54 | 2026-08-08 | [#73](https://github.com/thomas-pendragon/dablang/pull/73) | Add fixed local bindings with `let`. |
| — | 0.0.55 | 2026-08-08 | [#74](https://github.com/thomas-pendragon/dablang/pull/74) | Pass executable ladder [P02](#p02-bind-and-print-a-local): bind a String literal with `let` and print the local value. |
| 42 | 0.0.56 | 2026-08-08 | [#75](https://github.com/thomas-pendragon/dablang/pull/75) | Add reassignable local bindings with `var`. |
| — | 0.0.57 |  |  | Pass executable ladder [P03](#p03-reassign-a-local): reassign a `var` local and print its final value. |
| 43 | 0.0.58 |  |  | Add colon-form local type annotations. |
| — | 0.0.59 |  |  | Pass executable ladder [P04](#p04-use-a-typed-local): bind and print a `String`-typed local. |
| 44 | 0.0.60 |  |  | Diagnose reassignment to a `let` binding. |
| 45 | 0.0.61 |  |  | Support value-returning and bare `return`. |
| — | 0.0.62 |  |  | Pass executable ladder [P05](#p05-print-a-returned-call-value): return a String from a helper and print the nested call result. |
| — | 0.0.63 |  |  | Add simple Ruby-style String interpolation with `#{...}` for a separately bounded expression and text-conversion subset. |
| — | 0.0.64 |  |  | Pass executable ladder [P06](#p06-interpolate-a-parameter): interpolate a typed parameter in a returned greeting and print it. |
| — | 0.0.65 |  |  | Constant-fold eligible literal expressions and String interpolation without changing runtime semantics. |
| 46 | 0.0.66 |  |  | Support `if`, `else`, and `end`. |
| — | 0.0.67 |  |  | Pass executable ladder [P07](#p07-choose-a-value-with-if): choose and print a returned String through `if`/`else`. |
| 47 | 0.0.68 |  |  | Support `elsif`. |
| 48 | 0.0.69 |  |  | Support `unless`. |
| 49 | 0.0.70 |  |  | Support postfix `if` and `unless`. |
| — | 0.0.71 |  |  | Pass executable ladder [P08](#p08-use-postfix-guards): use postfix guards to print exactly one branch. |
| 50 | 0.0.72 |  |  | Support `while ... end`. |
| — | 0.0.73 |  |  | Pass executable ladder [P09](#p09-run-a-finite-while-loop): reassign a Bool guard so a `while` loop prints exactly once and terminates. |
| 51 | 0.0.74 |  |  | Support `for value in collection`. |
| 52 | 0.0.75 |  |  | Support `break`. |
| 53 | 0.0.76 |  |  | Support `next`. |
| 54 | 0.0.77 |  |  | Evaluate a `case` subject exactly once. |
| 55 | 0.0.78 |  |  | Support literal `when` patterns. |
| 56 | 0.0.79 |  |  | Support comma-separated `when` alternatives. |
| — | 0.0.80 |  |  | Pass executable ladder [P10](#p10-select-with-case): return and print a label selected by literal `case` alternatives. |
| 57 | 0.0.81 |  |  | Add regular-expression literals. |
| 58 | 0.0.82 |  |  | Match regular expressions in `case`. |
| 59 | 0.0.83 |  |  | Give `case` an implicit `else nil`. |
| — | 0.0.84 |  |  | Extend String interpolation to general supported expressions, nesting, and an explicit advanced text-conversion contract. |
| — | 0.0.85 |  |  | Support ordinary double-quoted multiline String literals under an exact newline and indentation contract. |
| 60 | 0.0.86 |  |  | Add dedenting HEREDOC String literals as a separate syntax contract. |
| 61 | 0.0.87 |  |  | Add canonical trailing `do ... end` blocks. |
| 62 | 0.0.88 |  |  | Add block parameters with `do \|value\|`. |
| 63 | 0.0.89 |  |  | Preserve lexical captures in modern blocks. |
| 64 | 0.0.90 |  |  | Define the block yield and call contract. |
| — | 0.0.91 |  |  | Pass executable ladder [P11](#p11-pass-a-block-parameter): invoke `times`, consume its block parameter, and print `012\n`. |
| 65 | 0.0.92 |  |  | Parse modern `class ... end`. |
| 66 | 0.0.93 |  |  | Support one nominal superclass. |
| 67 | 0.0.94 |  |  | Dispatch modern instance methods. |
| 68 | 0.0.95 |  |  | Support `self`. |
| 69 | 0.0.96 |  |  | Support class-object methods written as `def self.name`. |
| — | 0.0.97 |  |  | Pass executable ladder [P12](#p12-call-a-class-object-method): define a class-object method and print its returned String. |
| 70 | 0.0.98 |  |  | Normalize top-level CLI statements into the entry callable. |
| 71 | 0.0.99 |  |  | Verification-only: confirm the callable-name `!` lexical contract established by Original #36 remains active at this integration point; do not add a second suffix syntax. |
| 72 | 0.0.100 |  |  | Make every bang method mutation-capable by language guarantee. |
| 73 | 0.0.101 |  |  | Add `mutable def` for mutation-capable non-bang methods. |
| 74 | 0.0.102 |  |  | Preserve method-mutability metadata in compiled artifacts. |
| 75 | 0.0.103 |  |  | Parse declared fields written as `let @name` or `var @name`. |
| 76 | 0.0.104 |  |  | Add declared-field type contracts. |
| 77 | 0.0.105 |  |  | Add literal field defaults. |
| 78 | 0.0.106 |  |  | Add `public`, `protected`, and `private` member visibility. |
| 79 | 0.0.107 |  |  | Generate public readers, including `name?` for exact Bool fields. |
| 80 | 0.0.108 |  |  | Generate setters for `public writable var` fields. |
| 81 | 0.0.109 |  |  | Parse construction-only `initialize`. |
| 82 | 0.0.110 |  |  | Exclude `initialize` from ordinary method dispatch. |
| 83 | 0.0.111 |  |  | Route normal construction exclusively through `Type.new`. |
| 84 | 0.0.112 |  |  | Synthesize a no-argument initializer when every field has a valid default. |
| 85 | 0.0.113 |  |  | Require every non-nullable field to be initialized on successful construction. |
| 86 | 0.0.114 |  |  | Allow a `let` field to be assigned only once during construction. |
| 87 | 0.0.115 |  |  | Add `autoinitialize`. |
| 88 | 0.0.116 |  |  | Materialize fresh collection defaults for each constructed object. |
| 89 | 0.0.117 |  |  | Let generated initializers accept positional and keyword arguments. |
| 90 | 0.0.118 |  |  | Construct `Counter` correctly from its defaulted `@counts` field. |
| — | 0.0.119 |  |  | Pass executable ladder [P13](#p13-mutate-an-object): construct a counter, call a bang mutator twice, and print the field-backed result. |
| 91 | 0.0.120 |  |  | Make every ordinary parameter addressable by its declared keyword name. |
| 92 | 0.0.121 |  |  | Bind positional arguments left to right. |
| 93 | 0.0.122 |  |  | Bind keyword arguments by name. |
| 94 | 0.0.123 |  |  | Accept keyword arguments in any order. |
| 95 | 0.0.124 |  |  | Reject a positional argument after the first keyword argument. |
| 96 | 0.0.125 |  |  | Diagnose duplicate, missing, and unknown arguments precisely. |
| 97 | 0.0.126 |  |  | Support immutable scalar literal parameter defaults. |
| 98 | 0.0.127 |  |  | Support recursively literal Array, Map, and Set parameter defaults. |
| 99 | 0.0.128 |  |  | Add conditional keyword forwarding with `name?: value`. |
| 100 | 0.0.129 |  |  | Keep explicit `name: nil` distinct from omission through `name?: nil`. |
| 101 | 0.0.130 |  |  | Distinguish dynamic `any` from statically restricted `Object`. |
| 102 | 0.0.131 |  |  | Treat user classes as nominal types. |
| 103 | 0.0.132 |  |  | Parse union contracts written as `A \| B`. |
| 104 | 0.0.133 |  |  | Normalize union contracts. |
| 105 | 0.0.134 |  |  | Define `T?` as `T \| Nil`. |
| 106 | 0.0.135 |  |  | Check statically known call arguments. |
| 107 | 0.0.136 |  |  | Check dynamic call contracts at runtime. |
| 108 | 0.0.137 |  |  | Narrow control flow through `is`. |
| 109 | 0.0.138 |  |  | Add the reserved, non-overridable `nil?` predicate. |
| 110 | 0.0.139 |  |  | Narrow nullable values after `nil?`, including terminating postfix guards. |
| 111 | 0.0.140 |  |  | Parse `const T` reference contracts. |
| 112 | 0.0.141 |  |  | Enforce shallow const receiver access. |
| 113 | 0.0.142 |  |  | Treat ordinary methods as non-mutating by default. |
| 114 | 0.0.143 |  |  | Reject a bang call through a const receiver at compile time. |
| 115 | 0.0.144 |  |  | Raise `MutabilityError` for a dynamically resolved mutable non-bang call through const. |
| 116 | 0.0.145 |  |  | Add `immutable class`. |
| 117 | 0.0.146 |  |  | Make String an immutable class. |
| 118 | 0.0.147 |  |  | Parse applied generic types as `Type[T]`. |
| 119 | 0.0.148 |  |  | Validate generic arity and preserve applied arguments as runtime metadata. |
| 120 | 0.0.149 |  |  | Give invariant applied types distinct identities. |
| 121 | 0.0.150 |  |  | Enforce element contracts for `Array[T]`. |
| 122 | 0.0.151 |  |  | Enforce element contracts for `Set[T]`. |
| 123 | 0.0.152 |  |  | Enforce key and value contracts for `Map[K, V]`. |
| 124 | 0.0.153 |  |  | Add the read projection `out T`. |
| 125 | 0.0.154 |  |  | Support the `const Array[out T]` read-only covariant view. |
| 126 | 0.0.155 |  |  | Implement the target `truthy?` contract. |
| 127 | 0.0.156 |  |  | Implement value-returning short-circuit `&&` and `\|\|`. |
| 128 | 0.0.157 |  |  | Implement nil-only coalescing with `??`. |
| 129 | 0.0.158 |  |  | Evaluate receiver and key exactly once in compound indexed assignment. |
| 130 | 0.0.159 |  |  | Define comparator blocks through the negative, zero, positive contract. |
| 131 | 0.0.160 |  |  | Add the runtime error-handler stack. |
| 132 | 0.0.161 |  |  | Add the `Error` root class with an immutable message. |
| 133 | 0.0.162 |  |  | Add the `raise` opcode and compiler lowering. |
| 134 | 0.0.163 |  |  | Reject statically known non-Error raised values. |
| 135 | 0.0.164 |  |  | Support one `begin` and `rescue` clause. |
| 136 | 0.0.165 |  |  | Match rescued errors through nominal subtyping. |
| 137 | 0.0.166 |  |  | Support union contracts in `rescue`. |
| 138 | 0.0.167 |  |  | Define the implicit rescue-local `error`. |
| 139 | 0.0.168 |  |  | Support an explicit rescue alias such as `rescue io_error : IOError`. |
| 140 | 0.0.169 |  |  | Test multiple rescue clauses in source order. |
| 141 | 0.0.170 |  |  | Add bare `raise` rethrow inside an active rescue. |
| 142 | 0.0.171 |  |  | Record the handled error automatically as a replacement error's cause. |
| 143 | 0.0.172 |  |  | Support `ensure`. |
| 144 | 0.0.173 |  |  | Unwind correctly through nested blocks and ensure clauses. |
| 145 | 0.0.174 |  |  | Standardize uncaught-Error diagnostics and process status. |
| 146 | 0.0.175 |  |  | Introduce one unambiguous traced heap-object header. |
| 147 | 0.0.176 |  |  | Maintain a registry of allocated heap objects. |
| 148 | 0.0.177 |  |  | Trace VM registers as GC roots. |
| 149 | 0.0.178 |  |  | Trace call frames as GC roots. |
| 150 | 0.0.179 |  |  | Trace globals and class fields as GC roots. |
| 151 | 0.0.180 |  |  | Trace Array elements. |
| 152 | 0.0.181 |  |  | Trace Set elements. |
| 153 | 0.0.182 |  |  | Trace Map keys and values. |
| 154 | 0.0.183 |  |  | Trace closures and captured boxes. |
| 155 | 0.0.184 |  |  | Trace Error objects and cause chains. |
| 156 | 0.0.185 |  |  | Implement the GC mark phase. |
| 157 | 0.0.186 |  |  | Implement the GC sweep phase. |
| 158 | 0.0.187 |  |  | Add a safe allocation-trigger policy. |
| 159 | 0.0.188 |  |  | Collect an unreachable cyclic object graph. |
| 160 | 0.0.189 |  |  | Add a long-running sanitizer-backed memory stress gate. |
| 161 | 0.0.190 |  |  | Add the modern Array literal `[]`. |
| 162 | 0.0.191 |  |  | Define `{}` as the empty Map literal. |
| 163 | 0.0.192 |  |  | Add non-empty Map literals. |
| 164 | 0.0.193 |  |  | Add non-empty Set literals. |
| 165 | 0.0.194 |  |  | Define `{,}` as the empty Set literal. |
| 166 | 0.0.195 |  |  | Add `Array#shallow_copy`. |
| 167 | 0.0.196 |  |  | Add `Array#shift!`. |
| 168 | 0.0.197 |  |  | Add collection `empty?` and `size`. |
| 169 | 0.0.198 |  |  | Add block-based `any?`. |
| 170 | 0.0.199 |  |  | Add typed Set insertion, uniqueness, and iteration. |
| 171 | 0.0.200 |  |  | Add Map `has?`, indexed getter, and indexed setter. |
| 172 | 0.0.201 |  |  | Add compound Map value assignment. |
| 173 | 0.0.202 |  |  | Add immutable `MapEntry`. |
| 174 | 0.0.203 |  |  | Make `Map#entries` return a fresh mutable snapshot. |
| 175 | 0.0.204 |  |  | Add comparator-block `Array#sort!`. |
| — | 0.0.205 |  |  | Pass executable ladder [P14](#p14-count-values-in-a-collection): count repeated Strings through Array iteration, Map indexing, coalescing, and assignment. |
| — | 0.0.206 |  |  | Move public variadic `print` into the standard library after blocks and collection iteration are available: support the required final positional rest parameter and define behavior equivalent to `def print(*args : Object); args.each do |arg|; __sys_print(arg.to_s); end; end`, where `__sys_print` is a private unary runtime primitive. Remove the temporary Modern compiler expansion while preserving zero-, one-, and multi-argument output exactly. |
| 176 | 0.0.207 |  |  | Define the CLI entry source unit and its runtime scope. |
| 177 | 0.0.208 |  |  | Provide const `arguments` and `program_name`. |
| 178 | 0.0.209 |  |  | Provide const `startup_directory`. |
| 179 | 0.0.210 |  |  | Provide a const startup snapshot of `env`. |
| 180 | 0.0.211 |  |  | Provide `stdin`, `stdout`, and `stderr`. |
| 181 | 0.0.212 |  |  | Convert the CLI entry result into process status. |
| 182 | 0.0.213 |  |  | Add immutable lexical `Path`. |
| 183 | 0.0.214 |  |  | Open a file through `File.open(Path)`. |
| 184 | 0.0.215 |  |  | Close block-scoped files on success and error unwinding. |
| 185 | 0.0.216 |  |  | Add `InputStream#each_chunk`. |
| 186 | 0.0.217 |  |  | Add `OutputStream#write` and `puts`. |
| — | 0.0.218 |  |  | Pass executable ladder [P15](#p15-echo-cli-arguments): iterate application arguments and write each one through `stdout.puts`. |
| 187 | 0.0.219 |  |  | Add `PathError` and `IOError`. |
| 188 | 0.0.220 |  |  | Add `BrokenPipeError < IOError` and silent CLI-boundary handling. |
| 189 | 0.0.221 |  |  | Add dynamic `current_directory`. |
| 190 | 0.0.222 |  |  | Freeze the exact wordfreq help text as a golden result. |
| 191 | 0.0.223 |  |  | Select an external Unicode provider and pin its data version. |
| 192 | 0.0.224 |  |  | Materialize a bounded Unicode adapter through a lower Ring. |
| 193 | 0.0.225 |  |  | Pass byte chunks without first converting them to String. |
| 194 | 0.0.226 |  |  | Add `UTF8.strict_decoder`. |
| 195 | 0.0.227 |  |  | Add the decoder `push!` and `process do` lifecycle. |
| 196 | 0.0.228 |  |  | Raise `UTF8DecodeError` for malformed or incomplete input. |
| 197 | 0.0.229 |  |  | Decode characters split across input chunks. |
| 198 | 0.0.230 |  |  | Add an explicit Unicode-scalar view of String. |
| 199 | 0.0.231 |  |  | Iterate String by extended-grapheme-cluster Character values. |
| 200 | 0.0.232 |  |  | Add `Character#letter?` and `Character#number?`. |
| 201 | 0.0.233 |  |  | Add the default Unicode word segmenter. |
| 202 | 0.0.234 |  |  | Preserve word segmentation across decoded chunk boundaries. |
| 203 | 0.0.235 |  |  | Flush the final word segment correctly. |
| 204 | 0.0.236 |  |  | Add `String#normalized_casefold`. |
| 205 | 0.0.237 |  |  | Add locale-independent `compare_unicode_scalars`. |
| — | 0.0.238 |  |  | Add Dab Modern support to the public site's syntax highlighter, register the `dab` fenced-code language, and render the canonical public program with ```` ```dab ```` instead of ```` ```ruby ````. |
| 206 | 0.0.239 |  |  | Parse the complete recorded `wordfreq.dabm` source. |
| 207 | 0.0.240 |  |  | Pass unit contracts for `CommandLine` and `CommandLineParser`. |
| 208 | 0.0.241 |  |  | Implement all `--top`, `-n`, duplicate, and invalid-value behavior. |
| 209 | 0.0.242 |  |  | Implement the confirmed `-` and `--` source-selection behavior. |
| 210 | 0.0.243 |  |  | Deduplicate selected sources through Set exactly as the recorded program specifies. |
| 211 | 0.0.244 |  |  | Preserve the default top limit through conditional keyword forwarding. |
| 212 | 0.0.245 |  |  | Aggregate standard input and multiple files into one result. |
| 213 | 0.0.246 |  |  | Process every source incrementally through `Counter`. |
| 214 | 0.0.247 |  |  | Count normalized segments through Map and compound assignment. |
| 215 | 0.0.248 |  |  | Sort by descending count and ascending Unicode scalar sequence. |
| 216 | 0.0.249 |  |  | Exit successfully on help without opening input or initializing Unicode. |
| 217 | 0.0.250 |  |  | Implement usage, input, output, and cause-chain error behavior. |
| 218 | 0.0.251 |  |  | Guarantee all-or-nothing result output and silent broken-pipe termination. |
| 219 | 0.0.252 |  |  | Pass large-input, chunk-boundary, invalid-UTF-8, and inherited legacy regression gates. |
| — | 0.0.253 |  |  | Add a simple application bundler that combines a compiled Dab program image with the native VM into one directly runnable executable per supported target, requiring no Dab toolchain or runtime installation and no non-system runtime libraries except application-declared FFI dependencies. |
| 220 | 0.0.254 |  |  | Ship installable wordfreq through the application bundler with one reproducible build-and-run command and the final release gate. |
| 221 | 0.1.0 |  |  | Promote the verified implementation without changing the recorded wordfreq source or its behavior. |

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
