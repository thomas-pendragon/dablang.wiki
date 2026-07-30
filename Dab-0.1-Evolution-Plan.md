# Dab 0.1 Evolution Plan

**Status:** active rolling implementation plan<br>
**Scenario:** B — incremental modernization of the existing Dab implementation<br>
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
- Legacy compatibility is not a product requirement. Existing legacy behavior
  and tests are retained as implementation scaffolding until they are
  deliberately replaced.

## Version and tracking rules

- `Original #` is the immutable identifier assigned to each item in the
  initial 220-step roadmap. It is never renumbered when work is inserted,
  removed, deferred, or reordered.
- A row inserted outside the initial roadmap uses `—` for `Original #`.
- `Version` records the planned delivery version. It may move before delivery
  when an earlier version is inserted, without changing `Original #`.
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
| 0.0.1 | 0.0.1 | 2026-07-30 | [#12](https://github.com/thomas-pendragon/dablang/pull/12) | Add one authoritative version source and compiler `--version`. |
| 0.0.2 | 0.0.2 | 2026-07-30 | [#13](https://github.com/thomas-pendragon/dablang/pull/13) | Report the same version from the assembler, VM, and remaining shipped tools. |
| — | 0.0.3 |  |  | Build and test Dab on GitHub-hosted Windows and macOS runners in CI. |
| 0.0.3 | 0.0.4 |  |  | Add an automatically checked supported-toolchain preflight. |
| 0.0.4 | 0.0.5 |  |  | Provide one command that runs the complete inherited gate. |
| 0.0.5 | 0.0.6 |  |  | Run the real Ruby RSpec suite in the gate and remove the misleading `rake spec` meaning. |
| 0.0.6 | 0.0.7 |  |  | Fix the active `readbin_spec` failure. |
| 0.0.7 | 0.0.8 |  |  | Make the test harness enforce declared timeouts. |
| 0.0.8 | 0.0.9 |  |  | Detect unintended generated-documentation churn during validation. |
| 0.0.9 | 0.0.10 |  |  | Record active, pending, and disabled test suites in a machine-checkable manifest. |
| 0.0.10 | 0.0.11 |  |  | Establish a reproducible legacy source-to-VM smoke test. |
| 0.0.11 | 0.0.12 |  |  | Add a dedicated AddressSanitizer build. |
| 0.0.12 | 0.0.13 |  |  | Add a dedicated UndefinedBehaviorSanitizer build. |
| 0.0.13 | 0.0.14 |  |  | Fix the known dangling-pointer runtime path. |
| 0.0.14 | 0.0.15 |  |  | Add a regression contract for correct multilevel Ring snapshot writing. |
| 0.0.15 | 0.0.16 |  |  | Validate the bytecode header and section table before loading. |
| 0.0.16 | 0.0.17 |  |  | Validate section ranges, lengths, and arithmetic overflow. |
| 0.0.17 | 0.0.18 |  |  | Reject unknown opcodes deterministically. |
| 0.0.18 | 0.0.19 |  |  | Reject malformed String and symbol data deterministically. |
| 0.0.19 | 0.0.20 |  |  | Mark FFI explicitly as an unsafe trusted-local capability. |
| 0.0.20 | 0.0.21 |  |  | Establish a combined sanitizer gate for supported trusted artifacts. |
| 0.0.21 | 0.0.22 |  |  | Add an explicit syntax-profile model to the parser API. |
| 0.0.22 | 0.0.23 |  |  | Add the explicit `--syntax=legacy` override. |
| 0.0.23 | 0.0.24 |  |  | Make `.dab` select legacy syntax automatically. |
| 0.0.24 | 0.0.25 |  |  | Make `.dabm` select modern syntax automatically. |
| 0.0.25 | 0.0.26 |  |  | Select syntax per source unit rather than through global compiler state. |
| 0.0.26 | 0.0.27 |  |  | Share scanner and source-location infrastructure between syntax parsers. |
| 0.0.27 | 0.0.28 |  |  | Add the modern-source fixture format. |
| 0.0.28 | 0.0.29 |  |  | Add exact diagnostic fixtures for modern syntax. |
| 0.0.29 | 0.0.30 |  |  | Compile a modern application against the compiled legacy standard-library Ring. |
| 0.0.30 | 0.0.31 |  |  | Compile and run a minimal modern `def main ... end` program. |
| 0.0.31 | 0.0.32 |  |  | Treat a newline as a modern statement separator. |
| 0.0.32 | 0.0.33 |  |  | Retain the semicolon as an optional modern statement separator. |
| 0.0.33 | 0.0.34 |  |  | Support modern `#` and `//` comments. |
| 0.0.34 | 0.0.35 |  |  | Support modern `nil`, Bool, and numeric literals. |
| 0.0.35 | 0.0.36 |  |  | Support modern String literals and interpolation. |
| 0.0.36 | 0.0.37 |  |  | Allow callable identifiers ending in `?` or `!`. |
| 0.0.37 | 0.0.38 |  |  | Parse modern `def ... end`. |
| 0.0.38 | 0.0.39 |  |  | Parse `name : Type` parameters and optional return contracts. |
| 0.0.39 | 0.0.40 |  |  | Support ordinary parenthesized calls in modern syntax. |
| 0.0.40 | 0.0.41 |  |  | Support dot calls and argumentless property-style calls. |
| 0.0.41 | 0.0.42 |  |  | Add fixed local bindings with `let`. |
| 0.0.42 | 0.0.43 |  |  | Add reassignable local bindings with `var`. |
| 0.0.43 | 0.0.44 |  |  | Add colon-form local type annotations. |
| 0.0.44 | 0.0.45 |  |  | Diagnose reassignment to a `let` binding. |
| 0.0.45 | 0.0.46 |  |  | Support value-returning and bare `return`. |
| 0.0.46 | 0.0.47 |  |  | Support `if`, `else`, and `end`. |
| 0.0.47 | 0.0.48 |  |  | Support `elsif`. |
| 0.0.48 | 0.0.49 |  |  | Support `unless`. |
| 0.0.49 | 0.0.50 |  |  | Support postfix `if` and `unless`. |
| 0.0.50 | 0.0.51 |  |  | Support `while ... end`. |
| 0.0.51 | 0.0.52 |  |  | Support `for value in collection`. |
| 0.0.52 | 0.0.53 |  |  | Support `break`. |
| 0.0.53 | 0.0.54 |  |  | Support `next`. |
| 0.0.54 | 0.0.55 |  |  | Evaluate a `case` subject exactly once. |
| 0.0.55 | 0.0.56 |  |  | Support literal `when` patterns. |
| 0.0.56 | 0.0.57 |  |  | Support comma-separated `when` alternatives. |
| 0.0.57 | 0.0.58 |  |  | Add regular-expression literals. |
| 0.0.58 | 0.0.59 |  |  | Match regular expressions in `case`. |
| 0.0.59 | 0.0.60 |  |  | Give `case` an implicit `else nil`. |
| 0.0.60 | 0.0.61 |  |  | Add interpolated, dedenting heredocs. |
| 0.0.61 | 0.0.62 |  |  | Add canonical trailing `do ... end` blocks. |
| 0.0.62 | 0.0.63 |  |  | Add block parameters with `do \|value\|`. |
| 0.0.63 | 0.0.64 |  |  | Preserve lexical captures in modern blocks. |
| 0.0.64 | 0.0.65 |  |  | Define the block yield and call contract. |
| 0.0.65 | 0.0.66 |  |  | Parse modern `class ... end`. |
| 0.0.66 | 0.0.67 |  |  | Support one nominal superclass. |
| 0.0.67 | 0.0.68 |  |  | Dispatch modern instance methods. |
| 0.0.68 | 0.0.69 |  |  | Support `self`. |
| 0.0.69 | 0.0.70 |  |  | Support class-object methods written as `def self.name`. |
| 0.0.70 | 0.0.71 |  |  | Normalize top-level CLI statements into the entry callable. |
| 0.0.71 | 0.0.72 |  |  | Treat `!` as part of a callable name. |
| 0.0.72 | 0.0.73 |  |  | Make every bang method mutation-capable by language guarantee. |
| 0.0.73 | 0.0.74 |  |  | Add `mutable def` for mutation-capable non-bang methods. |
| 0.0.74 | 0.0.75 |  |  | Preserve method-mutability metadata in compiled artifacts. |
| 0.0.75 | 0.0.76 |  |  | Parse declared fields written as `let @name` or `var @name`. |
| 0.0.76 | 0.0.77 |  |  | Add declared-field type contracts. |
| 0.0.77 | 0.0.78 |  |  | Add literal field defaults. |
| 0.0.78 | 0.0.79 |  |  | Add `public`, `protected`, and `private` member visibility. |
| 0.0.79 | 0.0.80 |  |  | Generate public readers, including `name?` for exact Bool fields. |
| 0.0.80 | 0.0.81 |  |  | Generate setters for `public writable var` fields. |
| 0.0.81 | 0.0.82 |  |  | Parse construction-only `initialize`. |
| 0.0.82 | 0.0.83 |  |  | Exclude `initialize` from ordinary method dispatch. |
| 0.0.83 | 0.0.84 |  |  | Route normal construction exclusively through `Type.new`. |
| 0.0.84 | 0.0.85 |  |  | Synthesize a no-argument initializer when every field has a valid default. |
| 0.0.85 | 0.0.86 |  |  | Require every non-nullable field to be initialized on successful construction. |
| 0.0.86 | 0.0.87 |  |  | Allow a `let` field to be assigned only once during construction. |
| 0.0.87 | 0.0.88 |  |  | Add `autoinitialize`. |
| 0.0.88 | 0.0.89 |  |  | Materialize fresh collection defaults for each constructed object. |
| 0.0.89 | 0.0.90 |  |  | Let generated initializers accept positional and keyword arguments. |
| 0.0.90 | 0.0.91 |  |  | Construct `Counter` correctly from its defaulted `@counts` field. |
| 0.0.91 | 0.0.92 |  |  | Make every ordinary parameter addressable by its declared keyword name. |
| 0.0.92 | 0.0.93 |  |  | Bind positional arguments left to right. |
| 0.0.93 | 0.0.94 |  |  | Bind keyword arguments by name. |
| 0.0.94 | 0.0.95 |  |  | Accept keyword arguments in any order. |
| 0.0.95 | 0.0.96 |  |  | Reject a positional argument after the first keyword argument. |
| 0.0.96 | 0.0.97 |  |  | Diagnose duplicate, missing, and unknown arguments precisely. |
| 0.0.97 | 0.0.98 |  |  | Support immutable scalar literal parameter defaults. |
| 0.0.98 | 0.0.99 |  |  | Support recursively literal Array, Map, and Set parameter defaults. |
| 0.0.99 | 0.0.100 |  |  | Add conditional keyword forwarding with `name?: value`. |
| 0.0.100 | 0.0.101 |  |  | Keep explicit `name: nil` distinct from omission through `name?: nil`. |
| 0.0.101 | 0.0.102 |  |  | Distinguish dynamic `any` from statically restricted `Object`. |
| 0.0.102 | 0.0.103 |  |  | Treat user classes as nominal types. |
| 0.0.103 | 0.0.104 |  |  | Parse union contracts written as `A \| B`. |
| 0.0.104 | 0.0.105 |  |  | Normalize union contracts. |
| 0.0.105 | 0.0.106 |  |  | Define `T?` as `T \| Nil`. |
| 0.0.106 | 0.0.107 |  |  | Check statically known call arguments. |
| 0.0.107 | 0.0.108 |  |  | Check dynamic call contracts at runtime. |
| 0.0.108 | 0.0.109 |  |  | Narrow control flow through `is`. |
| 0.0.109 | 0.0.110 |  |  | Add the reserved, non-overridable `nil?` predicate. |
| 0.0.110 | 0.0.111 |  |  | Narrow nullable values after `nil?`, including terminating postfix guards. |
| 0.0.111 | 0.0.112 |  |  | Parse `const T` reference contracts. |
| 0.0.112 | 0.0.113 |  |  | Enforce shallow const receiver access. |
| 0.0.113 | 0.0.114 |  |  | Treat ordinary methods as non-mutating by default. |
| 0.0.114 | 0.0.115 |  |  | Reject a bang call through a const receiver at compile time. |
| 0.0.115 | 0.0.116 |  |  | Raise `MutabilityError` for a dynamically resolved mutable non-bang call through const. |
| 0.0.116 | 0.0.117 |  |  | Add `immutable class`. |
| 0.0.117 | 0.0.118 |  |  | Make String an immutable class. |
| 0.0.118 | 0.0.119 |  |  | Parse applied generic types as `Type[T]`. |
| 0.0.119 | 0.0.120 |  |  | Validate generic arity and preserve applied arguments as runtime metadata. |
| 0.0.120 | 0.0.121 |  |  | Give invariant applied types distinct identities. |
| 0.0.121 | 0.0.122 |  |  | Enforce element contracts for `Array[T]`. |
| 0.0.122 | 0.0.123 |  |  | Enforce element contracts for `Set[T]`. |
| 0.0.123 | 0.0.124 |  |  | Enforce key and value contracts for `Map[K, V]`. |
| 0.0.124 | 0.0.125 |  |  | Add the read projection `out T`. |
| 0.0.125 | 0.0.126 |  |  | Support the `const Array[out T]` read-only covariant view. |
| 0.0.126 | 0.0.127 |  |  | Implement the target `truthy?` contract. |
| 0.0.127 | 0.0.128 |  |  | Implement value-returning short-circuit `&&` and `\|\|`. |
| 0.0.128 | 0.0.129 |  |  | Implement nil-only coalescing with `??`. |
| 0.0.129 | 0.0.130 |  |  | Evaluate receiver and key exactly once in compound indexed assignment. |
| 0.0.130 | 0.0.131 |  |  | Define comparator blocks through the negative, zero, positive contract. |
| 0.0.131 | 0.0.132 |  |  | Add the runtime error-handler stack. |
| 0.0.132 | 0.0.133 |  |  | Add the `Error` root class with an immutable message. |
| 0.0.133 | 0.0.134 |  |  | Add the `raise` opcode and compiler lowering. |
| 0.0.134 | 0.0.135 |  |  | Reject statically known non-Error raised values. |
| 0.0.135 | 0.0.136 |  |  | Support one `begin` and `rescue` clause. |
| 0.0.136 | 0.0.137 |  |  | Match rescued errors through nominal subtyping. |
| 0.0.137 | 0.0.138 |  |  | Support union contracts in `rescue`. |
| 0.0.138 | 0.0.139 |  |  | Define the implicit rescue-local `error`. |
| 0.0.139 | 0.0.140 |  |  | Support an explicit rescue alias such as `rescue io_error : IOError`. |
| 0.0.140 | 0.0.141 |  |  | Test multiple rescue clauses in source order. |
| 0.0.141 | 0.0.142 |  |  | Add bare `raise` rethrow inside an active rescue. |
| 0.0.142 | 0.0.143 |  |  | Record the handled error automatically as a replacement error's cause. |
| 0.0.143 | 0.0.144 |  |  | Support `ensure`. |
| 0.0.144 | 0.0.145 |  |  | Unwind correctly through nested blocks and ensure clauses. |
| 0.0.145 | 0.0.146 |  |  | Standardize uncaught-Error diagnostics and process status. |
| 0.0.146 | 0.0.147 |  |  | Introduce one unambiguous traced heap-object header. |
| 0.0.147 | 0.0.148 |  |  | Maintain a registry of allocated heap objects. |
| 0.0.148 | 0.0.149 |  |  | Trace VM registers as GC roots. |
| 0.0.149 | 0.0.150 |  |  | Trace call frames as GC roots. |
| 0.0.150 | 0.0.151 |  |  | Trace globals and class fields as GC roots. |
| 0.0.151 | 0.0.152 |  |  | Trace Array elements. |
| 0.0.152 | 0.0.153 |  |  | Trace Set elements. |
| 0.0.153 | 0.0.154 |  |  | Trace Map keys and values. |
| 0.0.154 | 0.0.155 |  |  | Trace closures and captured boxes. |
| 0.0.155 | 0.0.156 |  |  | Trace Error objects and cause chains. |
| 0.0.156 | 0.0.157 |  |  | Implement the GC mark phase. |
| 0.0.157 | 0.0.158 |  |  | Implement the GC sweep phase. |
| 0.0.158 | 0.0.159 |  |  | Add a safe allocation-trigger policy. |
| 0.0.159 | 0.0.160 |  |  | Collect an unreachable cyclic object graph. |
| 0.0.160 | 0.0.161 |  |  | Add a long-running sanitizer-backed memory stress gate. |
| 0.0.161 | 0.0.162 |  |  | Add the modern Array literal `[]`. |
| 0.0.162 | 0.0.163 |  |  | Define `{}` as the empty Map literal. |
| 0.0.163 | 0.0.164 |  |  | Add non-empty Map literals. |
| 0.0.164 | 0.0.165 |  |  | Add non-empty Set literals. |
| 0.0.165 | 0.0.166 |  |  | Define `{,}` as the empty Set literal. |
| 0.0.166 | 0.0.167 |  |  | Add `Array#shallow_copy`. |
| 0.0.167 | 0.0.168 |  |  | Add `Array#shift!`. |
| 0.0.168 | 0.0.169 |  |  | Add collection `empty?` and `size`. |
| 0.0.169 | 0.0.170 |  |  | Add block-based `any?`. |
| 0.0.170 | 0.0.171 |  |  | Add typed Set insertion, uniqueness, and iteration. |
| 0.0.171 | 0.0.172 |  |  | Add Map `has?`, indexed getter, and indexed setter. |
| 0.0.172 | 0.0.173 |  |  | Add compound Map value assignment. |
| 0.0.173 | 0.0.174 |  |  | Add immutable `MapEntry`. |
| 0.0.174 | 0.0.175 |  |  | Make `Map#entries` return a fresh mutable snapshot. |
| 0.0.175 | 0.0.176 |  |  | Add comparator-block `Array#sort!`. |
| 0.0.176 | 0.0.177 |  |  | Define the CLI entry source unit and its runtime scope. |
| 0.0.177 | 0.0.178 |  |  | Provide const `arguments` and `program_name`. |
| 0.0.178 | 0.0.179 |  |  | Provide const `startup_directory`. |
| 0.0.179 | 0.0.180 |  |  | Provide a const startup snapshot of `env`. |
| 0.0.180 | 0.0.181 |  |  | Provide `stdin`, `stdout`, and `stderr`. |
| 0.0.181 | 0.0.182 |  |  | Convert the CLI entry result into process status. |
| 0.0.182 | 0.0.183 |  |  | Add immutable lexical `Path`. |
| 0.0.183 | 0.0.184 |  |  | Open a file through `File.open(Path)`. |
| 0.0.184 | 0.0.185 |  |  | Close block-scoped files on success and error unwinding. |
| 0.0.185 | 0.0.186 |  |  | Add `InputStream#each_chunk`. |
| 0.0.186 | 0.0.187 |  |  | Add `OutputStream#write` and `puts`. |
| 0.0.187 | 0.0.188 |  |  | Add `PathError` and `IOError`. |
| 0.0.188 | 0.0.189 |  |  | Add `BrokenPipeError < IOError` and silent CLI-boundary handling. |
| 0.0.189 | 0.0.190 |  |  | Add dynamic `current_directory`. |
| 0.0.190 | 0.0.191 |  |  | Freeze the exact wordfreq help text as a golden result. |
| 0.0.191 | 0.0.192 |  |  | Select an external Unicode provider and pin its data version. |
| 0.0.192 | 0.0.193 |  |  | Materialize a bounded Unicode adapter through a lower Ring. |
| 0.0.193 | 0.0.194 |  |  | Pass byte chunks without first converting them to String. |
| 0.0.194 | 0.0.195 |  |  | Add `UTF8.strict_decoder`. |
| 0.0.195 | 0.0.196 |  |  | Add the decoder `push!` and `process do` lifecycle. |
| 0.0.196 | 0.0.197 |  |  | Raise `UTF8DecodeError` for malformed or incomplete input. |
| 0.0.197 | 0.0.198 |  |  | Decode characters split across input chunks. |
| 0.0.198 | 0.0.199 |  |  | Add an explicit Unicode-scalar view of String. |
| 0.0.199 | 0.0.200 |  |  | Iterate String by extended-grapheme-cluster Character values. |
| 0.0.200 | 0.0.201 |  |  | Add `Character#letter?` and `Character#number?`. |
| 0.0.201 | 0.0.202 |  |  | Add the default Unicode word segmenter. |
| 0.0.202 | 0.0.203 |  |  | Preserve word segmentation across decoded chunk boundaries. |
| 0.0.203 | 0.0.204 |  |  | Flush the final word segment correctly. |
| 0.0.204 | 0.0.205 |  |  | Add `String#normalized_casefold`. |
| 0.0.205 | 0.0.206 |  |  | Add locale-independent `compare_unicode_scalars`. |
| 0.0.206 | 0.0.207 |  |  | Parse the complete recorded `wordfreq.dabm` source. |
| 0.0.207 | 0.0.208 |  |  | Pass unit contracts for `CommandLine` and `CommandLineParser`. |
| 0.0.208 | 0.0.209 |  |  | Implement all `--top`, `-n`, duplicate, and invalid-value behavior. |
| 0.0.209 | 0.0.210 |  |  | Implement the confirmed `-` and `--` source-selection behavior. |
| 0.0.210 | 0.0.211 |  |  | Deduplicate selected sources through Set exactly as the recorded program specifies. |
| 0.0.211 | 0.0.212 |  |  | Preserve the default top limit through conditional keyword forwarding. |
| 0.0.212 | 0.0.213 |  |  | Aggregate standard input and multiple files into one result. |
| 0.0.213 | 0.0.214 |  |  | Process every source incrementally through `Counter`. |
| 0.0.214 | 0.0.215 |  |  | Count normalized segments through Map and compound assignment. |
| 0.0.215 | 0.0.216 |  |  | Sort by descending count and ascending Unicode scalar sequence. |
| 0.0.216 | 0.0.217 |  |  | Exit successfully on help without opening input or initializing Unicode. |
| 0.0.217 | 0.0.218 |  |  | Implement usage, input, output, and cause-chain error behavior. |
| 0.0.218 | 0.0.219 |  |  | Guarantee all-or-nothing result output and silent broken-pipe termination. |
| 0.0.219 | 0.0.220 |  |  | Pass large-input, chunk-boundary, invalid-UTF-8, and inherited legacy regression gates. |
| 0.0.220 | 0.0.221 |  |  | Ship installable wordfreq with one reproducible build-and-run command and the final release gate. |
| 0.1.0 | 0.1.0 |  |  | Promote the verified implementation without changing the recorded wordfreq source or its behavior. |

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
