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
| — | 0.0.51 |  |  | Allow an approved member-call result to be nested as an argument of another ordinary call. |
| 41 | 0.0.52 |  |  | Add fixed local bindings with `let`. |
| 42 | 0.0.53 |  |  | Add reassignable local bindings with `var`. |
| 43 | 0.0.54 |  |  | Add colon-form local type annotations. |
| 44 | 0.0.55 |  |  | Diagnose reassignment to a `let` binding. |
| 45 | 0.0.56 |  |  | Support value-returning and bare `return`. |
| — | 0.0.57 |  |  | Add simple Ruby-style String interpolation with `#{...}` for a separately bounded expression and text-conversion subset. |
| — | 0.0.58 |  |  | Constant-fold eligible literal expressions and String interpolation without changing runtime semantics. |
| 46 | 0.0.59 |  |  | Support `if`, `else`, and `end`. |
| 47 | 0.0.60 |  |  | Support `elsif`. |
| 48 | 0.0.61 |  |  | Support `unless`. |
| 49 | 0.0.62 |  |  | Support postfix `if` and `unless`. |
| 50 | 0.0.63 |  |  | Support `while ... end`. |
| 51 | 0.0.64 |  |  | Support `for value in collection`. |
| 52 | 0.0.65 |  |  | Support `break`. |
| 53 | 0.0.66 |  |  | Support `next`. |
| 54 | 0.0.67 |  |  | Evaluate a `case` subject exactly once. |
| 55 | 0.0.68 |  |  | Support literal `when` patterns. |
| 56 | 0.0.69 |  |  | Support comma-separated `when` alternatives. |
| 57 | 0.0.70 |  |  | Add regular-expression literals. |
| 58 | 0.0.71 |  |  | Match regular expressions in `case`. |
| 59 | 0.0.72 |  |  | Give `case` an implicit `else nil`. |
| — | 0.0.73 |  |  | Extend String interpolation to general supported expressions, nesting, and an explicit advanced text-conversion contract. |
| — | 0.0.74 |  |  | Support ordinary double-quoted multiline String literals under an exact newline and indentation contract. |
| 60 | 0.0.75 |  |  | Add dedenting HEREDOC String literals as a separate syntax contract. |
| 61 | 0.0.76 |  |  | Add canonical trailing `do ... end` blocks. |
| 62 | 0.0.77 |  |  | Add block parameters with `do \|value\|`. |
| 63 | 0.0.78 |  |  | Preserve lexical captures in modern blocks. |
| 64 | 0.0.79 |  |  | Define the block yield and call contract. |
| 65 | 0.0.80 |  |  | Parse modern `class ... end`. |
| 66 | 0.0.81 |  |  | Support one nominal superclass. |
| 67 | 0.0.82 |  |  | Dispatch modern instance methods. |
| 68 | 0.0.83 |  |  | Support `self`. |
| 69 | 0.0.84 |  |  | Support class-object methods written as `def self.name`. |
| 70 | 0.0.85 |  |  | Normalize top-level CLI statements into the entry callable. |
| 71 | 0.0.86 |  |  | Verification-only: confirm the callable-name `!` lexical contract established by Original #36 remains active at this integration point; do not add a second suffix syntax. |
| 72 | 0.0.87 |  |  | Make every bang method mutation-capable by language guarantee. |
| 73 | 0.0.88 |  |  | Add `mutable def` for mutation-capable non-bang methods. |
| 74 | 0.0.89 |  |  | Preserve method-mutability metadata in compiled artifacts. |
| 75 | 0.0.90 |  |  | Parse declared fields written as `let @name` or `var @name`. |
| 76 | 0.0.91 |  |  | Add declared-field type contracts. |
| 77 | 0.0.92 |  |  | Add literal field defaults. |
| 78 | 0.0.93 |  |  | Add `public`, `protected`, and `private` member visibility. |
| 79 | 0.0.94 |  |  | Generate public readers, including `name?` for exact Bool fields. |
| 80 | 0.0.95 |  |  | Generate setters for `public writable var` fields. |
| 81 | 0.0.96 |  |  | Parse construction-only `initialize`. |
| 82 | 0.0.97 |  |  | Exclude `initialize` from ordinary method dispatch. |
| 83 | 0.0.98 |  |  | Route normal construction exclusively through `Type.new`. |
| 84 | 0.0.99 |  |  | Synthesize a no-argument initializer when every field has a valid default. |
| 85 | 0.0.100 |  |  | Require every non-nullable field to be initialized on successful construction. |
| 86 | 0.0.101 |  |  | Allow a `let` field to be assigned only once during construction. |
| 87 | 0.0.102 |  |  | Add `autoinitialize`. |
| 88 | 0.0.103 |  |  | Materialize fresh collection defaults for each constructed object. |
| 89 | 0.0.104 |  |  | Let generated initializers accept positional and keyword arguments. |
| 90 | 0.0.105 |  |  | Construct `Counter` correctly from its defaulted `@counts` field. |
| 91 | 0.0.106 |  |  | Make every ordinary parameter addressable by its declared keyword name. |
| 92 | 0.0.107 |  |  | Bind positional arguments left to right. |
| 93 | 0.0.108 |  |  | Bind keyword arguments by name. |
| 94 | 0.0.109 |  |  | Accept keyword arguments in any order. |
| 95 | 0.0.110 |  |  | Reject a positional argument after the first keyword argument. |
| 96 | 0.0.111 |  |  | Diagnose duplicate, missing, and unknown arguments precisely. |
| 97 | 0.0.112 |  |  | Support immutable scalar literal parameter defaults. |
| 98 | 0.0.113 |  |  | Support recursively literal Array, Map, and Set parameter defaults. |
| 99 | 0.0.114 |  |  | Add conditional keyword forwarding with `name?: value`. |
| 100 | 0.0.115 |  |  | Keep explicit `name: nil` distinct from omission through `name?: nil`. |
| 101 | 0.0.116 |  |  | Distinguish dynamic `any` from statically restricted `Object`. |
| 102 | 0.0.117 |  |  | Treat user classes as nominal types. |
| 103 | 0.0.118 |  |  | Parse union contracts written as `A \| B`. |
| 104 | 0.0.119 |  |  | Normalize union contracts. |
| 105 | 0.0.120 |  |  | Define `T?` as `T \| Nil`. |
| 106 | 0.0.121 |  |  | Check statically known call arguments. |
| 107 | 0.0.122 |  |  | Check dynamic call contracts at runtime. |
| 108 | 0.0.123 |  |  | Narrow control flow through `is`. |
| 109 | 0.0.124 |  |  | Add the reserved, non-overridable `nil?` predicate. |
| 110 | 0.0.125 |  |  | Narrow nullable values after `nil?`, including terminating postfix guards. |
| 111 | 0.0.126 |  |  | Parse `const T` reference contracts. |
| 112 | 0.0.127 |  |  | Enforce shallow const receiver access. |
| 113 | 0.0.128 |  |  | Treat ordinary methods as non-mutating by default. |
| 114 | 0.0.129 |  |  | Reject a bang call through a const receiver at compile time. |
| 115 | 0.0.130 |  |  | Raise `MutabilityError` for a dynamically resolved mutable non-bang call through const. |
| 116 | 0.0.131 |  |  | Add `immutable class`. |
| 117 | 0.0.132 |  |  | Make String an immutable class. |
| 118 | 0.0.133 |  |  | Parse applied generic types as `Type[T]`. |
| 119 | 0.0.134 |  |  | Validate generic arity and preserve applied arguments as runtime metadata. |
| 120 | 0.0.135 |  |  | Give invariant applied types distinct identities. |
| 121 | 0.0.136 |  |  | Enforce element contracts for `Array[T]`. |
| 122 | 0.0.137 |  |  | Enforce element contracts for `Set[T]`. |
| 123 | 0.0.138 |  |  | Enforce key and value contracts for `Map[K, V]`. |
| 124 | 0.0.139 |  |  | Add the read projection `out T`. |
| 125 | 0.0.140 |  |  | Support the `const Array[out T]` read-only covariant view. |
| 126 | 0.0.141 |  |  | Implement the target `truthy?` contract. |
| 127 | 0.0.142 |  |  | Implement value-returning short-circuit `&&` and `\|\|`. |
| 128 | 0.0.143 |  |  | Implement nil-only coalescing with `??`. |
| 129 | 0.0.144 |  |  | Evaluate receiver and key exactly once in compound indexed assignment. |
| 130 | 0.0.145 |  |  | Define comparator blocks through the negative, zero, positive contract. |
| 131 | 0.0.146 |  |  | Add the runtime error-handler stack. |
| 132 | 0.0.147 |  |  | Add the `Error` root class with an immutable message. |
| 133 | 0.0.148 |  |  | Add the `raise` opcode and compiler lowering. |
| 134 | 0.0.149 |  |  | Reject statically known non-Error raised values. |
| 135 | 0.0.150 |  |  | Support one `begin` and `rescue` clause. |
| 136 | 0.0.151 |  |  | Match rescued errors through nominal subtyping. |
| 137 | 0.0.152 |  |  | Support union contracts in `rescue`. |
| 138 | 0.0.153 |  |  | Define the implicit rescue-local `error`. |
| 139 | 0.0.154 |  |  | Support an explicit rescue alias such as `rescue io_error : IOError`. |
| 140 | 0.0.155 |  |  | Test multiple rescue clauses in source order. |
| 141 | 0.0.156 |  |  | Add bare `raise` rethrow inside an active rescue. |
| 142 | 0.0.157 |  |  | Record the handled error automatically as a replacement error's cause. |
| 143 | 0.0.158 |  |  | Support `ensure`. |
| 144 | 0.0.159 |  |  | Unwind correctly through nested blocks and ensure clauses. |
| 145 | 0.0.160 |  |  | Standardize uncaught-Error diagnostics and process status. |
| 146 | 0.0.161 |  |  | Introduce one unambiguous traced heap-object header. |
| 147 | 0.0.162 |  |  | Maintain a registry of allocated heap objects. |
| 148 | 0.0.163 |  |  | Trace VM registers as GC roots. |
| 149 | 0.0.164 |  |  | Trace call frames as GC roots. |
| 150 | 0.0.165 |  |  | Trace globals and class fields as GC roots. |
| 151 | 0.0.166 |  |  | Trace Array elements. |
| 152 | 0.0.167 |  |  | Trace Set elements. |
| 153 | 0.0.168 |  |  | Trace Map keys and values. |
| 154 | 0.0.169 |  |  | Trace closures and captured boxes. |
| 155 | 0.0.170 |  |  | Trace Error objects and cause chains. |
| 156 | 0.0.171 |  |  | Implement the GC mark phase. |
| 157 | 0.0.172 |  |  | Implement the GC sweep phase. |
| 158 | 0.0.173 |  |  | Add a safe allocation-trigger policy. |
| 159 | 0.0.174 |  |  | Collect an unreachable cyclic object graph. |
| 160 | 0.0.175 |  |  | Add a long-running sanitizer-backed memory stress gate. |
| 161 | 0.0.176 |  |  | Add the modern Array literal `[]`. |
| 162 | 0.0.177 |  |  | Define `{}` as the empty Map literal. |
| 163 | 0.0.178 |  |  | Add non-empty Map literals. |
| 164 | 0.0.179 |  |  | Add non-empty Set literals. |
| 165 | 0.0.180 |  |  | Define `{,}` as the empty Set literal. |
| 166 | 0.0.181 |  |  | Add `Array#shallow_copy`. |
| 167 | 0.0.182 |  |  | Add `Array#shift!`. |
| 168 | 0.0.183 |  |  | Add collection `empty?` and `size`. |
| 169 | 0.0.184 |  |  | Add block-based `any?`. |
| 170 | 0.0.185 |  |  | Add typed Set insertion, uniqueness, and iteration. |
| 171 | 0.0.186 |  |  | Add Map `has?`, indexed getter, and indexed setter. |
| 172 | 0.0.187 |  |  | Add compound Map value assignment. |
| 173 | 0.0.188 |  |  | Add immutable `MapEntry`. |
| 174 | 0.0.189 |  |  | Make `Map#entries` return a fresh mutable snapshot. |
| 175 | 0.0.190 |  |  | Add comparator-block `Array#sort!`. |
| 176 | 0.0.191 |  |  | Define the CLI entry source unit and its runtime scope. |
| 177 | 0.0.192 |  |  | Provide const `arguments` and `program_name`. |
| 178 | 0.0.193 |  |  | Provide const `startup_directory`. |
| 179 | 0.0.194 |  |  | Provide a const startup snapshot of `env`. |
| 180 | 0.0.195 |  |  | Provide `stdin`, `stdout`, and `stderr`. |
| 181 | 0.0.196 |  |  | Convert the CLI entry result into process status. |
| 182 | 0.0.197 |  |  | Add immutable lexical `Path`. |
| 183 | 0.0.198 |  |  | Open a file through `File.open(Path)`. |
| 184 | 0.0.199 |  |  | Close block-scoped files on success and error unwinding. |
| 185 | 0.0.200 |  |  | Add `InputStream#each_chunk`. |
| 186 | 0.0.201 |  |  | Add `OutputStream#write` and `puts`. |
| 187 | 0.0.202 |  |  | Add `PathError` and `IOError`. |
| 188 | 0.0.203 |  |  | Add `BrokenPipeError < IOError` and silent CLI-boundary handling. |
| 189 | 0.0.204 |  |  | Add dynamic `current_directory`. |
| 190 | 0.0.205 |  |  | Freeze the exact wordfreq help text as a golden result. |
| 191 | 0.0.206 |  |  | Select an external Unicode provider and pin its data version. |
| 192 | 0.0.207 |  |  | Materialize a bounded Unicode adapter through a lower Ring. |
| 193 | 0.0.208 |  |  | Pass byte chunks without first converting them to String. |
| 194 | 0.0.209 |  |  | Add `UTF8.strict_decoder`. |
| 195 | 0.0.210 |  |  | Add the decoder `push!` and `process do` lifecycle. |
| 196 | 0.0.211 |  |  | Raise `UTF8DecodeError` for malformed or incomplete input. |
| 197 | 0.0.212 |  |  | Decode characters split across input chunks. |
| 198 | 0.0.213 |  |  | Add an explicit Unicode-scalar view of String. |
| 199 | 0.0.214 |  |  | Iterate String by extended-grapheme-cluster Character values. |
| 200 | 0.0.215 |  |  | Add `Character#letter?` and `Character#number?`. |
| 201 | 0.0.216 |  |  | Add the default Unicode word segmenter. |
| 202 | 0.0.217 |  |  | Preserve word segmentation across decoded chunk boundaries. |
| 203 | 0.0.218 |  |  | Flush the final word segment correctly. |
| 204 | 0.0.219 |  |  | Add `String#normalized_casefold`. |
| 205 | 0.0.220 |  |  | Add locale-independent `compare_unicode_scalars`. |
| — | 0.0.221 |  |  | Add Dab Modern support to the public site's syntax highlighter, register the `dab` fenced-code language, and render the canonical public program with ```` ```dab ```` instead of ```` ```ruby ````. |
| 206 | 0.0.222 |  |  | Parse the complete recorded `wordfreq.dabm` source. |
| 207 | 0.0.223 |  |  | Pass unit contracts for `CommandLine` and `CommandLineParser`. |
| 208 | 0.0.224 |  |  | Implement all `--top`, `-n`, duplicate, and invalid-value behavior. |
| 209 | 0.0.225 |  |  | Implement the confirmed `-` and `--` source-selection behavior. |
| 210 | 0.0.226 |  |  | Deduplicate selected sources through Set exactly as the recorded program specifies. |
| 211 | 0.0.227 |  |  | Preserve the default top limit through conditional keyword forwarding. |
| 212 | 0.0.228 |  |  | Aggregate standard input and multiple files into one result. |
| 213 | 0.0.229 |  |  | Process every source incrementally through `Counter`. |
| 214 | 0.0.230 |  |  | Count normalized segments through Map and compound assignment. |
| 215 | 0.0.231 |  |  | Sort by descending count and ascending Unicode scalar sequence. |
| 216 | 0.0.232 |  |  | Exit successfully on help without opening input or initializing Unicode. |
| 217 | 0.0.233 |  |  | Implement usage, input, output, and cause-chain error behavior. |
| 218 | 0.0.234 |  |  | Guarantee all-or-nothing result output and silent broken-pipe termination. |
| 219 | 0.0.235 |  |  | Pass large-input, chunk-boundary, invalid-UTF-8, and inherited legacy regression gates. |
| — | 0.0.236 |  |  | Add a simple application bundler that combines a compiled Dab program image with the native VM into one directly runnable executable per supported target, requiring no Dab toolchain or runtime installation and no non-system runtime libraries except application-declared FFI dependencies. |
| 220 | 0.0.237 |  |  | Ship installable wordfreq through the application bundler with one reproducible build-and-run command and the final release gate. |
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
