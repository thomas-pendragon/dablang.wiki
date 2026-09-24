# Dab 0.x Language Design Decisions

**Status:** owner-confirmed long-term `0.x` design baseline<br>
**Scenario:** B — incremental modernization of the existing Dab implementation<br>
**Recorded:** 2026-07-29<br>
**Compatibility posture:** Dab 0.x may make unrestricted breaking changes because
there is no real Dab software whose source compatibility must be preserved.

This page records the long-term target language decisions made in the Scenario
B MASTER THREAD. It is normative for subsequent design work, but it does
**not** claim that the current compiler or VM implements these semantics, and
not every decision on this page is a prerequisite for Dab `0.1.0`.
Implementation changes still require focused specifications, tests, and the
safety gates in the [Scenario B work log](Scenario-B-Modernization).

Dab `0.1.0` now has a narrower executable finish line: the provisional
`wordfreq.dabm` program must compile without source changes and pass its
complete behavioral contract. Its incremental implementation sequence is
tracked in the [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan).

## Design completeness

This is a working baseline, not a closed Dab 0.x specification. Text stated as
a decision in the numbered sections is normative; text explicitly labeled
`parked`, `proposed`, `open`, or `deferred` is not yet approved semantics.

The principal unresolved 0.1 surfaces are:

- the structural Ring transformation API, cross-stage value format,
  reproducibility contract, and application startup;
- the proposed `initialize` / `setup` construction split and the proposed
  declared-`@` / dynamic-`$` field split;
- applied-generic identity, metatypes, protocol-default conflicts, equality and
  hashing laws, and several callable and operator dispatch boundaries;
- native-memory safety, resource protocols, concurrency, runtime reflection,
  and the public runtime-error taxonomy;
- pure compile-time functions and the concrete numeric, string, collection,
  and minimum-standard-library contracts.

Whole-VM ARC, nominal result wrappers, additional syntax frontends, runtime
loading, and live-image upgrades remain explicitly beyond Dab 0.1. The
complete question register at the end of this page is authoritative; this
summary exists only to prevent readers from mistaking the current baseline for
a finished specification.

## 1. Canonical syntax and frontends

- Dab's canonical modern syntax is Ruby-esque.
- Through Dab `0.1.0`, `.dabm` selects the canonical modern syntax and `.dab`
  continues to select the legacy syntax. Both parsers feed the same semantic
  compiler pipeline, bytecode format, VM, and standard-library image. A later,
  separately reviewed migration will restore `.dab` as the canonical modern
  extension and retire or relocate the legacy syntax.
- Multiple frontends over shared semantics and runtime remain an architectural
  goal. A brace-based frontend may coexist with canonical Dab, but it is not
  the default syntax.
- Calls with ordinary arguments require parentheses. A canonical trailing
  `do ... end` closure is the one explicit exception: it is the final callable
  argument but remains outside the parentheses.
- Both `response.length` and `response.length()` call the same zero-argument
  method. The canonical formatter omits parentheses for zero-argument method
  calls. It preserves `()` when invoking a lexical callable value because bare
  `run` denotes that value while `run()` calls it.
- Parentheses around conditions are optional. During migration, the canonical
  formatter may preserve existing condition parentheses.
- Semicolons are optional. During migration, the canonical formatter may
  preserve existing semicolons.
- Canonical multiline text uses dedenting heredocs written as
  `<<~IDENTIFIER`.
- Native function declarations use bodyless `extern def`.
- Declaration annotations use `[name]` or `[name(arguments)]`.
- Class-object methods use `def self.name`.

### Incremental basic-String contract for Dab 0.0.41

The owner-approved first Modern String step is intentionally smaller than the
long-term String design. It accepts only single-line, double-quoted source text
that is valid UTF-8 and contains no NUL byte. The only recognized escapes are
`\"`, `\n`, and `\r`; every other backslash sequence is rejected. A literal LF
or CR inside the delimiters is rejected even though `\n` and `\r` may produce
those characters in the decoded value. The `#{` marker is reserved and rejected
rather than treated as literal text, so later Ruby-style interpolation can be
added without changing the meaning of an already accepted source. Legacy String
syntax and byte behavior remain unchanged.

Separate evolution-plan rows own broader invalid-literal diagnostics, complex
escape codes, simple `#{...}` interpolation, constant folding, advanced
interpolation, ordinary multiline Strings, and HEREDOC syntax. None of those
features is implied by accepting a basic String in Dab 0.0.41.

### Incremental complex-escape contract for Dab 0.0.43

The owner-approved closed Modern String escape set retains `\"`, `\n`, and
`\r` and adds `\\`, `\t`, `\b`, `\f`, `\v`, `\a`, `\e`, and the exact
`\#{` spelling for a literal interpolation opener. `\#` is not a generic
escape. Unescaped `#{` remains reserved and rejected until the separate
interpolation row.

Two Unicode scalar spellings are accepted: lowercase `\u` followed by exactly
four ASCII hexadecimal digits, and lowercase `\u{` followed by exactly one
scalar written with one through six ASCII hexadecimal digits and a closing
brace. Hex digits are case-insensitive and leading zeros are allowed. Signs,
prefixes, underscores, whitespace, and multiple code points are rejected.
Fixed-width `\uHHHH` consumes exactly four digits, so a fifth hexadecimal
character is ordinary following String text. The decoded value is canonical
UTF-8 in the range U+0001 through U+10FFFF excluding surrogate code points
U+D800 through U+DFFF. Unicode noncharacters remain accepted because current
raw valid UTF-8 already accepts them. U+0000 is rejected through every source
spelling.

Hexadecimal byte escapes, octal escapes, `\s`, Ruby control/meta escapes,
unknown-escape leniency, multiple braced scalars, and backslash line
continuation are not part of this contract. The existing single-line,
valid-UTF-8, no-NUL source/value boundary remains unchanged. Interpolation,
multiline Strings, HEREDOC, bytecode, VM, runtime, FFI, and Ring behavior remain
separate work.

Modern canonical rendering uses the named spellings above for quote,
backslash, LF, CR, TAB, BS, FF, VT, BEL, ESC, and a literal interpolation
opener. Other C0 controls and U+007F through U+009F use the shortest uppercase
braced Unicode spelling; other scalars are emitted as literal UTF-8. Alternate
accepted spellings normalize by decoded value. This encoder is selected
explicitly for a Modern syntax target. Existing formatter/decompiler defaults
and all Legacy source, formatting, assembly, and byte behavior remain
byte-for-byte unchanged. An existing decompiler may emit Modern canonical
source only through a separately explicit target option; this row does not
change its default. Representation-distinct constants are permitted only when
needed to preserve Legacy textual assembly while safely emitting a
Modern-origin backslash-bearing value; runtime values remain equal. The
implementation must not globally reinterpret W_STRING and must retain the
existing CONSTANT_STRING/LOAD_STRING behavior.

The unknown-escape fixture and diagnostic may change to:

`invalid Modern String literal escape "<escape>"; escape is not in the Dab 0.0.43 closed set`

Structured escape failures begin at the leading backslash byte. Their token
span covers the maximal unambiguous malformed escape through the first
offending byte, delimiter, or EOF. The approved diagnostics are:

- fixed Unicode malformed, truncated, or invalid digit:
  `invalid Modern Unicode escape: expected exactly 4 hexadecimal digits after "\u"`;
- braced Unicode empty, unclosed, invalid, whitespace-separated, multiple, or
  overlong form:
  `invalid Modern Unicode escape: expected exactly one code point written as 1..6 hexadecimal digits inside "\u{...}"`;
- surrogate scalar:
  `invalid Modern Unicode escape: U+D800 is not a Unicode scalar value`, with
  the actual uppercase padded value substituted;
- value above the Unicode range:
  `invalid Modern Unicode escape: U+110000 is outside Unicode range`, with the
  actual uppercase value substituted;
- NUL through `\0`, `\u0000`, or `\u{0}`:
  `invalid Modern String literal: escape decodes to NUL, which is not allowed`;
- `\x` prefix:
  `invalid Modern String literal: hexadecimal byte escapes are not supported`;
- octal prefix:
  `invalid Modern String literal: octal escapes are not supported`;
- backslash before LF, CR, or CRLF:
  `invalid Modern String literal: backslash line continuation is not allowed`.

Existing raw LF/CR/NUL, invalid UTF-8, trailing escape, unterminated String,
and unescaped interpolation-marker diagnostics remain unchanged.

### Incremental recognized-main diagnostic contract

The owner approved the bounded recognized-shell alternative for improving
Modern diagnostics after Dab 0.0.43. This decision changes only rejection
diagnostics for states that prove the source is an invalid form of the already
implemented fixed single-`main` shell. It does not accept new syntax and does
not classify deferred syntax as permanently invalid.

The exact diagnostic messages are:

1. `invalid Modern main declaration: expected one ASCII space after "def"`
2. `invalid Modern main declaration: expected "main" after "def "`
3. `invalid Modern main declaration: expected a separator (LF, semicolon, or line comment) after "main"`
4. `invalid Modern main body: expected a separator (LF, semicolon, or line comment) after literal`
5. `unterminated Modern main declaration: expected closing "end" before end of file`
6. `invalid Modern main declaration: expected a separator (LF, semicolon, or line comment) after closing "end"`
7. `unexpected Modern "end": no open main declaration`
8. `invalid Modern separator: CR and CRLF are not supported; use LF`

A missing token at EOF uses a zero-width half-open span at the exact EOF after
all consumed separators and comments. A present offending token uses its full
existing scanner span, while public stderr continues to print only the start
location. CRLF in a structural separator slot spans both bytes and lone CR
spans one. The first unmet production owns the error: EOF after a literal uses
message 4, EOF after a completed closing `end` uses message 6, and leading or
extra `end` uses message 7.

Every new case retains one diagnostic, status 2, empty stdout, transactional
failure before Ring loading or partial output, and existing byte-coordinate
rules. Accepted Modern programs, assembly, bytecode, runtime behavior, every
Legacy byte, and all existing M4/M5 contextual literal diagnostics remain
unchanged.

The generic unsupported-Modern fallback remains required for genuinely
deferred or ambiguous syntax, including other function names, parameters,
return annotations, identifiers, calls, bindings, `return`, control flow,
types, signs and operators, additional declarations, top-level or trailing
forms, interpolation, multiline Strings, HEREDOC, and later roadmap rows.
Incomplete text indistinguishable from future identifier or expression grammar
also remains generic. No parser recovery or multiple-diagnostic behavior is
defined by this contract.

### Incremental callable-suffix lexical contract for Dab 0.0.45

The owner selected the bounded contextual-token alternative for OR-036.
This row establishes lexical infrastructure for callable names ending in `?`
or `!`; it does not activate general Modern declarations, calls, or selectors,
and therefore accepts no new complete Modern program by itself.

The base identifier remains ASCII
`[A-Za-z_][A-Za-z0-9_]*`. Outside Strings and comments, `?` is one dedicated
`question_mark` token and `!` is one dedicated `bang` token, each retaining its
exact one-byte half-open source span. A callable-name parser helper may compose
one base identifier with zero or one immediately adjacent suffix token only in
a callable-name or selector grammar slot. The composed value retains its exact
source spelling, composite span from the base start through the suffix end, and
the separate base and suffix source parts.

Whitespace prevents composition. Standalone `?` or `!`, repeated or mixed
suffixes such as `foo??`, `foo!!`, `foo?!`, and `foo!?`, and forms such as
`foo?=`, `foo!bar`, `Type?`, `as?`, `value?.x`, `top?:`, unary `!`, and `!=`
are not made callable identifiers by this row. Reserved words are not ordinary
callable-name bases. Strings and comments remain opaque, and existing comment,
String, escape, interpolation-reservation, separator, and source-location
contracts remain unchanged.

The current fixed-main parser continues to reject every deferred declaration,
call, selector, operator, type, and expression form with its existing exact
status, stdout, stderr, location, and transactionality. Internal suffix token
kinds do not authorize a new public diagnostic. Later roadmap rows may compose
the suffix only when they activate their own grammar slots: general function
declarations, direct calls, and selectors remain separately owned.

This decision is lexical only. A terminal `?` does not guarantee a Bool return,
and a terminal `!` does not guarantee mutation, special dispatch, metadata, or
const restrictions. Legacy parsing, including its broad terminal-`?` behavior,
standalone `!` operator forms, symbols, formatting, assembly, bytecode, and VM
dispatch, remains byte-for-byte unchanged and is not a template for broader
Modern identifiers.

Immutable OR-071 remains in the evolution plan as a verification-only
integration row: it confirms the `!` callable-name lexical contract established
by OR-036 is still active and adds no second suffix syntax. OR-072
continues to own any future bang/mutation semantic guarantee. Neither original
number is deleted or renumbered.

### Incremental Modern function-declaration contract for Dab 0.0.46

The owner selected R37 Option A. A Modern source document may contain zero or
more distinct no-argument top-level function declarations:

```text
document := separator* declaration* EOF
declaration := "def" ASCII_SPACE callable_name header_separator body "end" closing_separator
callable_name := identifier [adjacent "?" | adjacent "!"]
body := separator* (existing_literal literal_separator separator*)*
separator/header_separator/literal_separator/closing_separator := LF | semicolon | line_comment
```

The base identifier and optional adjacent suffix use the Dab 0.0.45 callable
suffix contract. Every declaration, including the last, requires a separator
after `end`. Space, TAB, CR, and CRLF are not separators. Only tokens currently
reserved by the checked-in scanner (`def`, `end`, `nil`, `true`, and `false`)
are excluded as callable bases; this row does not reserve a speculative future
keyword list.

Multiple distinct names are accepted. `main` remains the existing default
entry name; `main?` and `main!` are ordinary non-entry names. Parameters,
parentheses, return contracts, calls, statements, bindings, control flow,
types, operators, nested declarations, and top-level values remain deferred
and retain the generic unsupported-Modern fallback at the first deferred
token.

The parser must complete the document and preflight all declaration names
before adding any function to the unit. A same-document duplicate or a
collision with a builtin or loaded lower-Ring function fails transactionally
with the existing generic fallback attributed to the full second or colliding
composite callable-name span. This row defines no overloading, replacement,
duplicate resolution, or forward-reference/call semantics. Legacy's silent
duplicate-function acceptance is explicitly not a Modern precedent.

The former fixed-`main` structural diagnostics migrate uniformly to function
wording:

1. `invalid Modern function declaration: expected one ASCII space after "def"`
2. `invalid Modern function declaration: expected a callable name after "def "`
3. `invalid Modern function declaration: expected a separator (LF, semicolon, or line comment) after callable name`
4. `invalid Modern function body: expected a separator (LF, semicolon, or line comment) after literal`
5. `unterminated Modern function declaration: expected closing "end" before end of file`
6. `invalid Modern function declaration: expected a separator (LF, semicolon, or line comment) after closing "end"`
7. `unexpected Modern "end": no open function declaration`
8. The existing `invalid Modern separator: CR and CRLF are not supported; use LF` remains unchanged.

These messages apply only to malformed implemented productions. Deferred or
ambiguous grammar and name collisions remain generic. Existing first-unmet-
production precedence, one-diagnostic status 2, empty stdout, byte-based
half-open spans, zero-width EOF spans, full CR/CRLF spans, source attribution,
and failure before Ring loading or output remain required.

Each accepted declaration lowers in source order to the existing
`DabNodeFunction` boundary with zero arguments, no explicit return contract,
the existing literal-only body, and implicit Nil return. Existing compiler
sorting is preserved without assigning source-order semantics. Existing
symbol and label encoding applies, including `ready?` to `Fready%QUEST` and
`save!` to `Fsave%BANG`. The established fixed-main AST meaning, assembly,
bytecode, default-entry runtime behavior, accepted literals/separators, lower-
Ring requirement, and all Legacy behavior remain unchanged. No Modern
formatter, call behavior, assembler, bytecode, VM, or runtime semantic change
is authorized by this row.

### Incremental Modern typed-parameter contract for Dab 0.0.47

The owner selected R38 Option A. Modern function declarations may add an
optional parenthesized typed-parameter clause and an optional typed return
contract:

```text
declaration_header := callable_name horizontal_ws* [parameter_clause]
                      horizontal_ws* [return_clause]
parameter_clause := "(" horizontal_ws*
                    [parameter (horizontal_ws* "," horizontal_ws* parameter)*]
                    horizontal_ws* ")"
parameter := identifier horizontal_ws* ":" horizontal_ws* type_name
return_clause := ":" horizontal_ws* type_name
horizontal_ws := ASCII space | TAB
```

Both bare zero-parameter declarations (`def main`) and explicit empty clauses
(`def main()`) are accepted. Horizontal whitespace is optional and may be
repeated around parentheses, commas, colons, parameters, and the return
contract, so `name:Type`, `name : Type`, and tab-separated equivalents are the
same grammar. LF, comments, CR, and CRLF are not horizontal whitespace inside
the header: LF/comment still begins the established body separator after the
complete header, and the established Modern CR/CRLF rejection remains intact.

R38 accepts exactly the checked-in type names that resolve through the current
compiler and runtime metadata path:

```text
String Fixnum Boolean Uint8 Uint16 Uint32 Uint64
Int8 Int16 Int32 Int64 IntPtr NilClass Float
```

`ByteBuffer` is excluded because its checked-in resolver references an absent
implementation. `Object`, `Array`, `Bool`, `Nil`, `Int`, `any`, nominal names,
qualified names, unions, nullable forms, generics, defaults, and variadics are
not introduced by R38. Accepting the 14 listed spellings makes them a Modern
source-compatibility obligation; future aliases require a separate decision.

Parameter names use the current unsuffixed base-identifier contract. Current
scanner keywords are not parameter names. A later duplicate parameter name in
one declaration is rejected at its full identifier span. A parameter may share
its name with its function, a builtin, or another function because it is local.
Callable declarations remain unique by callable name regardless of arity or
types; R38 introduces no overload or replacement semantics.

The scanner adds exact tokens for `(`, `)`, comma, colon, and TAB. The parser
must issue dedicated, source-attributed Modern declaration diagnostics for the
implemented R38 production rather than the generic unsupported-parser message:

1. `invalid Modern parameter list: expected a parameter name or closing ")"`
2. `invalid Modern parameter declaration: expected ":" after parameter name`
3. `invalid Modern parameter declaration: expected a supported type name after ":"`
4. `invalid Modern parameter list: expected "," or closing ")" after parameter`
5. `invalid Modern parameter list: expected a parameter name after ","`
6. `unterminated Modern parameter list: expected closing ")" before end of file`
7. `invalid Modern return contract: expected a supported type name after ":"`
8. `unknown Modern type "<name>"; supported types are String, Fixnum, Boolean, Uint8, Uint16, Uint32, Uint64, Int8, Int16, Int32, Int64, IntPtr, NilClass, and Float`
9. `duplicate Modern parameter "<name>"`

First-unmet-production precedence applies. Present offending tokens retain
their full scanner half-open spans, unknown types and duplicates use the full
identifier span, and missing tokens at EOF use a zero-width EOF span. Every
failure remains status 2, empty stdout, one compiler diagnostic, and
transactional before Ring loading, unit mutation, or assembly output. Forms
outside the implemented typed-header production retain the established generic
fallback.

The parser validates the complete document, all parameter names, and every
type before Ring loading and lowering. Ordered parameters lower through the
existing `DabNodeArgDefinition` metadata path; an explicit return contract uses
the existing function return-type metadata, while an omitted return retains the
current `Object` metadata. Existing literal-only bodies still receive implicit
Nil return, and current Legacy assignability remains implementation truth: R38
does not promise future non-null soundness. Callable `?` remains lexical only
and does not imply `Boolean`.

R38 adds metadata syntax only. It does not add calls, dot calls, body parameter
references, bindings, statements, defaults, generics, variadics, keyword
invocation, inference, overloads, a Modern formatter, new bytecode fields, or
runtime invocation behavior. Existing Modern and Legacy source, assembly,
bytecode, runtime, formatter, and diagnostic behavior outside the newly
accepted header forms remains unchanged.

### Incremental Modern ordinary-call contract for Dab 0.0.48

The owner selected R39 Option A. Modern function bodies gain a narrow direct-
call body item without introducing a general expression grammar:

```text
body := separator* (body_item body_item_separator separator*)*
body_item := existing_literal | direct_call
direct_call := callable_name horizontal_ws* "(" horizontal_ws*
               [literal (horizontal_ws* "," horizontal_ws* literal)*]
               horizontal_ws* ")"
callable_name := identifier [adjacent "?" | adjacent "!"]
horizontal_ws := ASCII space | TAB
body_item_separator := LF | semicolon | line_comment
literal := the existing Nil, Boolean, integer, or String literal
```

Zero or more literal arguments are accepted and lower in source order. Leading,
doubled, missing, and trailing commas are invalid. LF, comments, CR, and CRLF
are not whitespace inside a call. A body-item separator is required immediately
after the closing parenthesis. R36 suffix composition remains exact, so
`ready?()` and `save!()` are callable names while spaced, repeated, or mixed
suffixes remain invalid. `?` adds no Boolean guarantee and `!` adds no mutation
guarantee.

Calls are body items only. They cannot be nested, used as arguments, assigned,
returned, placed at top level, combined with operators, or supplied with body
parameter references. Every accepted call result is deliberately discarded by
lowering to the existing `RNIL` destination; the containing Modern function
retains its existing implicit Nil return.

The exact R39 target policy is:

1. A distinct function declared in the same Modern document, including forward
   calls and recursion. Exact declared arity and current checked-in
   `can_assign_from?` behavior apply, including the current Nil/Object behavior.
2. Builtin `print`, lowered through the existing variadic syscall path with zero
   or more literal arguments.
3. Free lower-Ring function `puts` only when the loaded artifact confirms the
   expected one-argument `Object` signature. It accepts exactly one literal.

Every other builtin, internal syscall, lower-Ring function, class/method target,
and unsafe or FFI-adjacent target is unsupported. Resolution order is exact
same-document composite name, approved builtin `print`, approved artifact-
confirmed free `puts`, then unknown or unsupported failure. Callable names
remain unique regardless of arity or type; R39 introduces no overload,
replacement, default-argument, conversion, inference, or future non-null
semantics. Recursion has no termination guarantee.

The parser must issue these dedicated, source-attributed diagnostics after
punctuation proves the implemented direct-call production:

1. `invalid Modern call argument list: expected a literal argument or closing ")"`
2. `invalid Modern call argument list: expected "," or closing ")" after argument`
3. `invalid Modern call argument list: expected a literal argument after ","`
4. `unterminated Modern call: expected closing ")" before end of file`
5. `invalid Modern function body: expected a separator (LF, semicolon, or line comment) after call`
6. `unknown Modern call target "<name>"`
7. `unsupported Modern call target "<name>" in the R39 ordinary-call subset`
8. `incorrect Modern call arity for "<name>": got <actual>, expected <expected>`
9. `cannot pass Modern argument of type <actual> to parameter "<parameter>" of type <expected> in call "<name>"`

Identifier, nested-call, body-reference, operator, and dot/property starts that
do not prove this production retain the existing generic unsupported-Modern
diagnostic for their later roadmap owners. Present offending tokens retain full
scanner half-open spans; EOF is zero-width; unknown or unsupported targets use
the full composite name span; arity uses the target-through-closing-parenthesis
span; and type mismatch uses the exact literal span. Every failure remains one
source-attributed diagnostic, status 2, empty stdout, and no partial output.

Complete source syntax validation still precedes Ring loading. After a valid
Ring loads, the compiler performs existing declaration collision preflight and
then resolves and checks every call in source order before adding or lowering
any declaration. Same-document calls use existing typed parameter metadata;
`print` is variadic; `puts` must pass the exact artifact capability check. Any
failure leaves the unit, lower artifact, symbols, and assembly output unchanged.

Accepted same-document and `puts` calls reuse existing `DabNodeCall` and
`CALL RNIL`; `print` reuses existing `SYSCALL RNIL, 0`. No opcode, symbol,
artifact, assembler, bytecode, disassembler, VM, Ring trust-boundary, or runtime
dispatch semantic change is authorized. R40 dot/property calls, bindings,
assignments, explicit return, body parameter references, operators, control
flow, defaults, keyword/named arguments, splats, blocks, generics, inference,
overloads, classes/methods, extern/FFI expansion, formatter work, result use,
general expressions, and all later rows remain deferred.

### Incremental Modern dot/property-call contract for Dab 0.0.49

The owner selected R40 Option A with every recommended boundary from the
read-only audit. Modern gains a closed literal-member body item, not a general
member-expression grammar:

```text
body_item := existing_literal | direct_call | literal_member_item
literal_member_item := literal "." callable_name member_tail
member_tail := body_item_separator
             | horizontal_ws* "(" horizontal_ws*
               [literal (horizontal_ws* "," horizontal_ws* literal)*]
               horizontal_ws* ")" body_item_separator
callable_name := identifier [adjacent "?" | adjacent "!"]
horizontal_ws := ASCII space | TAB
body_item_separator := LF | semicolon | line_comment
literal := the existing Nil, Boolean, integer, or String literal
```

Receiver, dot, and member base must be immediately adjacent. Space, TAB,
comment, LF, CR, or CRLF around the dot is invalid. Horizontal whitespace is
permitted only after the complete member name toward an explicit opening
parenthesis and inside its literal argument list, following the R39 rules.
Property form is valid only when the complete member name is immediately
followed by a body-item separator. Explicit form requires a body-item separator
immediately after the closing parenthesis.

The only approved R40 capability is exact String-literal `length` with zero
arguments. Both `"abc".length` and `"abc".length()` are accepted and denote the
same method call. Every argument is rejected by exact arity. The result is
discarded as a body item and the containing function retains its implicit Nil
return. All other receiver/member combinations are unknown or recognized-but-
unsupported. If any loaded lower Ring defines or overrides `String#length`, the
Modern call is rejected fail-closed; capability approval must conservatively
scan every loaded String class definition rather than trusting first-match
lookup.

Receivers and arguments are limited to the four already implemented literal
families. Body parameter references, local/binding receivers, direct-call
results, nested or parenthesized expressions, class objects, fields, `self`,
arrays, chaining, safe navigation, assignment, operators, and every general
expression remain deferred. `?` and `!` remain lexical callable-name suffixes
only and add no Boolean or mutation guarantee.

Property spelling lowers through the existing `DabNodePropertyGet`; explicit
spelling lowers through the existing `DabNodeInstanceCall`. Both converge on
the existing `INSTCALL RNIL`, evaluating the receiver before any arguments and
discarding the result. Receiver type is derived from the Modern literal token,
not the current Legacy literal AST type, so the Legacy Boolean/Object mismatch
does not authorize capabilities. No opcode, assembler, bytecode, VM,
disassembler, artifact schema, formatter, or decompiler change is authorized.
Because `INSTCALL` stores no property/call spelling bit, artifact decompilation
may canonicalize property syntax to the explicit parenthesized form.

The parser must provide the following R40 diagnostics after an adjacent
literal-dot proves the implemented production:

1. `invalid Modern dot call: expected a callable name immediately after "."`
2. `invalid Modern dot/property call: expected "(" or a separator (LF, semicolon, or line comment) after member name`
3. The existing four R39 explicit argument-list and unterminated-call messages
   after `(` proves that production.
4. `invalid Modern function body: expected a separator (LF, semicolon, or line comment) after member call`
5. `unknown Modern member target "<Receiver>#<name>"`
6. `unsupported Modern member target "<Receiver>#<name>" in the R40 dot/property-call subset`
7. `incorrect Modern member-call arity for "<Receiver>#<name>": got <actual>, expected <expected>`

Missing members use the first offending present token and EOF remains zero-
width. Unknown or unsupported targets use the full composite member-name span;
arity spans the receiver through the property name or explicit closing
parenthesis. Receiver-literal diagnostics retain precedence. R39 result
chaining retains its separator-after-call diagnostic, parameter receivers stay
generic at the identifier, whitespace around the dot is rejected at that
boundary, and a second dot fails the member-body-separator rule. Every failure
remains one source-attributed diagnostic, status 2, empty stdout, and no
partial output.

The compiler parses and validates the complete document before Ring loading.
After Rings load, declaration collisions remain first, followed by R39 direct
and R40 member-call checks in source order, all before adding a Modern
declaration or emitting output. Any failure leaves lower units, symbols,
constants, declarations, and assembly unchanged.

Core language fixtures are primary. Implementation must add sequential
`.dabmtest` coverage for both successful String-length spellings with exact
assembly and native application output, missing member, unknown member,
recognized-but-unsupported member, and wrong arity. RSpec supplements this
with scanner/source spans, immutable AST/source parts, whitespace/separator and
suffix matrices, override rejection across every loaded class definition,
transactionality, precedence, lowering, and excluded near misses. Full Modern
and Legacy corpora in both orders, the authoritative complete gate, style,
syntax, diff, generated-file, exact-head CI, and review convergence remain
required.

Fields and member storage, setters, assignment, chaining, safe navigation,
operators or indexing, class/static receivers, `self`, local/binding/parameter
receivers, result use, nesting/general expressions, explicit returns, class or
method declarations, blocks, named/default/splat arguments, overloads,
inference, generics, FFI/extern/internal syscalls, new lower-Ring capabilities,
formatter/decompiler redesign, R41, and all later rows remain deferred.

### Dormant Modern member-result value contract for Dab 0.0.50

The owner selected M7 Option A. This row prepares a real compiled value for the
approved R40 String-literal `length` capability without adding any source
construct that consumes the value. The Modern grammar remains exactly the
0.0.49 grammar: only standalone `"abc".length` and `"abc".length()` body items
are accepted, with zero arguments and the existing capability, override,
diagnostic, span, and transactional preflight rules.

After successful whole-document and Ring preflight, each approved member item
has immutable Modern-only result metadata with exact type `Int32`. It compiles
to `INSTCALL Rn` using a deterministic destination owned by the enclosing
function's existing register allocator instead of `INSTCALL RNIL`. The
receiver is evaluated exactly once. Direct calls remain `RNIL`, and the
containing function still ends with implicit `RETURN RNIL`.

The register is an artifact-observable dormant seam, not a source-level result
use feature. The result cannot be printed, nested as another call's argument,
assigned, bound, returned, chained, or otherwise consumed in Dab 0.0.50.
`print("abc".length)` must retain its exact existing rejection until M8. No
general expression, binding, return, assignment, operator, local/parameter
receiver, broader member capability, formatter/decompiler redesign, opcode,
assembler, bytecode-schema, VM, or artifact semantic change is authorized.

Current native implementation truth is recorded without becoming a permanent
language promise: `String#length` returns an immediate `Int32` derived from the
String's UTF-8 byte count through the existing host integer conversion. It is
not the future grapheme-oriented String length contract, and behavior beyond
the representable `Int32` range remains parked for a later visible-value and
String-semantics decision. M8 must not expose this result to source until that
boundary is explicitly reconsidered.

The intentional compatibility delta is limited to assembly, bytecode, and
disassembly for the two already accepted standalone member forms:
`INSTCALL RNIL` becomes `INSTCALL Rn`. Source acceptance, application output,
implicit Nil return, diagnostics, formatter/decompiler behavior, lower-Ring
override rejection, and trusted-local artifact boundary remain unchanged. A
Modern-specific wrapper or annotation must own this behavior; shared Legacy
`DabNodeInstanceCall#my_type` and generic unused-SSA pruning must not change.

Core `.dabmtest` evidence is primary. Fixture 0041 must lock deterministic
non-`RNIL` destinations for both spellings, unchanged application stdout
`R40 core\n`, and final `RETURN RNIL`. New sequential fixture 0046 must lock
`print("abc".length)` as status 2 with empty stdout and the exact pre-M8
argument-separator diagnostic and source location. Supplementary RSpec covers
exact `Int32` metadata before and after property conversion, register
ownership, one receiver evaluation, override/static cases, diagnostics,
transactionality, formatter canonicalization, and excluded near misses. Full
Modern and Legacy corpora, authoritative complete gate, style, syntax, diff,
generated-file, exact-head CI, and review convergence remain required.

### One-level Modern member-result argument contract for Dab 0.0.51

The owner selected M8 Option B with the recommended containment and type
boundaries. An approved M7 member result may become a one-level argument of an
otherwise approved R39 ordinary call. This is a closed argument-production
extension, not general expression grammar:

```text
argument := existing_literal | one_level_literal_member_result
one_level_literal_member_result := String_literal "." length_member
length_member := "length" | "length" horizontal_ws* "(" horizontal_ws* ")"
```

The property spelling ends at the outer comma or closing parenthesis; outer
horizontal whitespace may follow it. The explicit spelling retains the R39
horizontal-space rules. LF, comments, CR, and CRLF remain forbidden inside the
outer call. Only an exact String-literal receiver, exact `length` name, and
zero member arguments survive capability preflight. Nested ordinary-call
results, a member result used as a receiver, a second dot, deeper nesting, and
every other expression form remain rejected.

Approved outer targets remain the R39 set: builtin `print`, the
artifact-confirmed free one-Object-argument `puts`, and compatible
same-document functions. A newly accepted `print` call containing a member
result must contain exactly one total argument. This containment does not
repair or expand the inherited literal-only `print()` and `print(1, 2)` source
acceptance, even though current native execution of those forms aborts on the
existing exactly-one-argument assertion. Dab 0.0.52 resolves that mismatch for
Modern literal-only calls through the separate print-arity lowering contract
below; M8 member-result calls remain exactly unary.

For same-document functions, an M8 member result is assignable only to an
exact `Int32` parameter or to `Object`. M8 deliberately does not inherit the
current broad numeric `can_assign_from?` result that would also admit every
signed and unsigned integer width plus `Fixnum`; no width conversion is
inserted. Multiple one-level member-result arguments are allowed only when the
outer function's exact arity and every corresponding `Int32`/`Object`
parameter pass this rule. `puts` remains exactly one Object argument.

The source-visible value in Dab 0.0.51 is exact `Int32` UTF-8 byte count.
`"abc".length` produces `3`, while `"é".length` produces `2`. Before lowering,
the compiler must reject a decoded literal whose byte length exceeds
`INT32_MAX`; unchecked host narrowing is not part of the language contract.
This incremental byte-count rule is not the future grapheme-oriented String
contract. Replacing it is a breaking semantic change requiring a separate
owner decision and migration, or a distinct byte-size API.

Arguments evaluate strictly from left to right. A consumed member result uses
the register assigned for its outer argument and delegates value compilation
to the existing instance call; it must not also allocate M7's dormant
standalone destination. Existing standalone M7 register layout remains
byte-for-byte unchanged. The outer call still discards its own result through
`RNIL`, and the enclosing function retains its implicit Nil return. No opcode,
artifact schema, assembler, VM, or native method change is authorized.

The compiler parses the complete document before Ring loading. After Rings
load, preflight order is: all declaration collisions; each outer call in
source order; outer target and capability; outer arity; then arguments left to
right, with nested member capability and lower-Ring override before that
argument's exact type rule. Thus an unknown or unsupported outer target and an
outer arity error win before an inner member error. Any loaded non-static
`String#length` definition still fails closed after scanning every loaded
String class definition. All validation completes before adding Modern
declarations, constants, symbols, or assembly output.

Existing diagnostics remain exact for all old sources. R40 member diagnostics
are reused within the argument. Outer arity spans the outer target through its
closing parenthesis; an M8 type mismatch spans the full nested member
expression; an unknown or unsupported member spans the complete member name;
EOF is zero-width; and a second dot retains the existing R39
argument-separator diagnostic at that dot. Every failure emits one
source-attributed diagnostic, status 2, empty standard output, and no partial
artifact mutation.

Primary evidence is sequential core `.dabmtest`, not RSpec. The first positive
fixture must compile and run exact `print("abc".length)` with assembly ordering
`LOAD_STRING R0`, `INSTCALL R1`, outer `SYSCALL RNIL` consuming `R1`, and final
`RETURN RNIL`; application stdout is exactly `3`. A binary-safe multibyte
fixture must prove `print("é".length)` emits `2`. Option B also requires core
positive `puts` and same-document exact-`Int32` calls, one multi-argument
same-document assembly fixture proving left-to-right registers, and narrow
negative core fixtures for outer arity, Int32-to-String mismatch, unsupported
or overridden member capability where fixtureable, and a second-dot boundary.
The `INT32_MAX` guard is covered honestly through a supplementary unit seam
that evaluates production boundary values; the core fixture format must not
override the language limit or make a small real String fail under a synthetic
threshold. RSpec remains supplementary for that otherwise impractical
greater-than-2-GiB boundary, immutable metadata/source parts, span matrices,
preflight precedence, transactionality, override scans, register ownership,
single receiver evaluation, and excluded forms.

Bindings, returns, assignment, operators, chaining, parameter or local
receivers, broader members, nested ordinary-call results, deeper expression
nesting, formatter/decompiler redesign, new opcodes, VM or artifact semantics,
and every later roadmap row remain deferred.

### Modern print-arity lowering contract for Dab 0.0.52

The owner selected `PRINT-ARITY-01` Option C. Modern keeps the complete R39
source grammar and every established parse, target-resolution, diagnostic,
status, and span boundary. The compiler changes only the lowering of the exact
builtin `print` when all arguments are existing R39 literals:

- `print()` lowers to no instruction and produces no output;
- `print(value)` remains byte-for-byte identical to its existing unary
  `SYSCALL RNIL, 0, Rn` lowering;
- `print(a, b, ...)` lowers each literal from left to right and immediately
  emits one existing unary print syscall for that value, producing concatenated
  output with no inserted separator or newline.

The containing function still returns implicit Nil. The expansion happens
only after complete existing syntax, declaration, target, and arity preflight,
so compiler rejection remains transactional with status 2, one exact
source-attributed diagnostic, empty stdout, and no partial assembly mutation.
Each synthetic unary operation retains the full outer-call source span, while
each literal retains its own child span. No new public diagnostic is added.

M8 containment remains exact: if any argument is an approved member result,
the complete `print` call must still contain exactly one total argument and its
existing lowering remains byte-for-byte unchanged. Member-plus-literal and
multiple-member calls retain the current outer-arity rejection and precedence.
No general expression, nested ordinary-call result, side-effecting argument,
binding, assignment, return, operator, or broader member grammar is admitted.

Ordered unary writes are intentionally not rollback-transactional at runtime:
output completed by an earlier unary syscall remains if a later runtime action
fails. The current bounded literal arguments have no source-visible evaluation
side effect. Any future general-expression argument work must explicitly
revisit this lowering rather than inherit it silently.

Native `kernel_print`, `KERNEL_WARN`, opcodes, bytecode schema, assembler,
disassembler, Rings, FFI, and Legacy source behavior remain unchanged. A
manually constructed zero/multi-register KERNEL_PRINT artifact and Legacy
zero/multi-argument `print` can therefore still reach the existing native
assertion. This remains a documented trusted-local-input limitation and is not
assigned a separate roadmap row by this decision.

Primary evidence is sequential core `.dabmtest`: fixture 0054 must prove that
`print(); print("after\n")` succeeds with exact application stdout `after\n`,
contains no zero-arity syscall, and retains only the sentinel unary print;
fixture 0055 must prove `print(1, 2); print("\n")` succeeds with exact stdout
`12\n` and ordered load/unary-syscall assembly. Existing one-literal fixture
0040, M8 fixtures 0046/0047, member-arity rejection 0050, malformed R39 calls,
and excluded M8 near misses remain exact. RSpec is supplementary for expansion
structure, source spans, byte identity, containment, precedence, and the
invariant that Modern emits no print syscall with arity other than one.

The compiler expansion is intentionally transitional rather than the final
library architecture. A much later roadmap milestone, after positional rest
parameters, blocks, `Array#each`, and ordinary `to_s` dispatch are available,
must move public variadic `print` into the standard library with behavior
equivalent to:

```ruby
def print(*args : Object)
  args.each do |arg|
    __sys_print(arg.to_s)
  end
end
```

`__sys_print` is a private unary runtime primitive, not a public language
builtin. The migration must remove the temporary Modern compiler expansion,
preserve exact zero-, one-, and multi-argument output, retain left-to-right
conversion and writes, prevent ordinary source from invoking the primitive
directly, and keep Legacy/manual-artifact compatibility as an explicit
decision rather than an incidental side effect.

### Modern function-body indentation contract for Dab 0.0.53

The owner selected PL-001 Option B. Inside a Modern `def ... end` body only, the
parser consumes zero or more ASCII space bytes immediately after an LF line
boundary and before an existing body item, line comment, blank LF, or closing
`end`. This applies to the first body line after an LF header separator and to
each later LF-started logical line. Indentation is non-semantic trivia: it sets
no depth, creates no block, requires no matching width, and is omitted from AST
nodes, source-part lowering, assembly, and runtime behavior.

Indented comments, spaces-only blank LF lines, and an indented closing `end`
are accepted for coherence. Tabs, CR/CRLF, top-level indentation, spaces after
a semicolon on the same line, and trailing spaces between a completed body item
and its required separator remain rejected. This is not a general whitespace
policy and does not authorize formatter changes.

After valid indentation is skipped, all existing parsing, semantic preflight,
diagnostic precedence, spans, transactionality, declaration ordering, call
resolution, implicit Nil, and lowering contracts begin at the real token and
remain unchanged. Consequently, still-unsupported indented syntax now reports
at its first actual token rather than at the first ignored space. In particular,
PL-002 `let` remains the generic unsupported Modern syntax, but its location moves
to the `let` token. This diagnostic-location change is intentional.

Primary evidence is the next sequential core fixture 0056 containing the exact
canonical PL-001 source: `emit()` prints `hello\n`, `main()` calls `emit()`, and
the normal Modern harness must compile, assemble, and execute it with exact
application stdout `hello\n`. The assembly must retain exact emit/main symbols,
unary print, `CALL RNIL`, and implicit `RETURN RNIL` for both functions.
Focused negative core evidence must keep tab-indented and top-level-indented
forms rejected. RSpec is supplementary for comments, blank lines, indented
`end`, semicolon/trailing-space containment, spans, source-order identity,
collisions, arity, transactionality, and the PL-002 boundary.

No parameter/body-reference expansion, binding, result use, return statement,
operator, control flow, class, broader call/member syntax, opcode, assembler,
bytecode schema, VM, disassembler, stdlib, FFI, Legacy, or trust-boundary change
belongs to this contract.

### Incremental Modern fixed-local contract for Dab 0.0.54

The owner selected R41 Option B. Modern gains contextual fixed local bindings,
not a global `let` keyword and not a general expression grammar:

```text
let_binding := "let" ASCII_SPACE identifier horizontal_ws* "=" horizontal_ws* literal body_item_separator
horizontal_ws := ASCII space | TAB
literal := the existing Nil, Boolean, integer, or String literal
body_item_separator := LF | semicolon | line_comment
call_argument := existing accepted argument | earlier_local_reference
```

`let` is recognized as binding syntax only at a Modern function-body item
start when immediately followed by the required ASCII space. It remains an
ordinary callable identifier elsewhere, preserving declarations and calls such
as `def let()` and `let()`. Binding names use current base identifiers; current
scanner keywords `def`, `end`, `nil`, `true`, and `false` are not valid binding
names. The existing PL-001 LF-line-start ASCII indentation rule applies before a
binding. Tabs, CR/CRLF, top-level indentation, trailing whitespace, and every
other closed whitespace boundary remain unchanged.

An initializer is exactly one already implemented literal and is evaluated
once in source order. The binding is visible only after its initializer and
through the end of the same flat function. There is no hoisting, cross-function
visibility, nested scope, rebinding, assignment, or object freezing. A bare
local reference is accepted only as an argument of an already implemented
direct call; it is not a general expression, receiver, body item, initializer,
return value, operator operand, member-chain component, or top-level form.

A second binding with the same name in one function is rejected at the second
full name span. A binding whose name collides with a parameter of the same
function is also rejected at the binding name. Separate functions may reuse a
local name. A local may have the same spelling as a same-document function,
builtin, or lower-Ring callable; bare identifier arguments resolve to the local,
while call syntax continues to resolve through the existing callable rules.
Local names never participate in Ring callable collision lookup.

The binding's public metadata remains dynamic/Object. The compiler may retain
the initializer literal's existing precise type only for the already
implemented same-document call preflight; this is bounded flow information,
not general inference, a declared type, a non-null guarantee, or a conversion
rule. Existing target/capability/arity checking remains authoritative. Any
`print` call containing a local reference must contain exactly one total
argument; the temporary literal-only multi-print lowering is not extended to
locals. `puts` remains unary. Existing type-mismatch diagnostics use the full
local-reference identifier span.

The implementation uses immutable Modern binding/reference wrappers and lowers
in source order through the existing `DabNodeDefineLocalVar` and
`DabNodeLocalVar` machinery. No local opcode, bytecode field, VM metadata,
Ring, assembler, disassembler, formatter, FFI, or native runtime change is
authorized. Initializer and binding/reference source parts retain byte-based
half-open spans; indentation remains omitted under the 0.0.53 contract.

The compiler parses the complete Modern document and validates local scope,
duplicate names, parameter collisions, and read-before-use before opening a
lower Ring. It then loads Rings, performs existing declaration and call
preflight in source order, and only then lowers or mutates the upper unit.
Outer target/capability and arity checks retain precedence over argument checks;
arguments are checked left to right. Any failure remains one source-attributed
diagnostic, status 2, empty stdout, and no partial assembly or upper-unit
mutation.

Dedicated R41 diagnostics are emitted only after a contextual binding prefix
is proven: missing required space, binding name, `=`, literal initializer,
body-item separator, duplicate binding, and parameter collision. Unknown or
read-before local identifiers remain on the generic Modern fallback at the full
identifier span. `var`, reassignment, type annotations, nonliteral
initializers, and every deferred expression retain their existing closed
boundary. Present tokens own their full scanner spans, missing EOF tokens are
zero-width, and CR/CRLF retain their full separator spans.

Primary evidence is sequential `.dabmtest` coverage, including a noncanonical
R41 positive with multiple literal bindings, unary local prints, and a typed
same-document call; contextual `def let()`/`let()` compatibility; duplicate
and parameter-collision failures; read-before generic attribution;
local-containing multi-print rejection; and bounded `var`, reassignment,
annotation, nonliteral, whitespace, and CRLF negatives. RSpec is supplementary
for immutable AST/source parts, literal-flow types, cross-function scope,
callable/Ring collisions, exact spans, precedence, and transactionality.

PL-002 remains a separate VERSION 0.0.55 ladder row with its exact canonical
sequential fixture and runtime evidence even if this contract incidentally
makes the PL-002 source executable. R41 must not claim PL-002 completion. `var`,
reassignment, typed locals, general expressions, operators, control flow,
return-value work, nested new calls/members, classes/fields, formatter redesign,
and all later roadmap rows remain deferred.

### Incremental Modern mutable-local contract for Dab 0.0.56

The owner selected R42 Option B. Modern gains contextual, literal-only mutable
locals without reserving `var` globally or opening a general expression grammar:

```text
var_binding := "var" ASCII_SPACE identifier horizontal_ws* "=" horizontal_ws* literal body_item_separator
var_reassignment := earlier_var_name horizontal_ws* "=" horizontal_ws* literal body_item_separator
horizontal_ws := ASCII space | TAB
literal := the existing Nil, Boolean, integer, or String literal
body_item_separator := LF | semicolon | line_comment
```

Direct-call recognition retains precedence over contextual `var`, preserving
existing declarations and calls such as `def var()` and `var()`. A mutable
initializer is mandatory, evaluated exactly once, and visible only after the
declaration through the end of the same flat function. Reassignment is accepted
only for an earlier `var` in that function. Unknown and read-before targets,
assignment to a fixed `let`, `==`, and every other deferred assignment-like form
remain on the existing generic Modern fallback at the full target identifier;
OR-044 retains ownership of a dedicated fixed-`let` diagnostic.

The existing R41 collision policy extends uniformly across `let` and `var`:
a second local declaration with the same name and a local colliding with a
parameter reject at the later full name span. Separate functions may reuse names.
Local spelling may match a same-document function, builtin, or lower-Ring
callable; a bare argument resolves to the local while call syntax continues to
resolve as a callable. Local names never participate in Ring callable lookup.

Mutable-local public metadata remains dynamic/Object. For the already accepted
same-document call preflight only, a reference has the precise literal type of
its most recent preceding declaration or reassignment. This latest-write flow may
change after every literal write and is not declared typing, general inference,
conversion, nullability, or a future control-flow merge rule. Reads remain limited
to existing direct-call argument positions. A `print` containing any local
reference remains exactly unary, and existing target/capability/arity and
left-to-right argument checks remain authoritative.

The implementation uses immutable Modern mutable-binding, reassignment, and
reference wrappers. Declarations lower through existing `DabNodeDefineLocalVar`,
writes through `DabNodeSetLocalVar`, and reads through `DabNodeLocalVar`; existing
SSA maps each read to the latest write. No local opcode, bytecode field, assembler,
VM, Ring, FFI, formatter, disassembler, or trusted-artifact boundary changes.
Writes and reads lower deterministically in source order, and each literal is
evaluated once.

The compiler parses the complete document and validates all local scope,
duplicate/parameter collisions, assignment targets, read-before-use, and
latest-write flow before opening a lower Ring. It then loads Rings, performs the
existing declaration and call preflight, and only then lowers or mutates the
upper unit. Structural syntax errors win during complete parsing; local preflight
wins before Ring I/O; declaration collision and call target/capability/arity then
retain their existing precedence, followed by left-to-right argument flow checks.
Every failure remains status 2, empty stdout, one source-attributed diagnostic,
and no partial assembly or upper-unit mutation.

Dedicated diagnostics are emitted only after their production is proven:

1. `invalid Modern var binding: expected one ASCII space after "var"`
2. `invalid Modern var binding: expected a binding name after "var "`
3. `invalid Modern var binding: expected "=" after binding name`
4. `invalid Modern var binding: expected a literal initializer after "="`
5. `invalid Modern function body: expected a separator (LF, semicolon, or line comment) after var binding`
6. `invalid Modern local reassignment: expected a literal value after "="`
7. `invalid Modern function body: expected a separator (LF, semicolon, or line comment) after local reassignment`

Present tokens own full byte-based half-open spans; missing EOF tokens are
zero-width; CR/CRLF retain full separator spans. Nonliteral right-hand sides
remain generic at the first offending token. The existing PL-001 LF-line-start
ASCII indentation rule applies; its closed TAB, CR/CRLF, top-level, same-line,
and trailing-space boundaries remain unchanged.

Primary acceptance is sequential noncanonical core fixture
`0072_mutable_local_reassignment.dabmtest`, which declares a mutable String,
prints `first\n`, reassigns it to another String literal, prints `second\n`, and
requires deterministic source-order loads/unary prints, implicit `RETURN RNIL`,
and exact native stdout `first\nsecond\n`. Existing fixture 0065 becomes accepted
mutable-declaration evidence; 0066 continues to prove generic rejection of fixed
`let` reassignment. Supplementary RSpec owns contextual-call compatibility,
all literal kinds and type changes, latest-write flow, collision/scope policy,
diagnostic spans and precedence, transactionality, source parts, and SSA reuse.

PL-003 remains a separate VERSION 0.0.57 ladder completion with its exact canonical
fixture. Typed locals, local/member/call right-hand values, standalone reads,
receivers, nested/general expressions, operators, control flow, returns,
classes/fields, formatter work, and all later rows remain deferred.

### Incremental Modern typed-local contract for Dab 0.0.58

The owner selected OR-043 Option A, the declared-contract uniform-local model.
Modern gains optional colon-form type annotations on both fixed `let` and
mutable `var` bindings without opening typed reassignment syntax or a general
expression grammar:

```text
horizontal_ws := ASCII space | TAB
supported_type_name := String | Fixnum | Boolean | Uint8 | Uint16 | Uint32 |
                       Uint64 | Int8 | Int16 | Int32 | Int64 | IntPtr |
                       NilClass | Float
local_type_annotation := ":" horizontal_ws* supported_type_name horizontal_ws*
local_binding_head := identifier horizontal_ws* local_type_annotation?
let_binding := "let" ASCII_SPACE local_binding_head "=" horizontal_ws* literal body_item_separator
var_binding := "var" ASCII_SPACE local_binding_head "=" horizontal_ws* literal body_item_separator
var_reassignment := earlier_var_name horizontal_ws* "=" horizontal_ws* literal body_item_separator
literal := the existing Nil, Boolean, integer, or String literal
body_item_separator := LF | semicolon | line_comment
```

The existing mandatory ASCII space after contextual `let` or `var` remains.
Zero or more ASCII spaces or TABs are accepted before the colon, after it, and
before or after `=`. LF and comments cannot split an annotation. Type spelling
is case-sensitive and limited to the exact fourteen already accepted R38 type
names above. `Object`, `ByteBuffer`, aliases, qualified or nominal names,
nullable or union forms, generics, and case variants remain rejected. A
reassignment has no annotation, and every Modern binding still requires an
initializer.

An annotation is a stable declared contract, not a hint or flow-narrowing
request. A typed `let` checks its initializer. A typed `var` checks its
initializer and every later literal write against the declared type. A direct
call argument that references an annotated local is checked using that declared
type even when its latest runtime value is a narrower literal. Untyped locals
retain the existing Object metadata and latest-preceding-literal flow used only
by current same-document call preflight. SSA continues to select the latest
runtime write in both cases.

Assignment uses the current `DabType.can_assign_from?` behavior already shared
with the compiler: String accepts String or Nil; Boolean accepts Boolean or Nil;
Fixnum and every supported signed or unsigned integer width accept an integer
literal or Nil; IntPtr and Float currently accept only Nil because Modern has no
matching literal; and NilClass accepts only Nil. This records current
incremental behavior and does not establish general nullability, conversions,
inference, non-null guarantees, or future control-flow merging.

Typed bindings lower through the existing local IR with their declared
`DabNodeType`. Typed mutable writes also retain the declared type so existing
fixed-width numeric conversion and typed-load behavior applies consistently.
Each initializer or write literal is evaluated once in source order. Colon,
type, and horizontal-whitespace source parts retain their byte-based half-open
spans, while indentation remains omitted under the 0.0.53 contract. No local
type is serialized into a new bytecode, Ring, reflection, or VM field.

Direct-call recognition remains before contextual binding recognition, so
`def let()` / `let()` and `def var()` / `var()` remain valid. The existing
same-function declaration-point scope, duplicate-local and parameter-collision
rejection, separate-function reuse, callable/builtin/lower-Ring spelling
compatibility, unary local-containing `print`, and untyped source behavior stay
unchanged.

The compiler parses the complete document first. It then performs local
preflight in source order before opening a lower Ring: target and scope,
duplicate and parameter collision, declared initializer/write assignability,
read-before-use, and typed or untyped flow. After Ring loading, existing
declaration collision and call target/capability/arity checks retain precedence;
arguments are checked left to right using declared types for annotated locals
and latest literal types for unannotated locals. Only after every check succeeds
may lowering mutate the upper unit or emit assembly. Every failure remains
status 2, empty stdout, one source-attributed diagnostic, and no partial unit or
output.

Existing binding diagnostics remain unchanged for the required space, name,
unannotated missing `=`, missing literal, separator, duplicates, and parameter
collisions. Once an annotation production is proven, add these exact families:

1. `invalid Modern local type annotation: expected a supported type name after ":"`
2. the exact R38 unknown-type diagnostic listing all fourteen supported names
3. `invalid Modern let binding: expected "=" after local type annotation`
4. `invalid Modern var binding: expected "=" after local type annotation`
5. `cannot initialize Modern local "NAME" of type DECLARED with literal of type ACTUAL`
6. `cannot assign Modern literal of type ACTUAL to local "NAME" of type DECLARED`

An unknown type owns its full identifier span. A missing or invalid type and a
missing `=` own the first unexpected present token, or a zero-width EOF span.
Initializer and reassignment mismatches own the full offending literal. Existing
duplicate/parameter collisions own the later binding name, and call mismatches
own the local reference. CR/CRLF retain the existing dedicated full separator
span and precedence.

Primary acceptance is a noncanonical sequential typed-local fixture with both
`let` and `var`, a typed same-document call, typed mutable reassignment, dead
earlier-value elimination, two unary prints, implicit returns, deterministic
assembly/artifact output, and exact native stdout `fixed\nmutable\n`. Existing
fixture 0067 changes from generic colon rejection to accepted typed-local
evidence. Core negatives cover unknown types, wrong typed initialization, wrong
typed reassignment, and declared-type rather than latest-value call behavior.
RSpec supplements the fourteen-type assignment matrix, source parts and spans,
numeric conversions, contextual names, whitespace, EOF/CR precedence,
collisions, transactionality, and unchanged untyped assembly.

PL-004 remains a separate executable-ladder completion after OR-043. This
contract does not add the exact canonical PL-004 fixture or claim that row.
Nonliteral right-hand sides, local annotations on assignments, general
expressions, operators, control flow, returns, classes and fields, new call or
member forms, inference, generics, unions, nullability, defaults, formatter or
decompiler work, opcode/schema/VM/FFI/Ring expansion, and later roadmap rows
remain excluded.

### Dedicated Modern fixed-let reassignment diagnostic for Dab 0.0.60

OR-044 closes the one reassignment boundary deliberately left generic by the
R41 and R42 incremental local contracts. A write to an earlier fixed `let` is
not mutable behavior: it is a compiler error with one dedicated diagnostic.

The parser recognizes only this bounded contextual structure:

```text
local_reassignment := earlier_local_name horizontal_ws* "=" horizontal_ws* literal body_item_separator
horizontal_ws := ASCII space | TAB
literal := the existing Nil, Boolean, integer, or String literal
body_item_separator := LF | semicolon | line_comment
```

The target must be an earlier declaration-point-visible `let` or `var` in the
same function. Direct-call recognition keeps precedence. An immediately
adjacent second `=` keeps `==` outside this production. Unknown and read-before
targets, parameters, cross-function names, callable-only names, standalone
identifiers, and assignment annotations remain on the generic deferred-syntax
boundary. This does not create a general assignment AST or value grammar.

Both earlier `let` and `var` use the existing literal-only reassignment
structure. After the complete document parses, source-ordered local preflight
rejects a fixed target with exactly:

```text
cannot reassign Modern let binding "NAME"
```

The diagnostic owns the full target identifier's byte-based half-open span.
Its public location is the 1-based source line and existing 0-based scanner
column. It exits with status 2, writes zero bytes to stdout, emits exactly one
source-attributed stderr line, performs no Ring I/O, and cannot mutate or emit
an upper unit. For fixture 0066 the target span is `[31,36)`, line 3, column 0,
and the exact message names `value`.

Structural behavior is shared with mutable reassignment. A missing RHS at
LF, comment, semicolon, or EOF uses the existing expected-literal diagnostic at
the separator or zero-width EOF. A nonliteral RHS remains generic at its first
offending token. A parsed literal followed by invalid whitespace or another
token uses the existing expected-separator diagnostic at that token. CR/CRLF
retain their full existing separator-token diagnostic. ASCII spaces and tabs
around `=` are accepted. Spaced `= =` enters this production and remains
generic at the second `=`; adjacent `==` remains generic at the full target.

Precedence is exact. A structural failure anywhere in the complete document
wins over any fixed-let semantic failure. After structural success, local
preflight runs in body/source order: declaration collision and initializer
checks precede each later write or reference. An earlier duplicate therefore
beats a later fixed write, while an earlier fixed write beats a later duplicate
or call failure. Fixedness at the target beats typed-RHS compatibility. Every
local failure precedes lower-Ring open/read; existing declaration and call
preflight remains after successful Ring loading but before lowering.

The compatibility delta is limited to a proved assignment prefix targeting an
earlier same-function fixed `let`. Complete literal writes receive the new
diagnostic; malformed instances inside that exact prefix gain the already
established reassignment structural diagnostics. Accepted R41, R42, OR-043,
and PL-004 programs retain byte-identical assembly and runtime behavior. `var`
flow, typing, and lowering remain unchanged; unrelated generic rejections stay
generic.

Primary acceptance migrates existing sequential fixture
`0066_local_reassignment_remains_unsupported.dabmtest` in place, preserving its
source, filename, schema, status, and empty stdout while replacing only stderr
with the dedicated diagnostic. Focused RSpec supplements typed and untyped
targets, structural boundaries, `var` controls, equality and annotation near
misses, scope/name cases, source-order precedence, missing-Ring behavior, and
zero unit mutation. Mutable `let`, nonliteral RHS acceptance, operators,
general expressions, returns, call-result values, PL-005, interpolation,
control flow, classes/fields, formatter/decompiler redesign, and
opcode/schema/VM/FFI/Ring expansion remain excluded.

### Globally reserved Modern bare return for Dab 0.0.61

EX-001 adopts the owner-selected global-reservation contract. In the Modern
scanner only, exact lowercase ASCII `return` is token kind `:return`, retains
text and value `"return"`, and owns its full six-byte source span. Scanning is
case-sensitive: `Return`, `returns`, `return1`, and `_return` remain ordinary
identifiers. Legacy scanning and grammar are unchanged.

The only new body grammar is:

```text
bare_return := RETURN body_item_separator
body_item_separator := LF | semicolon | line_comment
```

A line comment is a separator only when adjacent to the keyword, so
`return#...` and `return//...` are accepted. Horizontal whitespace after the
keyword is never part of this production. Existing column-zero ASCII-space
body indentation remains available; TAB indentation and CR/CRLF retain their
existing rejection policies.

The parser creates a frozen `DabModernBootstrapBareReturn` carrying only the
keyword token, source part, keyword span, and `:bare_return` kind. It lowers to
the existing `DabNodeReturn` with a synthesized `DabNodeLiteralNil`; the
keyword SourceString is attached to the return node. Nil is semantic output,
not a parsed returned-value expression. Existing fallthrough insertion still
owns implicit returns, while the existing dead-tail pass removes every lowered
item after the first explicit return in the block. Bare return allocates no
value register and emits the existing `RETURN RNIL`.

The exact new malformed-return diagnostic is:

```text
invalid Modern function body: expected a separator (LF, semicolon, or line comment) after bare return
```

Every non-CR disallowed token after `return` is attributed at that first
token's byte-based half-open span; EOF is zero-width. Thus `return value`,
`return 1`, `return()`, `return?()`, `return!()`, `return.`, `return=`, and
other punctuation fail at the first byte after the keyword. `return` at EOF
fails at the zero-width position after it. Direct CR/CRLF keeps the existing
separator diagnostic over the full CR/CRLF token, including the established
look-ahead precedence after one intervening space. All compiler failures have
status 2, byte-empty stdout, and one source-attributed stderr line.

Because `return` is globally reserved, exact-lowercase identifier uses are an
intentional compatibility break. Function declaration names fail with the
existing expected-callable-name diagnostic; parameter slots fail with their
existing expected-parameter-name diagnostic; `let` and `var` names fail with
their existing expected-binding-name diagnostics; direct and suffixed calls
are parsed as malformed bare return rather than calls; member selectors fail
with the existing expected-callable-name-after-dot diagnostic; call arguments
fail with the existing literal-argument expectation; type slots use their
existing expected-supported-type-name diagnostics; nonliteral RHS and
top-level uses retain their existing generic boundary. No quoting or escape is
introduced. Existing programs using exact lowercase `return` as an identifier
must rename the declaration and every use, for example to `return_value`.

Complete-document validation is preserved. The compiler scans and parses the
entire document, including unreachable trailing items and later declarations;
the first structural failure wins. Existing source-ordered local and typed
local preflight then covers every item, including dead tail, before Ring I/O.
After Ring loading, existing declaration and direct/member-call preflight also
covers unreachable items before any unit mutation. Only after every gate
succeeds does lowering and dead-tail elimination occur. Failures commit no
unit, assembly, artifact, application output, or filesystem output.

At runtime bare return immediately exits only its enclosing current Modern
function declaration, produces Nil, and resumes its caller. Returning from the
selected entry ends application execution normally with process status 0.
Nested declarations, closures, and blocks are unavailable, so no broader
innermost-callable policy is implemented. Existing declared-return metadata
and current Nil assignability remain unchanged; EX-001 performs no explicit
return-value or return-type checking.

Primary acceptance is sequential fixture `0080_bare_return.dabmtest`: a helper
prints `helper-before\n`, returns before `helper-after\n`, then `main` prints
`main-after-helper\n` and returns before `main-after-return\n`. Exact native
stdout is `helper-before\nmain-after-helper\n`; golden output contains one
`RETURN RNIL` per explicit exit and no tail-only strings, calls, data, or
register effects. Negative fixtures `0081_reserved_return_function_name` and
`0082_return_value_remains_unsupported` lock global reservation and EX-002's
continued closure. Focused RSpec owns scanner/source metadata, every separator
and line-ending boundary, the complete reserved-name matrix, helper/main
behavior, dead-tail determinism, complete preflight precedence, Ring ordering,
and transactionality.

No opcode, bytecode schema, VM, assembler, Ring, FFI, formatter, decompiler,
general expression, other control flow, binding, class, field, or block change
is authorized. EX-002 value returns and declared-return checking, OR-045
integration, EX-003 call-result production/consumption, PL-005, and all later
rows remain separate and closed. Runtime and artifacts remain trusted-local
prototype inputs, not a sandbox.


### Bounded Modern value returns for Dab 0.0.62

The owner selected EX-002 Option A. Modern `return value` accepts only the
already-established incremental value subset: an existing literal, an earlier
same-function `let` or `var` reference, or the approved one-level
String-literal `length`/`length()` result. Parameter references, ordinary-call
results, member calls on locals or parameters, chaining, operators, general
expressions, and every EX-003/PL-005 consumer remain deferred.

The closed grammar is:

```text
value_return := RETURN ASCII_SPACE return_value body_item_separator

return_value :=
    literal
  | local_reference
  | one_level_string_length_result

local_reference := identifier
  # semantic: an earlier same-function let or var

one_level_string_length_result :=
    String_literal "." "length"
  | String_literal "." "length" horizontal_ws* "(" horizontal_ws* ")"

literal := existing Nil | Boolean | integer | String
body_item_separator := LF | semicolon | adjacent line_comment
horizontal_ws := ASCII space | TAB
```

Exactly one ASCII space follows `return`. A TAB, two spaces, trailing
horizontal whitespace before the separator, or any value outside the closed
subset is rejected. The existing member-call adjacency, whitespace, Ring
override, capability, arity, byte-count, and `INT32_MAX` rules remain exact.
`return()` remains a malformed bare return. `return helper()` and unknown,
parameter, read-before, or cross-function identifiers remain rejected and do
not open ordinary-call results or parameter body references.

Option A preserves slot-specific type policies and the source runtime type:

- literals and locals use the established Modern literal-flow or declared-local
  type and the current `can_assign_from?` relation;
- an annotated local is checked using its declared type, while an unannotated
  local uses its latest preceding literal-flow type;
- a String `length` result retains M8's exact `Int32` or omitted-`Object`
  containment instead of inheriting broad numeric assignability;
- no return-site cast or conversion is inserted. The source value is lowered
  unchanged; the declared return type is checking and function metadata only.

This deliberately rejects Option B's broad member-result assignability and
Option C's new declared-type conversion semantics. Current Nil assignability
remains implementation truth for the supported declared contracts, not a new
general nullability promise.

A frozen Modern value-return wrapper owns the reserved keyword, returned
value, separator, source parts, and the span from `return` through the value.
It lowers the original value exactly once through the existing literal, local,
or consumed member-result lowering and wraps it in the existing return node.
Nil emits `RETURN RNIL`; every other accepted value uses one SSA destination
and `RETURN Rn`. Consumed member results reuse the return value register and do
not allocate the dormant standalone M7 destination. Existing dead-tail
elimination removes all later runtime instructions, registers, and constants,
but the complete unreachable tail is still parsed and preflighted. A helper
return exits only that helper; a main or custom-entry return ends normally with
host status zero. No opcode, bytecode schema, assembler, VM, Ring, FFI, native,
formatter, or decompiler change is authorized.

Two new diagnostics are exact:

```text
invalid Modern function body: expected a separator (LF, semicolon, or line comment) after returned value
cannot return Modern value of type ACTUAL from function "NAME" with declared return type EXPECTED
```

The separator diagnostic owns the first offending token, with a zero-width EOF
span; CR and CRLF retain their existing full-span diagnostic. A type mismatch
owns the complete returned-value span: the full literal, local identifier, or
member expression through its name or closing parenthesis. All failures use
status 2, byte-empty stdout, and exactly one source-attributed stderr line.
Existing member capability, override, arity, range, literal, and overflow
diagnostics retain precedence before return-contract mismatch.

The transaction order remains: parse the complete document including dead
tails and later declarations; run source-ordered local and Ring-independent
return checks; load Rings; preflight declaration collisions; preflight calls,
member capability, and returned members in source order; then lower, optimize,
and publish output. No failed source may partially mutate a unit, symbol table,
constant table, assembly, artifact, application output, or filesystem output.

Primary executable acceptance migrates fixture 0082 into the local
read-before boundary, adds 0083 for literal/local/member value returns and
helper/main dead-tail behavior with exact output
`helper-before\nmain-after-helper\n`, adds 0084 for the exact declared-return
mismatch, and adds 0085 to keep an ordinary-call result rejected. Focused RSpec
owns the supported-type/value matrix, omitted contracts, Nil, annotated versus
flow locals, M8 containment, immutable source metadata, separators and spans,
scope, one-time evaluation, register ownership, dead-tail preflight,
transactionality, and all exclusions. EX-001 bare-return behavior must remain
byte-identical. OR-045, EX-003, PL-005, parameter references, call-result
production/consumption, general expressions, and later rows remain closed.


### One-level Modern same-document call results for Dab 0.0.64

The owner selected EX-003 Option A. A same-document ordinary call may now
produce a value only when it is consumed as the complete existing
`return` value or as one argument of one existing outer ordinary call. This
opens one call-result edge without admitting a general expression tree.

The closed additions are:

```text
call_result_return := RETURN ASCII_SPACE direct_call body_item_separator
call_result_argument := direct_call
  # only in one existing outer ordinary-call argument slot
```

The inner producer is an existing same-document direct call. Its arguments
remain the already-approved literal, earlier-local, and one-level approved
String-literal member-result subset. The consumers are the enclosing return,
an existing same-document ordinary call, unary `print`, and the approved unary
`puts` capability. The inner producer cannot itself consume another ordinary
call result. Call-result bindings, reassignment, operators, interpolation,
parenthesized general expressions, member receivers or chaining, and parameter
body references remain rejected. PL-005 remains a separate executable ladder
row and its canonical source is not consumed by EX-003 fixtures.

The static result type comes only from the producer declaration's return
metadata. An omitted return contract means `Object`. A result is accepted only
when its type exactly equals the consumer slot type or the consumer slot is
`Object`. No cast, conversion, numeric widening, broad `can_assign_from?`, or
flow narrowing is performed. In particular, an omitted-`Object` producer
cannot satisfy a `String`, integer, Boolean, or other concrete consumer. This
row trusts the existing declared metadata and does not add return-path
completeness analysis: the already-accepted bare-return and fallthrough
behavior of a declared producer is unchanged. Stronger path completeness is
deferred rather than inferred here.

Standalone calls remain byte-for-byte `CALL RNIL`. A consumed producer is
evaluated exactly once into the destination owned by its consumer. A return
form emits `CALL Rn` followed by `RETURN Rn`; an argument form emits `CALL Rn`
followed by the existing outer `CALL RNIL ... Rn` or
`SYSCALL RNIL ... Rn`. Producer arguments and outer arguments retain
left-to-right evaluation and deterministic register ownership. Existing self
and mutual recursion remain permitted; no termination analysis is added.

Preflight remains transactional. After complete-document parsing and existing
Ring-independent local/return validation, an outer call validates target and
arity before its arguments. Arguments are then checked left-to-right. For a
call-result argument, validate the inner same-document target, inner arity,
inner arguments, result metadata, and finally the consumer type. Declaration
collisions, Ring loading, unreachable-tail validation, lowering, optimization,
and publication retain their established order. Every failure has status 2,
byte-empty stdout, one deterministic source-attributed diagnostic, and no
partial unit, assembly, artifact, filesystem, or application output.

Existing target diagnostics retain the callable-name span; arity diagnostics
retain the complete affected call span; inner argument diagnostics retain the
inner argument span; and a result/consumer mismatch owns the complete inner
call expression. Existing messages remain unchanged wherever their inputs were
already accepted or rejected. No opcode, bytecode schema, assembler, VM,
native, Ring, FFI, formatter, decompiler, or trusted-local-input boundary
change is authorized.

Primary acceptance migrates fixture 0085 from its call-result rejection into a
non-PL-005 same-document produced-and-returned result, locking `CALL Rn` then
`RETURN Rn`. A separate sequential noncanonical fixture proves one-level
argument consumption, exactly-once evaluation, source order, register reuse,
and native output. Focused RSpec must preserve standalone `CALL RNIL` and cover
explicit versus omitted metadata, exact/Object containment, target/arity/type
precedence, recursion, dead-tail transactionality, diagnostics and spans,
deterministic repeated assembly/artifacts, and every excluded deeper form.

### Bounded Modern String interpolation for Dab 0.0.66

The owner selected IN-013 Option A. Simple Modern String interpolation accepts
only an exact local-name splice:

```text
interpolated_string := '"' text_segment splice
  (text_segment splice)* text_segment '"'
splice := '#{' IDENTIFIER '}'
```

There is no whitespace, comment, suffix, punctuation, member, call, literal,
operator, parenthesis, nested interpolation, or other expression inside a
splice. Reserved word tokens are not identifiers. Raw `#{` activates the
form; exact `\#{` remains literal text. Existing escape decoding, strict UTF-8,
NUL rejection, single-line rule, and left-to-right backslash parity remain
unchanged. Decoded escapes are never rescanned for interpolation. Text segments
may be empty, and multiple, adjacent, and repeated splices are accepted.

A splice name must resolve at that exact source point to an earlier,
declaration-point-visible `let` or `var` in the same function whose latest
preceding source-ordered value is proven exactly `String`. Parameters,
read-before-use and cross-function names, `nil`, non-String values, literals,
calls, members, operators, parentheses, and nested/general expressions remain
rejected. Eligibility follows latest-write flow rather than only a declared
type: an `Object` local with a latest proven String is eligible, while a
declared `String` whose latest value is `nil` or non-String is not. A
reassignment interpolation reads the prior value before recording the new
exact-String result.

The result type is exactly `String`. Composition is identity-only: there is no
`to_s`, coercion, nil spelling, user dispatch, or conversion failure. Each
splice occurrence is read exactly once in source order. The form is admitted
only in existing String-literal value slots: standalone body value, `let` or
`var` initializer, local reassignment RHS, direct-call argument, and value
return. Interpolated member receivers remain closed.

Lowering uses a dedicated frozen interpolation wrapper and dedicated
exact-String node. Preserve the full literal span plus source parts for quotes,
decoded text segments, each opener, identifier, and closer. Ignore empty text
segments; a lone splice may reuse its String value; otherwise append nonempty
components left-to-right using the existing String `+` operation. Allocate one
result register per actual append, add only nonempty decoded text to literal
data, emit no `to_s`, and do not constant-fold or propagate splice locals.
Static folding remains IN-014. No opcode, bytecode schema, assembler, VM,
native class, Ring, FFI, formatter, decompiler, or trust-boundary change is
authorized.

The dedicated diagnostic families are:

- `invalid Modern String interpolation: expected an ASCII local identifier immediately after "#{"`
- `invalid Modern String interpolation: expected "}" immediately after local identifier`
- `unknown Modern interpolation local "NAME"; expected an earlier same-function local binding`
- `unsupported Modern interpolation value "NAME": function parameters are not part of simple interpolation`
- `cannot interpolate Modern local "NAME" of type ACTUAL; simple interpolation requires exact String`

Structural scanner errors precede name and type checks; name visibility
precedes type; interpolation failures precede enclosing call/return/type
errors. Existing invalid-escape, UTF-8, NUL, LF, CR/CRLF, and unterminated
String diagnostics retain byte-local precedence. Present tokens own their
half-open spans and EOF is zero-width. Parse and validate the complete document,
then perform source-ordered local visibility/latest-flow interpolation checks
before Ring I/O; preserve existing post-Ring name/call/member preflight; lower
only after all checks succeed. Failed input publishes no partial unit,
constant/register state, assembly, artifact, application output, or filesystem
output.

Compatibility is additive only for formerly reserved raw `#{` sources that
match this exact contract. Every previously accepted Modern and Legacy source
retains its meaning and assembly. Exact `\#{` retains literal `#{` bytes and
canonical rendering. Malformed forms remain rejected with the dedicated
diagnostics. Fixture 0025 migrates to unknown/read-before-local evidence;
fixture 0090 proves multiple/repeated String-local splices and runtime
composition; fixture 0091 proves latest-flow non-String rejection. EX-004,
PL-006, IN-014, EX-011 through EX-013, conversion, nesting, general
expressions, and all later rows remain separate and closed.

### Modern parameter references for Dab 0.0.67

EX-004 treats every declared function parameter as an immutable typed binding
created at function entry and visible throughout the complete flat body of its
own function. Parameter-list order continues to define ABI indexes and
`LOAD_ARG` order, not visibility. Existing duplicate-parameter and
parameter/local collision diagnostics prevent shadowing; identical spellings
in separate functions remain independent.

An exact bare parameter identifier is accepted only where an earlier local
reference is already an atomic value: an existing direct-call argument
(including unary `print`, approved unary `puts`, and a permitted one-level
producer argument), the complete bounded value-return slot, and an IN-013
identifier splice. Interpolation accepts only a parameter declared exactly
`String`. Standalone identifier body items, `let`/`var` initializer and local
write RHS positions, parameter assignment, member receivers or arguments,
call targets, parentheses, operators, deeper nesting, defaults, blocks,
capture, and general expressions remain rejected.

Resolution reuses the existing immutable local-reference wrapper and lowers to
the function-entry parameter definition produced by `ConvertArgToLocalvar`.
Earlier `let`/`var` bindings are resolved first, then the enclosing function's
parameters; the existing collision rule keeps this unambiguous. Each used
parameter retains its declared `DabType`, stable SSA value, register, source
span, and declaration-order load. No cast, conversion, coercion, extra
evaluation, opcode, schema, assembler, VM, Ring, FFI, formatter, decompiler, or
trust-boundary change is authorized.

Same-document call and return checks use the parameter's declared type through
the already established `DabType#can_assign_from?` policies. Interpolation is
intentionally stricter and identity-only: only exact declared `String` is
accepted, and every other parameter type receives:

`cannot interpolate Modern parameter "NAME" of type ACTUAL; simple interpolation requires exact String`

The diagnostic owns the full splice identifier span. Unknown, read-before, and
cross-function identifiers retain the generic Modern fallback in admitted
call/return shapes. Existing call and return mismatch messages and reference
spans remain unchanged.

Complete-document structural parsing and source-ordered local, reference,
interpolation, and return validation still precede Ring I/O. Existing
post-Ring declaration and call preflight completes before any declaration is
lowered. Arity precedes argument checks, arguments remain left-to-right, dead
tails are validated before removal, and failure publishes no partial unit,
assembly, artifact, application output, or filesystem output.

Compatibility is additive only for these bounded parameter-reference shapes;
all previously accepted Modern and Legacy sources retain their assembly and
runtime meaning. Primary acceptance uses noncanonical fixtures 0092 and 0093
for runtime reference coverage and non-String interpolation rejection. The
canonical PL-006 program may become executable by composition, but its source,
fixture, completion, and planned VERSION 0.0.68 remain reserved for the later
PL-006 integration row.

### Bounded static Modern String interpolation folding for Dab 0.0.69

IN-014 folds only an already accepted IN-013 interpolation whose complete
value is statically resolvable from source-ordered String provenance. A splice
qualifies only when its precise SSA setter recursively contains an exact
decoded String literal or another wholly static dedicated Modern
interpolation. This includes immutable literal-origin `let`, the latest
preceding literal or static-interpolation write to `var`, self-read
reassignment against its prior version, chained static interpolations, and
repeated references. Source/declaration order is authoritative; decoded bytes
are concatenated exactly once and never rescanned.

Parameters never qualify, even when a particular caller passes a literal.
Likewise, a local whose provenance contains a parameter or any other runtime
value vetoes folding of the whole interpolation. There is no partial folding,
interprocedural specialization, conversion, coercion, `to_s`, new type rule,
or new diagnostic. A lone-splice interpolation remains its existing identity
operation and is not folded. Every nonqualifying interpolation must retain its
current assembly and artifact bytes.

Folding is owned only by the dedicated Modern interpolation node after SSA
has made the exact latest setter explicit and before its append tree lowers to
ordinary String `+` calls. It must not extend generic `FoldConstant` or
`DabNodeOperator`; general literal-expression folding remains immutable
EX-005 after the operator and precedence contracts. The resolver follows only
dedicated interpolation/append/literal provenance, memoizes resolved values,
checks accumulated byte lengths, and fails closed to the unchanged runtime
form when it cannot resolve safely.

A composed static interpolation must preserve its observable runtime
representation. `LOAD_STRING` creates `LiteralString`, while the existing
String `+` operation creates `DynamicString`, and a consumer loaded through a
Ring can observe `result.class`. Replacing the whole interpolation with one
literal would therefore be an incompatible semantic change. Instead, IN-014
coalesces the resolved bytes into exactly one existing dedicated append:

```text
"" + FOLDED_BYTES
```

The retained append materializes the same `DynamicString` class as the
current composed interpolation while removing the component reads and all
other pure appends. If a later change requires removing this final append, it
needs a separate semantic decision; IN-014 does not authorize it.

The original frozen interpolation wrapper, consumed state, full source span,
and complete source parts remain authoritative. Synthetic empty/folded child
literals receive no misleading component attribution. Parsing and all
complete-document local, parameter, interpolation, return, Ring, declaration,
and call preflight retain their established ordering and diagnostics before
optimization. Invalid dead tails still reject; valid dead tails may be
removed by existing optimization without creating a new reachability rule.

For each qualifying composed wrapper, the String `+` count becomes exactly
one, never zero. Existing SSA and constant cleanup may remove component local
reads, unused literal definitions, registers, moves, and dead data. Runtime
parameter controls, including PL-006 fixture 0094, remain byte-identical.
Fixture 0090 receives a regenerated golden assembly with unchanged native
output, while a new sequential integration fixture covers latest writes,
self-read, static chains, repeated references, consumers, dead-tail behavior,
and the one-materializer representation contract. Focused tests must also
prove the Ring-visible `DynamicString` class and lone-splice identity.

This decision changes optimization only; accepted source syntax, diagnostics,
runtime bytes, trusted-local-input boundary, opcode/schema, assembler, VM,
native classes, Rings, FFI, formatter, and decompiler remain unchanged.
EX-005, EX-011 through EX-013, broader interpolation or nesting, operators,
parentheses, general expressions, control flow, local-RHS expansion, new
call/member forms, PL-007, and all later rows remain separate and closed.

### Bounded structured Modern if-else for Dab 0.0.70

OR-046 adds a contextual structured `if` statement without globally reserving
`if` or `else`. The Modern scanner continues to emit both spellings as ordinary
identifiers, preserving declarations and direct calls named `if` or `else`.
At a function-body item boundary, exact lowercase `if` begins structure only
when followed immediately by exactly one ASCII space; `if(...)` remains a
direct call. Exact lowercase `else` is structural only for the currently open
`if` when immediately followed by an established separator; call-shaped
`else(...)` remains a call. Existing globally reserved `end` closes the nearest
open structure.

The bounded grammar is:

```text
if_statement := "if" " " condition separator branch_items
                ["else" separator branch_items]
                "end" separator
condition    := "true" | "false" | earlier_boolean_reference
separator    := LF | ";" | adjacent_line_comment
branch_items := zero or more permitted existing body items or if_statement
```

An `earlier_boolean_reference` is a bare same-function Boolean parameter or an
earlier local whose exact source-ordered flow type at the `if` is Boolean. The
latest preceding write is authoritative; a broader declaration or a latest
`nil`/non-Boolean value does not qualify. The condition grammar admits no
truthiness, call or member result, interpolation, parentheses, unary/binary or
logical operator, general expression, conversion, or coercion. The condition
is evaluated exactly once. A dynamic Boolean lowers through one existing
conditional jump; literal branches may be removed only after complete parsing
and preflight have validated both sides.

`else` is optional. Either branch may be empty, nested `if` statements are
accepted, and `else`/`end` belong to the nearest unmatched `if`. Permitted
branch items are the already accepted literal/value statements, direct calls,
literal-member calls, bare or bounded value returns, and nested bounded
conditionals. Existing reads of incoming parameters or locals remain available
only in their already accepted call, return, and interpolation positions.

Every `let`, `var`, and local reassignment inside either branch is rejected,
including nested, statically unselected, post-return, and otherwise dead code.
This is a deliberate semantic boundary: the environment after the conditional
is exactly its incoming environment. OR-046 defines no branch-local visibility,
shadowing, collision, definite-assignment, mutable flow merge, type merge, SSA
setter merge, or phi policy. Existing backend phi capability is implementation
evidence only and must not be exposed by this row.

Return retains its current meaning. An absent `else` or a nonreturning branch
falls through to the following body item. If both branches return, following
items are unreachable at runtime but remain subject to complete-document
structural and semantic validation before optimization.

The dedicated diagnostics are:

- `invalid Modern if statement: expected exactly one ASCII space after "if"`
- `invalid Modern if condition: expected true, false, or an earlier Boolean parameter/local`
- `invalid Modern if statement: expected a separator (LF, semicolon, or line comment) after condition`
- `invalid Modern else clause: expected a separator (LF, semicolon, or line comment) after "else"`
- `invalid Modern if statement: expected a separator (LF, semicolon, or line comment) after closing "end"`
- `unexpected Modern "else": no open if statement`
- `unexpected Modern "else": if statement already has an else branch`
- `unterminated Modern if statement: expected closing "end"`
- `Modern if branches do not yet support local bindings`
- `Modern if branches do not yet support local reassignment`

Unsupported conditions own the complete attempted condition token or form;
dangling or duplicate `else` and extra `end` own their keyword; branch binding
and write errors own the initiating keyword or assignment target; separator
errors own the first invalid token; CR and CRLF retain their complete existing
separator-token diagnostic; and a missing closing `end` at EOF owns a
zero-width EOF span. All frontend failures remain status 2 with empty stdout,
one deterministic source-attributed line, and no partial unit, assembly,
artifact, application output, or filesystem publication.

Full-document structure is parsed recursively before source-ordered local,
condition, return, and interpolation preflight. Every branch and dead tail is
validated. Lower Rings then load, existing declaration/call/member preflight
completes, and only then may declarations lower. The frozen Modern wrapper owns
the contextual tokens, separators, frozen branch items, full span, and source
parts. It lowers the condition once and maps each branch to `DabNodeTreeBlock`
inside the existing `DabNodeIf`; generic conditional IR, SSA/phi processing,
optimizer policy, `JMP_IF`, assembler, VM, native code, Rings, FFI, formatter,
and decompiler remain unchanged.

All previously accepted Modern and Legacy source retains its meaning,
including callable names and call-shaped uses of `if` and `else`. Canonical
PL-007 remains a separate integration fixture. OR-047 `elsif`, OR-048 `unless`,
OR-049 postfix guards, loops, branch bindings/writes, truthiness, operators,
general expressions, classes, blocks, closures, native/schema work, and later
rows remain separate and closed.

### Bounded contextual Modern elsif for Dab 0.0.72

OR-047 extends the bounded OR-046 conditional with zero or more contextual
`elsif` clauses. The scanner continues to emit lowercase `elsif` as an ordinary
identifier, preserving declarations, suffixed callable names, and current
direct-call forms including `elsif(...)` and the accepted horizontal-space call
shape. At a branch-item boundary, clause-shaped lowercase `elsif` is structural
only for the nearest open conditional chain, or receives the dedicated dangling
clause diagnostic when no such chain exists.

```text
if_chain     := "if" " " condition separator branch_items
                elsif_clause*
                ["else" separator branch_items]
                "end" separator
elsif_clause := "elsif" " " condition separator branch_items
```

Every `elsif` requires exactly one ASCII space. Conditions, separators,
indentation, CR/CRLF handling, Boolean latest-flow rules, permitted branch
items, returns, fallthrough, and complete dead/unselected validation are exactly
those of OR-046. One or arbitrarily many clauses are accepted, each body may be
empty, and the final `else` remains optional. `elsif`, `else`, and `end` attach
to the nearest unmatched chain regardless of indentation. `elsif` after the
final `else` is misordered; a clause after a completed chain is dangling.

Every `let`, `var`, and recognized earlier-local reassignment remains rejected
in every initial, `elsif`, or `else` body, including nested, post-return, and
statically unselected content. Each clause therefore sees the identical
incoming environment and the environment after the chain remains unchanged.
OR-047 defines no branch scope, definite assignment, flow/type merge, setter
merge, or phi behavior.

Conditions are evaluated once each in source order. Evaluation stops after the
first true condition; later conditions and bodies do not run. The final `else`
runs only when all conditions are false, and an absent `else` falls through.
Literal conditions may optimize only after the complete chain has passed every
structural and semantic preflight. A chain with N dynamic conditions emits N
source-ordered existing conditional jumps, with every later jump reachable only
from the preceding false arm.

The new diagnostics are:

- `invalid Modern elsif clause: expected exactly one ASCII space after "elsif"`
- `invalid Modern elsif condition: expected true, false, or an earlier Boolean parameter/local`
- `invalid Modern elsif clause: expected a separator (LF, semicolon, or line comment) after condition`
- `unexpected Modern "elsif": no open if statement`
- `unexpected Modern "elsif": if statement already has an else branch`

Keyword and ordering errors own the full `elsif` token; semantic reference
errors own the identifier; unsupported conditions own the complete attempted
form; separator errors own the first invalid token; CR/CRLF retain their
complete existing separator-token diagnostic; and missing tokens at EOF remain
zero-width. Existing if/else/end, branch-binding/write, status, stdout,
single-diagnostic, and zero-publication contracts remain unchanged.

Frontend source ownership uses one frozen `DabModernBootstrapIfStatement` chain
and ordered frozen per-clause values holding each exact `elsif` token, space,
condition, separator, body, source parts, and half-open clause span. The shared
closing `end` and final separator belong only to the outer chain. Lowering builds
the false arm tail-to-head from the optional final else and reversed clauses,
using only existing `DabNodeTreeBlock` and nested `DabNodeIf`, then attaches that
tail to the initial condition. No backend chain node, opcode, schema, VM branch,
formatter, or decompiler feature is introduced.

The complete document is parsed recursively before Ring-independent local,
condition, return, interpolation, and type preflight across every clause. Lower
Rings then load and existing declaration/call/member checks cover every live or
dead clause before any declaration lowers. Failure publishes no partial unit,
constants, assembly, artifact, application output, Ring, or filesystem output.

Zero-clause OR-046 sources and fixtures, accepted callable/declaration/call
shapes, and Legacy behavior remain byte-compatible. OR-048 `unless`, OR-049
postfix guards, PL-008, loops, branch writes/flow/phi, truthiness, general
expressions/operators, classes/blocks/closures, new call/member forms,
native/schema/Ring/FFI work, and later rows remain separate and closed.

### Bounded contextual Modern unless for Dab 0.0.73

OR-048 adds a contextual block `unless` statement while preserving `unless` as
an ordinary scanner identifier. Declarations and callable spellings named
`unless`, `unless?`, or `unless!`, plus current direct-call forms including
`unless(...)` and the accepted horizontal-space call shape, remain valid.
At a function-body item boundary, exact lowercase `unless` begins structure
only when it is not a parenthesized direct call and is followed immediately by
exactly one ASCII space.

The owner selected Option A: block `unless` is permanently a two-arm inverted
conditional and does not accept `elsif`. This matches Ruby's block grammar and
keeps OR-048 from expanding the already separate OR-047 conditional-chain
surface.

```text
unless_statement := "unless" " " condition separator branch_items
                    ["else" separator branch_items]
                    "end" separator
condition        := "true" | "false" | earlier_boolean_reference
separator        := LF | ";" | adjacent_line_comment
branch_items     := zero or more permitted existing body items,
                    if_chain, or unless_statement
```

Conditions inherit OR-046 exactly: a Boolean literal, an exact-Boolean
parameter, or an earlier same-function local whose latest preceding
source-ordered flow value is Boolean. No truthiness, `nil`, String or numeric
condition, call/member result, interpolation, parentheses, unary/binary or
logical operator, conversion, coercion, or general expression is admitted.
The condition is evaluated exactly once.

`else` is optional and either arm may be empty. Nested `if`/`elsif` chains and
nested `unless` statements are accepted; `else` and `end` attach to the nearest
unmatched structure regardless of indentation. Clause-shaped `elsif` in an
open `unless` is rejected with:

```text
unexpected Modern "elsif": unless statement does not support elsif clauses
```

An `elsif(...)` call remains a call where current call syntax applies; OR-048
does not globally reserve `elsif` or `unless`.

Permitted arm items remain the established literal/value statements, direct
calls, literal-member calls, bare or bounded value returns, and nested bounded
conditionals. Every `let`, `var`, and recognized earlier-local reassignment is
rejected in both arms, including nested, statically unselected, post-return,
and otherwise dead content. Therefore each arm sees the identical incoming
environment and the environment after `unless` remains unchanged. OR-048
defines no branch scope, shadowing, definite assignment, flow/type merge,
setter merge, or phi behavior.

Return and fallthrough behavior is unchanged. The `unless` body runs when the
condition is false. The optional `else` body runs when it is true; without an
`else`, a true condition falls through. Following runtime-dead items and every
unselected arm remain subject to complete structural and semantic validation.

The dedicated diagnostics are:

- `invalid Modern unless statement: expected exactly one ASCII space after "unless"`
- `invalid Modern unless condition: expected true, false, or an earlier Boolean parameter/local`
- `invalid Modern unless statement: expected a separator (LF, semicolon, or line comment) after condition`
- `invalid Modern else clause: expected a separator (LF, semicolon, or line comment) after "else"`
- `invalid Modern unless statement: expected a separator (LF, semicolon, or line comment) after closing "end"`
- `unexpected Modern "else": unless statement already has an else branch`
- `unexpected Modern "elsif": unless statement does not support elsif clauses`
- `unterminated Modern unless statement: expected closing "end"`
- `Modern unless branches do not yet support local bindings`
- `Modern unless branches do not yet support local reassignment`

Keyword and clause-order errors own the full keyword; semantic reference errors
own the identifier; unsupported conditions own the complete attempted form;
spacing and separator failures own the first offending byte or token; CR and
CRLF retain their complete existing separator-token diagnostic; binding/write
failures own the initiating keyword or assignment target; and a missing token
at EOF owns a zero-width EOF span. Frontend failure remains status 2 with empty
stdout, one deterministic source-attributed diagnostic, and no partial unit,
constants, assembly, artifact, application output, Ring, or filesystem output.

The complete document is parsed recursively before source-ordered
Ring-independent local, condition, return, interpolation, and type preflight.
Every unselected arm, nested structure, and dead tail is validated. Lower Rings
then load, existing declaration/call/member preflight covers all arms, and only
then may any declaration lower.

A frozen frontend `DabModernBootstrapUnlessStatement` owns the exact keyword,
space, condition, separators, frozen arms, closing `end`, full half-open span,
and source parts. Lowering maps each arm to `DabNodeTreeBlock` and constructs the
existing conditional as:

```text
DabNodeIf(condition, else_body_or_empty_block, unless_body)
```

Swapping arms preserves exactly-once evaluation without introducing logical
`not`, a backend `unless` node, new IR, opcode, schema, assembler, VM, native,
Ring, FFI, formatter, or decompiler behavior. Literal-condition optimization
may occur only after complete parsing and preflight.

All previously accepted Modern and Legacy sources retain their meaning,
including callable/declaration/direct-call forms named `unless`. Existing
fixtures 0096 through 0098 remain byte-compatible. OR-049 postfix guards,
PL-008, loops, truthiness, general expressions/operators, branch bindings and
writes, flow/phi semantics, classes/blocks/closures, new call/member forms,
native/schema work, and later rows remain separate and closed.

### Bounded Modern postfix if and unless for Dab 0.0.74

OR-049 adds one contextual postfix `if` or `unless` guard to every established
nonbinding simple Modern body item. The owner selected guarded-item Option B
and repetition policy 1. The scanner continues to emit `if` and `unless` as
ordinary identifiers, preserving declarations, suffixed callable names,
immediate and accepted spaced direct-call forms, member names, interpolation
references, strings, and comments.

```text
postfix_guarded_item := guardable_simple_item " " guard_keyword " " condition separator
guard_keyword       := "if" | "unless"
condition           := "true" | "false" | earlier_boolean_reference
separator           := LF | ";" | adjacent_line_comment
```

A `guardable_simple_item` is exactly one already accepted nonbinding simple
body item from the OR-046 branch set:

- an established literal or value statement;
- an established direct-call statement, including same-document calls,
  `print`, and approved `puts` forms;
- an established literal-member call statement;
- a bare `return`; or
- an established bounded value return.

OR-049 does not add a new value, call, member, argument, result, return, or
expression form. A completed structured `if`/`elsif`/`unless`, `let`, `var`,
recognized reassignment, unknown assignment-shaped text, or any other body item
is not guardable. In particular, `end if condition` and `end unless condition`
remain rejected by the existing closing-`end` separator boundary.

Contextual recognition occurs only after one complete eligible item and exactly
one ASCII space on the same physical statement line. The keyword is followed
by exactly one ASCII space. Zero, multiple, or TAB spacing is rejected. LF, a
semicolon, or a preceding adjacent line comment already ends the item and
therefore cannot begin its postfix guard. The condition requires its own
immediate established LF, semicolon, or adjacent `#`/`//` line-comment
separator; EOF never terminates it implicitly. Existing line-start ASCII-space
indentation remains nonsemantic, TAB indentation remains rejected, and CR/CRLF
outside comments retain their complete existing separator diagnostic.

Direct-call and return precedence remains source compatible. `return if(flag)`
continues to be a bounded value return whose value is the direct call named
`if`; it is not a bare return with a postfix guard. Likewise, `if(...)`,
`unless(...)`, and accepted horizontal-space call forms remain calls wherever
the current item parser already owns them. Strings, comments, interpolation
names, and member names never trigger structural postfix recognition.

Conditions inherit OR-046 exactly: a Boolean literal, an exact-Boolean
parameter, or an earlier same-function local whose latest preceding
source-ordered flow value is Boolean. No truthiness, `nil`, String or numeric
condition, call/member result, interpolation, parentheses, unary/binary or
logical operator, conversion, coercion, or general expression is admitted.

Exactly one postfix guard is allowed. A second same-keyword or mixed guard,
including `item if first unless second`, is rejected. OR-049 defines no
right-nested, Ruby-like, or source-order chaining semantics.

Evaluation is condition-first. The condition is evaluated exactly once. For
postfix `if`, a true condition evaluates the guarded item; for postfix
`unless`, a false condition evaluates it. Only after selection are the guarded
item and any call receiver/arguments evaluated, in their existing order. A
skipped item produces no item value, call/member/argument side effect, output,
or return, and execution falls through. A selected bare or value return retains
its existing function-exit behavior. Expanded multi-argument `print` nodes and
every other multi-node representation of one guarded item stay entirely inside
the selected branch.

The dedicated diagnostics are:

- `invalid Modern postfix guard: expected exactly one ASCII space before "if" or "unless"`
- `invalid Modern postfix if guard: expected exactly one ASCII space after "if"`
- `invalid Modern postfix unless guard: expected exactly one ASCII space after "unless"`
- `invalid Modern postfix if condition: expected true, false, or an earlier Boolean parameter/local`
- `invalid Modern postfix unless condition: expected true, false, or an earlier Boolean parameter/local`
- `invalid Modern postfix if guard: expected a separator (LF, semicolon, or line comment) after condition`
- `invalid Modern postfix unless guard: expected a separator (LF, semicolon, or line comment) after condition`
- `unexpected Modern postfix guard: chained postfix guards are not supported`

Unsupported condition forms own the complete attempted form; semantic
references own their identifier; spacing errors own the first offending gap or
token; CR/CRLF own their complete token; a second guard owns its keyword; and a
missing condition or separator at EOF owns a zero-width EOF span. Ineligible
target forms retain the diagnostic and span of the parser boundary that already
rejects their suffix; OR-049 does not reinterpret them as guardable items.

The complete document is parsed before semantic preflight. Ring-independent
guard-condition, local, return, interpolation, and type checks cover every
guarded item, including statically skipped, post-return, and otherwise dead
content. Lower Rings load only after those checks. Existing recursive
declaration/call/member/arity/result preflight then validates every guarded
item, even behind a literal-skipped guard, before any declaration lowers.
Failure remains status 2, empty stdout, one deterministic source-attributed
diagnostic, and no partial unit, constants, assembly, artifact, application
output, Ring, or filesystem publication.

A frozen frontend postfix wrapper owns the complete guarded item, exact spaces,
keyword, condition, final separator, half-open full span, and source parts. It
lowers solely through existing `DabNodeIf` and `DabNodeTreeBlock`:

```text
postfix if     -> DabNodeIf(condition, guarded_item_block, empty_block)
postfix unless -> DabNodeIf(condition, empty_block, guarded_item_block)
```

No logical `not`, backend postfix node, opcode, schema, assembler, VM, native,
Ring, FFI, formatter, or decompiler behavior is introduced. Literal-condition
optimization may occur only after complete parsing and preflight.

All previously accepted Modern and Legacy sources retain their meaning.
Fixtures 0096 through 0099 remain byte-compatible. Canonical PL-008 remains a
separate integration fixture. Loops, break/next, branch bindings and writes,
flow/phi semantics, truthiness, general expressions/operators, structured-item
suffixing, classes/blocks/closures, new call/member forms, backend/native/schema
work, OR-050+, and later rows remain separate and closed.

### Bounded structured Modern while for Dab 0.0.76

OR-050 adds one contextual structured `while ... end` form without opening
loop-local bindings, reassignment, truthiness, general expressions, or new
backend behavior. The scanner continues to emit `while` as an ordinary
identifier, preserving declarations, local/interpolation names, suffixed
callable names, immediate and accepted spaced direct calls, member names,
strings, and comments.

```text
while_statement := "while" " " condition separator loop_items
                   "end" separator
condition       := "true" | "false" | earlier_boolean_reference
separator       := LF | ";" | adjacent_line_comment
```

Contextual structure is recognized only at a body-item boundary for exact
lowercase `while` followed by exactly one ASCII space and a non-call-shaped
condition. Existing `while(...)`, accepted `while (...)`, `while?`, `while!`,
binding/interpolation names, recognized reassignment targets, and
`return while(...)` retain their existing meanings. TAB, missing or multiple
spaces reject. The condition requires its immediate established LF, semicolon,
or adjacent `#`/`//` line-comment separator. Existing indentation, comment,
CR/CRLF, closing-`end`, and EOF rules remain unchanged; nearest unmatched
structure, not indentation, owns `end`.

Conditions inherit OR-046 exactly: a Boolean literal, an exact-Boolean
parameter, or an earlier same-function local whose latest preceding
source-ordered flow value is Boolean. No truthiness, `nil`, String or numeric
condition, call/member result, interpolation, parentheses, unary/binary or
logical operator, conversion, coercion, or general expression is admitted.

The condition is evaluated exactly once before each possible iteration. False
falls through without evaluating the body. True evaluates the complete body in
its existing source order and, after normal fallthrough, returns to reevaluate
the condition. A selected `return` exits the function immediately. Literal
`false` therefore performs zero iterations; literal `true` without an exiting
return is intentionally nonterminating. Empty and nested loops are accepted,
as are existing nonbinding simple items, bounded structured conditionals, and
postfix guards.

Every `let`, `var`, and recognized reassignment anywhere in a loop body is
rejected, including nested, statically unreachable, post-return, and otherwise
dead content. The body and post-loop binding/type environment are therefore
identical to the incoming environment. OR-050 defines no loop-local scope,
shadowing, collision, definite assignment, latest-flow merge, backedge setter,
SSA merge, or semantic phi policy. PL-009 separately owns the canonical finite
loop that reassigns its Boolean guard and must decide that write/backedge
contract.

Dedicated diagnostics are:

- `invalid Modern while statement: expected exactly one ASCII space after "while"`
- `invalid Modern while condition: expected true, false, or an earlier Boolean parameter/local`
- `invalid Modern while statement: expected a separator (LF, semicolon, or line comment) after condition`
- `invalid Modern while statement: expected a separator (LF, semicolon, or line comment) after closing "end"`
- `unterminated Modern while statement: expected closing "end"`
- `Modern while bodies do not yet support local bindings`
- `Modern while bodies do not yet support local reassignment`

Unsupported condition forms own the complete attempted form; semantic
references own the identifier; spacing/separator errors own the first offending
token; CR/CRLF own their complete token; binding errors own `let`/`var`;
reassignment errors own the target; and a missing token at EOF owns a
zero-width EOF span. The frozen frontend wrapper owns the exact keyword,
space, condition, separators, frozen items, closing `end`, full half-open span,
and source parts; nested items retain their own source attribution.

The complete document and every nested/dead/unreached loop item are parsed
before semantic preflight. Ring-independent local, condition, return,
interpolation, and type checks run recursively before Ring I/O. Existing
declaration/call/member/arity/result preflight then covers every loop body
before any declaration lowers. Failure remains status 2, empty stdout, one
deterministic source-attributed diagnostic, and zero partial unit, constants,
assembly, artifact, application output, Ring, or filesystem publication.

Lowering uses only existing `DabNodeWhile`, tree blocks, conditional jumps,
ordinary jumps, and current SSA/optimization passes. The existing node creates
condition, body, and after blocks; the condition emits the existing `JMP_IF`
and body fallthrough emits the existing backward `JMP`. No new backend node,
opcode, schema, assembler, VM, native, Ring, FFI, formatter, or decompiler
behavior is introduced. Although the VM's generic branch primitive can query
`truthy()`, the bounded Modern frontend exposes only exact Boolean conditions.
Optimization may remove literal-condition structure only after complete
parsing and preflight.

All previously accepted Modern and Legacy sources retain their meaning and
fixtures 0096 through 0101 remain byte-compatible. `break`, `next`, postfix or
other loop sugar, loop bindings/writes/flow/phi semantics, canonical PL-009,
truthiness/general expressions/operators, OR-051+, classes/blocks/closures,
new call/member forms, backend/native/schema work, and later rows remain
separate and closed.

### Immediate Boolean loop-guard reassignment for Dab 0.0.77

PL-009 admits the smallest write surface required by the canonical finite
`while` program. The owner selected Option A on 2026-08-15: an immediate item
of a loop body may reassign only the exact earlier mutable Boolean `var` used
as that loop's condition, and its right-hand side must be the literal `true` or
`false`.

The qualifying reassignment belongs directly to that loop body. It is not
admitted through a nested `if`, `elsif`, or `unless` arm. An auxiliary local,
an immutable `let`, a parameter, an unknown name, or a mutable local other than
the loop's own guard remains ineligible. A nested `while` independently owns
only its own exact guard and does not inherit write authority for an enclosing
guard. A syntactically qualifying reassignment after `return` is still parsed
and type-checked, but remains dead at runtime under existing control-flow
rules.

No nullable or broader assignability rule applies at this slot. Even when a
guard has an explicit Boolean annotation, only the exact Boolean literals
`true` and `false` qualify; `nil`, identifiers, calls, members,
interpolations, parentheses, operators, conversions, and general expressions
remain rejected. An invalid right-hand side uses:

- `invalid Modern while guard reassignment: expected true or false`

The diagnostic owns the complete offending right-hand-side literal or form.
An ineligible target retains the established
`Modern while bodies do not yet support local reassignment` diagnostic on the
full target identifier. Existing binding, condition, separator, CR/CRLF, EOF,
and structural diagnostics and spans remain unchanged.

The complete document, every loop body, every nested structure, and every dead
or unreachable tail must be parsed recursively before semantic preflight.
Malformed later syntax therefore retains precedence over an earlier semantic
write failure, and an invalid loop condition retains its established
condition diagnostic. Ring-independent local, condition, return,
interpolation, type, and guard-write checks finish before Ring I/O. Recursive
call/member/arity/result checks finish after Rings load but before any
declaration lowers. Failure remains status 2, empty stdout, one deterministic
source-attributed diagnostic, and zero partial unit, constants, assembly,
artifact, application output, Ring, or filesystem publication.

On success, the condition reads the current guard value before every possible
iteration. The qualifying body write updates the existing local value seen by
the backward edge, so assigning `false` terminates the next test. Lowering and
SSA use the existing local setter, `DabNodeWhile`, tree blocks, conditional and
ordinary jumps, SSA/backedge processing, and VM instructions. No new backend
node, opcode, schema, assembler, VM, native, Ring, FFI, formatter, or
decompiler behavior is authorized.

This decision does not admit writes through conditional arms, general writes
to earlier mutable locals, loop-local bindings, post-loop flow/type policy for
auxiliary variables, `break`, `next`, truthiness, general expressions or
operators, loop sugar, OR-051+, or later rows. Previously accepted Modern and
Legacy sources and fixtures 0096 through 0102 retain their behavior. Canonical
fixture 0103 owns the PL-009 integration proof and exact `once\n` output.

### Bounded lexical Modern break for Dab 0.0.78

OR-052 adds one contextual no-value `break` item to the bounded Modern loop
surface. The scanner continues to emit lowercase `break` as an ordinary
identifier. Existing declarations, parameters, locals, reassignment targets,
members, strings/comments, `break?`/`break!` names, immediate and accepted
spaced direct calls, and `return break()` therefore retain their meanings.
Direct-call and reassignment recognition remains authoritative before the
contextual item.

```text
break_item := "break" separator
            | "break" " " ("if" | "unless") " " boolean_condition separator
separator  := LF | ";" | adjacent_line_comment
```

Bare `break` requires its immediate established LF, semicolon, or adjacent
`#`/`//` line-comment separator. The postfix form reuses the existing exact
one-ASCII-space and Boolean-condition contract. Existing LF indentation,
TAB, CR/CRLF, comment, semicolon, closing-`end`, and EOF rules are unchanged.
`break #comment` is invalid because the space occupies the separator slot;
`break#comment`, `break//comment`, and `break;` are accepted. `break()` and
accepted `break ()` remain direct calls.

The item has no value and accepts no label. `break 1`, `break outer`,
`break:`, parenthesized value forms, operators, calls, members, interpolation,
and every general expression remain outside OR-052. A malformed value, label,
or separator uses:

- `invalid Modern break statement: expected a separator (LF, semicolon, or line comment) after "break"`

The diagnostic owns the first offending token or byte; a missing separator at
EOF owns zero-width EOF. Existing CR/CRLF diagnostics own their full token.

Parsing recognizes the contextual item in a callable body, then
Ring-independent semantic preflight requires an enclosing lexical `while` in
that same callable. A dangling, outside-loop, post-loop, or cross-function
item uses:

- `unexpected Modern "break": no enclosing loop in this function`

This diagnostic owns the full five-byte `break` token. A legal item may occur
directly in a loop body or recursively inside bounded `if`, `elsif`, `else`,
`unless`, and established postfix-guard structure. It always exits the nearest
lexically enclosing loop; an inner-loop `break` cannot exit an outer loop.

The first runtime-selected `break` exits its owning loop and execution resumes
at the loop's following item. Literal-false loops never execute it. Multiple
items are all parsed and validated, while the first selected one wins at
runtime. A preceding selected `return` wins over a later dead `break`; a
selected `break` makes later body items runtime-dead, but those items remain
fully validated. Existing PL-009 guard writes retain their exact policy. A
break path preserves the current guard value, while a normal guard-write path
may update it before loop termination.

The complete document and all nested, unselected, post-return, and post-break
content are parsed recursively before semantic preflight. Ring-independent
loop ownership, condition, local/type, return, interpolation, guard-write, and
postfix-condition checks finish before Ring I/O. Recursive
declaration/call/member/arity/result preflight then covers all dead content
after Rings load but before any declaration lowers. Malformed later syntax
therefore retains parse-phase precedence. Failure remains status 2, empty
stdout, one deterministic source-attributed diagnostic, and zero partial unit,
constants, assembly, artifact, application output, Ring, or filesystem
publication.

Lowering introduces one compiler tree-level `DabNodeBreak` marker. Its nearest
`DabNodeWhile` binds it to that loop's existing after block before tree
extraction. The marker emits the existing unconditional jump and starts a new
unreachable continuation block so later structurally validated items are not
appended after a terminator. Nested-loop markers are excluded from an outer
loop's binding pass. Existing optimization may remove unreachable tails only
after complete parsing and preflight.

No new opcode, schema, assembler, VM, native, Ring, FFI, formatter, or
decompiler behavior is introduced. Existing `JMP`, `JMP_IF`, tree-block, SSA,
and optimizer machinery owns runtime behavior. Previously accepted Modern and
Legacy sources and fixtures 0096 through 0103 remain byte-compatible.

Noncanonical fixture 0104 owns true/false entry, nearest inner-loop ownership,
postfix outer break, dead-tail validation, and post-loop fallthrough. `next`,
break values or labels, loop values/expressions, non-loop control flow,
truthiness/general expressions/operators, OR-053+, backend/native/schema work,
and later rows remain separate and closed.

### Bounded lexical Modern next for Dab 0.0.79

OR-053 adds one contextual no-value `next` item to bounded Modern `while`
loops. The scanner continues to emit lowercase `next` as an ordinary
identifier. Existing declarations, parameters, locals, recognized
reassignment targets, members, interpolation names, strings/comments,
`next?`/`next!`, immediate and accepted spaced direct calls, and
`return next()` retain their meanings. Direct-call and recognized-assignment
parsing remains authoritative; structural recognition occurs only at a
callable body-item boundary.

```text
next_item := "next" separator
           | "next" " " ("if" | "unless") " " boolean_condition separator
separator := LF | ";" | adjacent_line_comment
```

The separator and postfix condition contracts are exactly the established
`break` and single-postfix-guard contracts. `next;`, `next#comment`, and
`next//comment` are accepted. EOF without a separator, TAB, CR/CRLF,
`next #comment`, multiple or missing spaces, values, labels, colons,
operators, member/value forms, and chained guards remain rejected. The item
has no value and accepts no label. A malformed separator or attached form
uses:

- `invalid Modern next statement: expected a separator (LF, semicolon, or line comment) after "next"`

The diagnostic owns the first offending byte or token; missing EOF separation
is zero-width, while existing CR/CRLF diagnostics retain their full-token
ownership.

Ring-independent semantic preflight requires an enclosing lexical `while` in
the same callable. A dangling, outside-loop, post-loop, or cross-function item
uses:

- `unexpected Modern "next": no enclosing loop in this function`

This diagnostic owns the full four-byte token. Legal placement includes a
direct loop-body item and recursive placement in bounded `if`, `elsif`,
`else`, `unless`, and established postfix-guard structure. The nearest
enclosing loop owns the item; an inner-loop `next` cannot advance an outer
loop, and a callee cannot inherit its caller's loop.

A selected `next` skips all remaining items in the current iteration and
jumps to its owning loop's existing condition block. The condition is
reevaluated exactly once: false falls through after the loop and true begins
the next iteration. A PL-009 guard write before `next` is visible to that
test. Items after a selected `next` are runtime-dead but remain parsed and
type-checked. A selected earlier `return` or `break` wins; a selected `next`
skips a later transfer. An unselected postfix `next` falls through normally,
and its Boolean condition is evaluated exactly once.

The complete document and every nested, unselected, post-return, post-break,
and post-next tail are parsed before semantic preflight. Ring-independent loop
ownership, condition, local/type, return, interpolation, guard-write, and
postfix checks finish before Ring I/O. Recursive call/member/arity/result
preflight covers dead tails before lowering or publication. Malformed later
syntax retains parse precedence. Failure remains status 2, empty stdout, one
deterministic source-attributed diagnostic, and no partial unit, constants,
assembly, artifact, application, Ring, or filesystem publication.

Lowering introduces one compiler tree-only `DabNodeNext` marker. Its nearest
`DabNodeWhile` binds it to that loop's already-created condition block,
excluding nested `DabNodeWhile` subtrees. The marker emits the existing
unconditional jump and starts an unreachable continuation block so no later
item is appended after a terminator. Existing `DabNodeBreak` binding to the
after block is unchanged. Existing `JMP`, `JMP_IF`, tree blocks, SSA/backedge,
optimizer, assembler, schema, VM, native, Ring, FFI, formatter, and decompiler
machinery owns all other behavior; no expansion of those surfaces is
authorized.

Noncanonical fixture 0105 owns finite guard writes, recursive conditional and
postfix `next`, nearest nested-loop ownership, dead-tail validation, and
post-loop fallthrough. Existing accepted Modern/Legacy sources and fixtures
0096 through 0104 retain their behavior and artifact hashes. Loop values,
labels, expressions, `for`/`until`/`case`, general control flow, broader
writes/bindings/flow/phi, new opcodes or native behavior, OR-054+, and later
rows remain separate and closed. A `next` before the only terminating guard
write may intentionally produce an infinite loop; tests must cover that
structure without hanging.

### Exactly-once empty Modern case shell for Dab 0.0.80

OR-054 adds a contextual statement-only `case` shell that evaluates one
bounded subject exactly once and then falls through. It deliberately accepts
no `when` clause, no `else` clause, and no body item. This provides an
observable and forward-compatible subject-evaluation foundation without
consuming OR-055 literal patterns, OR-056 comma alternatives, or PL-010.

```text
case_statement := "case" " " case_subject separator separators* "end" separator
case_subject   := existing_literal
                | earlier_local_or_parameter
                | one_level_same_document_direct_call_result
separator      := LF | ";" | adjacent_line_comment
```

The scanner continues to emit lowercase `case`, `when`, and `else` as ordinary
identifiers; `end` retains its globally reserved token. At a recursive
function-body item boundary, `case` becomes structural only when current
direct-call parsing and reassignment of an existing local do not apply.
Declarations, parameters, local bindings/reads/reassignments, immediate and
accepted spaced calls, `case?`/`case!`, members, interpolation names,
strings/comments, and corresponding `when`/`else` identifier uses retain their
current meanings. Existing contextual `else` behavior and reserved `end`
behavior are unchanged. The shell is not an expression or postfix-guard item.

Exactly one ASCII space follows structural `case`. Header and closing
separators are the immediate established LF, semicolon, adjacent `#` comment,
or adjacent `//` comment. Horizontal whitespace before a separator is invalid;
CR and CRLF retain the inherited full-token separator diagnostic. Missing
subject, closing `end`, or final separator at EOF uses a zero-width EOF span.
Comments consume only their line; following LF remains an ordinary skipped
separator.

The subject is one existing Modern literal, including bounded interpolation,
an earlier local or parameter reference, or one existing one-level
same-document direct-call result. General expressions, operators,
parenthesized forms outside existing call grammar, members as subject, nested
calls, forward/unknown targets, `when`, `else`, and any shell body item remain
outside OR-054. The exact case-specific diagnostics are:

- `invalid Modern case statement: expected exactly one ASCII space after "case"`
- `invalid Modern case subject: expected an existing Modern literal, earlier local/parameter, or same-document call result`
- `invalid Modern case statement: expected a separator (LF, semicolon, or line comment) after subject`
- `unexpected Modern "when": OR-054 does not support when clauses`
- `unexpected Modern "else": OR-054 does not support else clauses`
- `invalid Modern case statement: OR-054 case shell must be empty`
- `unterminated Modern case statement: expected closing "end"`
- `invalid Modern case statement: expected a separator (LF, semicolon, or line comment) after closing "end"`

Scanner, string, and current call diagnostics retain precedence. Missing or
invalid atoms own their token. A rejected complete subject form owns bytes
through the next structural separator; trailing whitespace or an operator
after an otherwise complete subject owns the first offending token. Unsupported
`when`, `else`, and body items own their full token. Extra `end` retains its
existing unexpected-end diagnostic.

The shell is valid directly in a function body and recursively inside existing
`if`, `elsif`, `else`, `unless`, and `while` bodies, including dead tails. The
complete document and all selected, unselected, unreachable, post-return,
post-break, and post-next shells are parsed and preflighted before lowering.
Subject binding, interpolation, same-document target, arity, and value checks
are Ring-independent and finish before Ring I/O. Whole-document call/member
and name checks still finish before any declaration is added to the destination
unit. Failure remains status 2, empty stdout, one deterministic source
diagnostic, an unchanged supplied unit, and no partial artifact or publication.

On success, existing left-to-right argument and interpolation order applies.
An effectful subject call executes exactly once, then execution continues after
the closing separator. The statement exposes no result and introduces no
implicit `nil`, binding, branch value, matching, comparison, truthiness,
exhaustiveness, or fallthrough policy. Pure loads may disappear under existing
optimization, but observable subject effects must occur once.

Lowering freezes one `DabModernBootstrapCaseStatement` wrapper and emits an
existing `DabNodeTreeBlock` containing exactly one lowered subject node.
Standalone calls use their existing `CALL RNIL`; locals and literals use
existing loads, and bounded interpolation keeps its established standalone
result allocation. No hidden local, phi, branch, jump, comparison, opcode,
schema, assembler, VM, native, Ring, serializer, loader, FFI, formatter, or
decompiler behavior is introduced.

Noncanonical fixture 0106 owns an effectful Boolean helper whose shell subject
prints `subject\n` once before execution prints `after\n`. Tests also lock all
subject forms, recursive and dead-tail placement, exact separators and spans,
identifier/call/local/member compatibility, transactionality, deterministic
forward/reversed compilation, and early missing-Ring rejection. OR-055
patterns, OR-056 alternatives, explicit case `else`, PL-010, case results,
general expressions/operators, matches, truthiness, bindings, values,
exhaustiveness, backend/native/schema work, and later rows remain closed.

### Sequential literal Modern when patterns for Dab 0.0.81

OR-055 extends the OR-054 statement-only shell with zero or more sequential
single-literal `when` clauses. The subject contract and zero-clause source
remain accepted unchanged. OR-055 deliberately does not add comma-separated
alternatives, an `else` clause, a case result, implicit `nil`, clause
fallthrough, bindings, general expressions, truthiness, or PL-010.

```text
case_statement := "case" " " case_subject separator separators*
                  when_clause* "end" separator
when_clause    := "when" " " literal_pattern separator clause_body
literal_pattern := nil | true | false | bounded_decimal_fixnum
                 | static_string | bounded_interpolated_string
clause_body    := established_nonbinding_body_item*
separator      := LF | ";" | adjacent_line_comment
```

Multiple clauses are evaluated in source order. The subject executes first and
exactly once and is frozen in one compiler-generated local whose name cannot be
spelled by the scanner. A pattern is evaluated at most once and only after all
earlier patterns fail. Matching is the existing literal-receiver equality
operation, exactly `pattern == frozen_subject`; it is not `subject == pattern`,
`===`, a new match protocol, or source-level operator syntax. The first native
Boolean true selects its body and terminates the case even when that body is
empty. Later patterns and bodies do not run. No match continues after `end`.

Pattern-side dispatch is required for compatibility. OR-054 admits subjects of
every currently supported type, including `IntPtr`, whose class has no instance
`==`; every admitted literal receiver already has the relevant native equality
method. This direction also leaves future Regex-pattern dispatch to its own
roadmap row without defining it here. Existing native mismatch, coercion, and
asymmetry behavior is inherited. Pattern interpolation references are validated
with the complete document but execute lazily only if the clause is reached.

Clause bodies admit only already-established nonbinding body items: literal
statements; direct calls; existing literal member/property calls; bare or value
`return`; the existing postfix `if`/`unless` forms on their currently guardable
items; nested `if`/`elsif`/`else`, `unless`, `while`, and `case`; and lexical
`break`/`next` only when an enclosing `while` already owns the transfer. Earlier
outer locals and parameters remain readable. `let`, `var`, and every
reassignment are rejected recursively in all clause bodies, including a loop
guard write inside a clause. No binding leaks between clauses. Nested `case`
uses the nearest contextual `when` and `end`. A case statement remains
non-valued and cannot be returned, passed, used as a member receiver, or given a
postfix guard.

Lowercase `case`, `when`, and `else` remain contextual identifiers. Structural
`when` is recognized only at a case-clause boundary when it is not a call or a
suffixed callable name. Existing declarations, parameters, locals, member
names, interpolation names, strings/comments, `when()`/accepted spaced calls,
and `when?`/`when!` retain their meanings. Exactly one ASCII space follows
structural `case` and `when`. Header and closing separators are immediate LF,
semicolon, adjacent `#` comment, or adjacent `//` comment. Horizontal
whitespace before a separator is invalid. CR and CRLF retain the inherited
full-token diagnostic, EOF spans are zero-width, comments consume their line,
and existing indentation applies. The nearest `end` wins; extra `end` retains
the existing unexpected-end diagnostic.

OR-055 adds or updates these diagnostics:

- `invalid Modern when clause: expected exactly one ASCII space after "when"`
- `invalid Modern when pattern: expected one existing Modern literal`
- `invalid Modern when clause: expected a separator (LF, semicolon, or line comment) after pattern`
- `unexpected Modern ",": OR-055 does not support comma-separated when alternatives`
- `unexpected Modern "else": OR-055 does not support else clauses`
- `invalid Modern case statement: expected "when" or closing "end" after subject`
- `Modern case clauses do not yet support local bindings`
- `Modern case clauses do not yet support local reassignment`

All OR-054 case-space, subject, subject-separator, unterminated-case,
closing-separator, scanner/string/call, overflow, transfer, CR/CRLF, and
unexpected-end diagnostics remain unchanged. Spans are half-open byte ranges.
Bad or missing `when` spacing owns the first wrong token, or zero-width EOF; an
invalid atom owns its token; a complete rejected nonliteral form owns bytes up
to but excluding the structural separator; whitespace or an operator after an
accepted literal owns the first offending token; comma owns exactly its byte;
CR/CRLF owns the full token; binding rejection owns `let`/`var`; reassignment
rejection owns the local name. Existing scanner, string, and direct-call
diagnostics retain precedence.

The parser freezes the complete document, every clause, nested selected or
unselected structure, and every post-return/post-break/post-next tail before
semantic preflight. Case-clause binding and reassignment rejection is deferred
until complete parsing so malformed later syntax retains precedence.
Ring-independent preflight then covers subjects, pattern interpolation,
clause bodies, locals/parameters, same-document targets, arity, result use, and
transfer ownership recursively. Lower-Ring-dependent ordinary/member target
compatibility may remain in the later whole-document check, but every name,
call, and member check finishes before a declaration enters the destination
unit. Failure remains status 2, empty stdout, one deterministic source
diagnostic, an unchanged supplied unit, and no partial assembly, artifact,
application, Ring, or filesystem publication.

The zero-clause form preserves the exact OR-054 single-subject tree block. A
nonzero case lowers to one `DabNodeTreeBlock`, one impossible-source
`DabNodeDefineLocalVar` for the subject, and a nested false-arm chain of
existing `DabNodeIf` nodes. Each reached condition is a compiler-generated
`DabNodeInstanceCall` with the literal receiver, hardcoded `==`, and hidden
subject local as its only argument. `DabNodeInstanceCall` gains a default-false
compiler-internal verified-target marker; the existence checker skips lookup
only for marked calls produced by this parser path. The marker is never
source-controlled. Shared type metadata must not gain literal `==`: doing so
would change checked-in Legacy unknown-member rejection. Existing
`INSTCALL`, `JMP_IF`, `JMP`, assembler, schema, VM, native, Ring, serializer,
loader, FFI, formatter, and decompiler behavior remains unchanged.

Noncanonical fixture 0107 owns an effectful Fixnum subject, clauses for `1`,
`2`, duplicate `2`, and mismatched String, followed by an effectful Boolean
subject whose first true clause has an empty body. Exact application output is:

```text
subject
matched-two
after-first
empty-subject
after-empty
```

Tests must preserve fixture 0106 byte behavior and every prior Modern and
Legacy artifact, prove each literal pattern and OR-054 subject kind,
pattern-receiver register direction, first-match/empty/no-match behavior,
recursive body and transfer ownership, binding/write rejection, contextual
identifier compatibility, all separator/EOF/CRLF spans, comma and `else`
exclusion, scanner/call precedence, complete dead-tail preflight,
missing-Ring priority, unchanged-unit transactionality, forward/reversed
determinism, native/disassembly execution, and unchanged Legacy equality
rejection. Regex patterns, alternatives, explicit `else`, bindings, case
results, general expressions/operators, truthiness, OR-056, PL-010, OR-059+,
and backend/native/schema/Ring/FFI expansion remain separate and closed.

### Lazy comma-separated Modern when alternatives for Dab 0.0.82

OR-056 extends one OR-055 `when` clause from exactly one literal pattern to an
ordered, comma-separated list of one or more existing literal patterns. Before
this decision, every comma was intentionally rejected by the OR-055-specific
diagnostic. A one-pattern clause remains accepted with the same wrapper,
lowering, assembly, and runtime behavior. OR-056 deliberately does not add an
`else` clause, a case result, implicit `nil`, clause fallthrough, bindings,
general expressions, source operators, truthiness, Regex patterns, or PL-010.

```text
when_clause := "when" " " literal_pattern
               (hspace* "," hspace* literal_pattern)*
               separator clause_body
hspace      := ASCII_SPACE | TAB
literal_pattern := nil | true | false | bounded_decimal_fixnum
                 | static_string | bounded_interpolated_string
separator   := LF | ";" | adjacent_line_comment
```

Exactly one ASCII space remains required after structural `when`; a second
horizontal-whitespace token at that boundary is invalid. Around a comma, zero
or more existing horizontal SPACE or TAB tokens are accepted on either side,
matching established Modern comma-list behavior. LF, semicolon, and adjacent
`#` or `//` comments terminate the complete pattern list only; they do not
separate alternatives. Horizontal whitespace before the final structural
separator remains invalid. CR and CRLF retain their inherited full-token
separator diagnostic. A single literal is therefore the exact OR-055 form,
not a distinct OR-056 special case.

The OR-054 subject still executes exactly once and remains frozen in its
scanner-impossible local. Clauses remain lazy in source order. Within a reached
clause, alternatives execute lazily from left to right, each at most once.
Every comparison remains the compiler-generated hardcoded existing operation
`pattern == frozen_subject`, using the OR-055 verified equality target. This
does not introduce subject-side dispatch, `===`, `matches?`, coercion, source
operator syntax, or new truthiness. The first native Boolean true selects the
one shared clause body and terminates the entire case, including when that body
is empty. Later alternatives, clauses, and bodies do not execute. Duplicate
alternatives are accepted and a later duplicate is skipped after an earlier
match. No match continues after `end`.

Existing literal-receiver type mismatch and asymmetric equality behavior is
inherited. In particular, a String-pattern/Fixnum-subject comparison can fail
before a later Fixnum pattern succeeds without changing subject-side method
availability. All interpolations are parsed and preflighted with the complete
document, including those in unselected alternatives, but an interpolation is
lowered and executed only if its alternative is reached.

OR-055's established nonbinding recursive clause bodies, nearest nested-case
ownership, enclosing-`while` ownership for `break` and `next`, contextual
`case`/`when`/`else` identifier and callable compatibility, and explicit
`else` rejection remain unchanged. Complete selected, unselected, dead, and
post-transfer syntax is parsed before semantic preflight. Ring-independent
subject, pattern interpolation, local, call, arity, result-use, body, and
transfer checks complete before lowering and publication. Failure remains
status 2 with empty stdout, one deterministic source diagnostic, an unchanged
supplied unit, and no partial assembly, artifact, application, Ring, or
filesystem publication.

The first missing or invalid pattern retains:

- `invalid Modern when pattern: expected one existing Modern literal`

OR-056 replaces only the former comma prohibition and adds:

- `invalid Modern when alternative: expected one existing Modern literal after ","`

A missing first pattern owns its comma token. After a valid comma, a trailing
comma owns the following LF, comment, or semicolon token, or zero-width EOF; a
doubled comma owns the second comma. An invalid identifier, call, member, or
general form after a comma owns the complete rejected form, while malformed
call, String, scanner, and numeric-overflow diagnostics retain precedence. A
valid literal followed by an operator or horizontal whitespace without a
following comma retains the existing “expected a separator … after pattern”
diagnostic at the first offending token. CR and CRLF after a comma retain the
inherited full-token invalid-separator diagnostic. Every OR-054/OR-055
case/when EOF, spacing, separator, `else`, binding, reassignment, transfer, and
unexpected-`end` diagnostic otherwise remains unchanged.

The frozen `when` wrapper gains ordered frozen alternatives and preserves its
first `pattern` as the first item for single-pattern compatibility. Each
alternative reuses existing literal lowering plus the compiler-verified
hardcoded `==` instance call. Alternatives fold right-to-left into the existing
compiler-internal short-circuit `||` machinery; runtime evaluation remains
left-to-right Boolean short circuit. The resulting one Boolean condition feeds
the clause's existing single `DabNodeIf`, so the body is not duplicated and the
existing nested false-arm chain still owns later clauses. Construction is
linear and must not copy suffix arrays. Existing tree blocks, local
definition/load, instance call, short-circuit operator, SSA/MOV, `JMP_IF`, and
`JMP` are sufficient. No opcode, schema, assembler, VM, native, Ring, shared
type metadata, serializer, loader, FFI, formatter, or decompiler change is
authorized.

Noncanonical fixture 0108 must prove subject-once behavior, multiple
alternatives, lazy order within and across clauses, duplicate and mismatched
alternatives, first-match selection, an empty selected body, interpolation
reachability, and post-case continuation. Dedicated tests must preserve the
byte behavior of fixtures 0106 and 0107 and every unaffected OR-055 contract;
lock tight and spaced commas, optional SPACE/TAB around commas, missing,
trailing, and doubled commas, EOF/comment/semicolon/CRLF spans, malformed-form
precedence, dead-tail and transactionality behavior, nested transfer ownership,
single-pattern compatibility, forward/reversed determinism, exact
assembly/artifact/disassembly, and correct lower-plus-upper native execution.
PL-010's canonical return/`else` program remains separate at planned 0.0.83.

### Final explicit Modern case else for Dab 0.0.83

PL-010 extends the OR-054/055/056 statement-only `case` form with one optional
final contextual `else` body. Before this decision, the exact canonical PL-010
source parsed its subject and `when 2, 3`, then rejected `else` with
`unexpected Modern "else": OR-055 does not support else clauses`. PL-010
changes only that intentional boundary so the canonical helper returns and
prints `few\n`.

```text
case_statement := "case" " " case_subject separator separators*
                  when_clause* else_clause? "end" separator
else_clause    := "else" separator established_nonbinding_body_item*
```

There is at most one `else`, and it is final. It has no subject, pattern,
label, value, operator, or postfix form. An else-only case is valid. A `when`
after `else` is rejected at the full `when` token; a second `else` is rejected
at the full second token. With no `else`, every OR-054/055/056 source and its
no-match continuation behavior remains unchanged.

Lowercase `else` remains contextual. Structural case `else` is recognized only
at the nearest case-clause boundary when it is not an existing direct call,
suffixed callable name, or recognized reassignment shape. Existing declarations,
parameters, locals, member names, interpolation names, strings/comments,
`else()`/accepted spaced calls, and `else?`/`else!` retain their current
meanings. A nested `if` or `unless` consumes its nearest `else`; a nested case
consumes its nearest `when`, `else`, and `end`.

The separator after structural `else` is the existing immediate LF, semicolon,
adjacent `#` comment, or adjacent `//` comment. Horizontal whitespace before a
separator is invalid. CR and CRLF retain their inherited full-token diagnostic,
EOF is zero-width, comments consume their line, and existing indentation rules
apply.

The else body admits exactly the established nonbinding OR-055 body set:
literals; direct calls; supported literal member/property calls; bare or value
`return`; existing postfix guards; nested `if`/`elsif`/`else`, `unless`,
`while`, and `case`; and lexical `break`/`next` only when an enclosing `while`
owns the transfer. Earlier locals and parameters remain readable. `let`, `var`,
and every reassignment remain rejected recursively, including loop-guard writes
inside the else body. No binding leaks out of the body.

Runtime order is unchanged through OR-056: the subject executes once,
alternatives execute lazily left-to-right, and the first true alternative
selects its shared body. A selected value `return` exits the containing
function before later alternatives, clauses, `else`, or post-return body items
execute. If no pattern matches, `else` executes. The exact PL-010 helper returns
`"few\n"` for `3`; an unmatched value returns `"many\n"`.

This remains a statement-only case. PL-010 does not create a case result,
implicit `nil`, branch value, expression context, exhaustiveness, or return-path
completeness analysis. Existing declared function-result metadata remains
trusted as before: each encountered value return is checked against the
declared type, and callers use the declared result metadata, even though a
different source can still declare a result and fall through. That preserved
limitation is not broadened into PL-010 flow inference.

Parse the complete document and every selected, unselected, dead, post-return,
post-break, and post-next else tail before semantic preflight. Then recursively
preflight interpolations, locals, calls, results, arity, exact return types, and
transfer ownership before lowering, Ring I/O, or publication. Failure remains
status 2, empty stdout, one deterministic source diagnostic, an unchanged
supplied unit, and no partial assembly, artifact, application, Ring, or
filesystem publication.

PL-010 adds or updates these diagnostics:

- `invalid Modern case else clause: expected a separator (LF, semicolon, or line comment) after "else"`
- `unexpected Modern "else": case statement already has an else clause`
- `unexpected Modern "when": case statement already has an else clause`
- `invalid Modern case statement: expected "when", "else", or closing "end" after subject`

Bad spacing, a value, label, operator, or postfix form after `else` owns the
first offending token. Missing separator at EOF owns zero width; CR/CRLF owns
the full token. Duplicate or misplaced `else` and `when` after `else` own their
full keyword. Binding rejection owns `let`/`var`; reassignment rejection owns
the local name. Existing scanner, String, numeric, malformed-call, return-type,
transfer, unexpected-end, and complete-tail diagnostics retain precedence.

Lowering preserves the exact zero-clause/no-else OR-054 tree and every
nonzero/no-else OR-055/056 tree. An else-only case evaluates the existing
subject, then lowers the existing body tree without a comparison. With one or
more `when` clauses, the else body populates the existing terminal false arm of
the nested `DabNodeIf` chain. Existing return, tree block, SSA/MOV, `JMP_IF`,
and `JMP` machinery is sufficient. No opcode, schema, assembler, VM, native,
Ring, shared metadata, serializer, loader, FFI, formatter, or decompiler change
is authorized.

Canonical fixture 0109 must contain the exact PL-010 ladder source and produce
exact application stdout `few\n`. Dedicated tests must lock the unmatched
`many\n` control, else-only cases, contextual identifier/call/member
compatibility, nearest nested ownership, all separator/EOF/CRLF and duplicate
or misplaced clause spans, recursive body and transfer rules, binding/write and
return-type rejection, complete dead-tail and missing-Ring priority,
unchanged-unit transactionality, exact forward/reversed assembly/artifact/
disassembly/native execution, and unchanged fixture 0106-0108 hashes. Regex,
OR-057+, OR-059 implicit `else nil`, case values/results, bindings, general
expressions/operators, truthiness, exhaustiveness, and backend/native/schema
expansion remain separate and closed.

### Final Modern regular-expression literal lexing for Dab 0.0.84

EX-009 defines only the source-level boundary for future Modern regular-
expression literals. It does not construct or admit a runtime Regex value.
Before this decision, Modern tokenized `//...` as a line comment and every
other `/` as a one-byte unsupported token. The owner intentionally changes
that compatibility boundary: `#` is the only Modern line-comment introducer,
and `//` in a parser-declared value-entry slot is the valid empty regex
lexeme. Legacy remains unchanged: `/` is division and `//` is a comment.

```text
RegexLiteral  := "/" RegexBodyItem* "/"
RegexBodyItem := "\\" NonLineTerminatorByte
               | any byte except "/", "\\", LF, and CR
```

The empty body is valid. `/a/`, `/a\/b/`, `/a\\/`, and `/#{name}/` are
well-formed source lexemes. Backslash quotes exactly one following non-line-
ending byte; escape parity alone determines whether `/` closes the literal.
Body bytes and escapes remain raw and undecoded. `#` and `#{name}` inside a
regex are body data, not comments or interpolation. NUL and arbitrary non-line-
ending bytes may be preserved. Encoding, Unicode validity, engine escapes,
flags, compilation, matching, and runtime errors remain EX-010 or later.
`/a/im` is the candidate `/a/` followed by identifier `im`; flags are not
consumed. Regex literals are single-line: raw or backslash-prefixed LF, CR, and
CRLF are rejected.

Recognition is contextual. The parser must request regex scanning before
lookahead consumes the opening slash in an existing value-entry slot: a
standalone body value, value return, `let`/`var` initializer, reassignment RHS,
existing literal call argument or literal/member receiver, or case subject.
Regex scanning is not enabled at declaration position, in headers/contracts,
separator positions, after bare `return`/`break`/`next`, in Boolean conditions,
postfix guards, `when` patterns/alternatives, after a completed value, or in a
future slash/operator context. Outside a value entry, `//` produces two frozen
one-byte unsupported slash tokens and is never swallowed to LF or EOF. A token
scanned in ordinary mode must not be reinterpreted later.

A well-formed candidate freezes an opening delimiter, raw body, closing
delimiter, source-unit identity, half-open spans, and source tokens in a
`DabModernBootstrapRegexLiteralSource`; the empty body has a zero-width body
span. The outer frozen `:regex_literal` token spans the complete lexeme. It is
not added to `LITERAL_KINDS` or `VALUE_KINDS`, has no lowering method, and is
immediately rejected with:

`unsupported Modern regular-expression literal: runtime Regex construction belongs to EX-010 and executable literal admission belongs to OR-057`

That diagnostic owns the full literal span, including empty `//`. EX-009 adds
these malformed diagnostics:

- `unterminated Modern regular-expression literal: expected closing "/" before end of file` — zero-width EOF span;
- `unterminated Modern regular-expression literal escape: expected one byte after "\\" before end of file` — trailing backslash span;
- `invalid Modern regular-expression literal: literal LF is not allowed` — LF byte;
- `invalid Modern regular-expression literal: literal CR is not allowed` — CR byte;
- `invalid Modern regular-expression literal: literal CRLF is not allowed` — complete CRLF;
- `invalid Modern regular-expression literal escape: line continuation is not allowed` — backslash plus the full LF, CR, or CRLF token.

Earlier parser syntax errors retain left-to-right priority, followed by a
contextual regex lexical error, deliberate no-runtime rejection, complete-
document semantic preflight, Ring loading, and lowering/publication. Malformed
or well-formed candidates never construct a document or mutate a supplied unit;
status remains 2, stdout empty, and no assembly, artifact, application, Ring,
or filesystem output is published. Dead, nested, unselected, unreachable, and
post-return source remains parse-checked before preflight.

Removing Modern `//` comments is intentional. Active comments migrate
mechanically to `#`; adjacent `#` remains a valid separator, while adjacent
`//` does not. A body-line `//` is an empty regex candidate and receives the
no-runtime diagnostic; top-level or separator-position `//` rejects its first
ordinary slash. Strings and existing `#` comments preserve embedded `//`
bytes. Fixture `0007_comment` migrates active comments to `#` with byte-
identical assembly. Fixture `0016_comment_in_identifier` locks the new first-
slash diagnostic. Negative-only fixture `0110_regex_literal_lexing` contains
an empty value-entry regex and must fail before assembly/runtime publication.

Mutable implementation is limited to VERSION, the Modern bootstrap parser,
syntax profiles, the new regex-lexing spec, the eleven affected Modern
compatibility specs, fixtures `0007`, `0016`, and new `0110`, plus the Modern
fixture README: exactly nineteen repository paths recorded in the Scenario B
work log. No Regex class/engine/value, flags, interpolation, case Regex pattern,
match operator, general expression, opcode, schema, assembler, VM, native,
Ring, FFI, serializer, loader, formatter, decompiler, Legacy, EX-010, OR-057,
or later-row expansion is authorized.

### Final Regex runtime object and engine contract for Dab 0.0.85

EX-010 adds the runtime Regex object and its construction boundary. The owner
selects the A/B/download policy: expose one Dab-visible constructor now, require
strict UTF-8 with Unicode properties, and obtain a cryptographically pinned
PCRE2 release in ignored build state. Modern `/.../` candidates retain the
complete EX-009 lexical and deliberate-rejection behavior until OR-057; EX-010
does not admit or lower regex literal syntax. Legacy gains only the additive
constructor surface described here.

Append `CLASS_REGEX = 20` to the shared built-in class table without
renumbering any existing class. The only public API is:

```ruby
Regex.new(pattern : String) : Regex
```

Zero or multiple arguments and non-String arguments reject. EX-010 adds no
instance matching method, operator, source accessor, flag argument, suffix
flag, interpolation, case pattern, or serializer. The implementation uses the
existing generic `TYPE_OBJECT` representation: a `DabRegex` payload owns a
copy of the source bytes and one opaque compiled handle. Existing proxy strong
ownership shares that object across copies; virtual destruction frees the
compiled handle exactly once. Built-in class records and runtime handles remain
excluded from `.dabcb` serialization. Existing `LOAD_CLASS`, `LOAD_STRING`,
and `INSTCALL` are sufficient; no opcode, schema, assembler, loader, Ring, or
FFI change is permitted.

The sole engine authority is `config/regex_engine.json`. It pins only the
official PCRE2 10.47 release archive:

```text
https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.47/pcre2-10.47.tar.gz
SHA-256 c08ae2388ef333e8403e670ad70c0a11f1eed021fd88308d7e02f596fcd9dc16
size 2792969 bytes
```

Dependency preparation accepts HTTPS with bounded redirects, streams into a
task-owned temporary file with a 4 MiB maximum, and verifies the digest before
extraction. It rejects absolute or parent-traversing paths, symlinks,
hardlinks, device entries, an unexpected archive root, and missing required
sources, headers, configuration, or chartables. Extraction occurs in staging
and publishes atomically only under ignored `build/dependencies`. A cached
archive is rehashed before use; failure leaves no ready marker or partial
published tree. If streaming exceeds the configured maximum, the diagnostic
must report that exact configured byte count rather than a hard-coded 4 MiB
label: `Regex engine download exceeded configured maximum of N bytes`. The
canonical configuration remains exactly 4,194,304 bytes. System PCRE2, Ruby
Regexp, package-manager resolution, vendored
archives, the POSIX wrapper, and host-generated character tables are forbidden.

Build the official C sources as a static 8-bit library on every supported
platform and sanitizer job with Unicode enabled, JIT disabled,
`NEVER_BACKSLASH_C`, `LINK_SIZE=2`, LF newline, Unicode BSR, generic distributed
chartables, and parentheses nesting limit 250. Only the 8-bit width is built.
VM initialization fails closed unless runtime queries exactly report PCRE2
`10.47 2025-10-21`, Unicode data `16.0.0`, Unicode enabled, JIT disabled, width
mask `0x1`, link and effective-link size 2, LF newline, Unicode BSR, nesting
250, `NEVER_BACKSLASH_C`, maximum variable lookbehind 255, and the pinned
generic-table configuration. The exact mismatch diagnostic is:

`vm: incompatible Regex engine configuration: expected PCRE2 10.47 with Unicode 16.0.0 strict UTF-8 profile.`

Construction occurs in the VM, never in the compiler. Pass the String's
`data()` and `size()` without NUL termination or Dab escape decoding, using
`PCRE2_UTF | PCRE2_UCP | PCRE2_NEVER_BACKSLASH_C`. UTF validity is mandatory
and cannot be disabled inline. UCP supplies Unicode semantics for character
classes, boundaries, properties, scripts, graphemes, and case behavior.
Leading `(*UTF)`/`(*UCP)` are harmless redundancies; deterministic PCRE2 inline
modifiers such as `(?i)`, `(?m)`, `(?s)`, `(?x)`, and local ASCII restrictions
remain engine grammar. `\\C` is globally prohibited. No Unicode normalization
occurs, so canonically equivalent byte sequences may match differently.

The maximum input is exactly 65,535 UTF-8 bytes, not Unicode scalars. More
bytes reject before engine allocation. Inputs at or below that size are not
guaranteed to compile because the pinned `LINK_SIZE=2` compiled-pattern ceiling
may reject expansions. Nesting 250 is accepted by configuration; deeper input
receives the engine error. PCRE2 offsets from the 8-bit API are zero-based
pattern-relative byte offsets. `Regex.new(String)` has no source span. OR-057
may later map a raw literal body offset to opening-slash + 1 + the engine byte
offset without decoding.

Runtime errors use these exact messages, with the VM's normal final newline:

- `vm: Regex.new expects exactly one argument.`
- `vm: Regex.new expects a String pattern.`
- `vm: Regex pattern is too long: maximum is 65535 bytes.`
- `vm: Regex construction failed: out of memory.`
- UTF errors -3 through -23:
  `vm: invalid UTF-8 Regex pattern at byte N (PCRE2 error C): M.`
- every other compile error:
  `vm: invalid Regex pattern at byte N (PCRE2 error C): M.`

Constructor failure exits through the existing `DabRuntimeError` path with
status 1. Output already emitted by the program is not rolled back. Validate
arity, type, length, and the engine profile before publication; copy source,
create and always free the compile context, retain the compiled handle in
temporary RAII through payload/proxy allocation, and transfer ownership exactly
once only after all construction succeeds. Allocation failure, PCRE2 error 121,
and `std::bad_alloc` share the out-of-memory diagnostic. No Regex value escapes
on failure.

EX-010's byte-exact construction tests use the existing
`String.new(ByteBuffer, length)` runtime boundary. That boundary must validate
the signed length before conversion, buffer addressing, or copying: only
`0..ByteBuffer.length` is accepted. Zero length constructs the empty String
without indexing the buffer; the exact upper boundary and embedded NUL bytes
remain accepted. A negative or oversized length previously permitted undefined
behavior and a possible out-of-bounds read; it now fails deterministically with
`vm: String.new length must be between 0 and the ByteBuffer length.` This is an
intentional safety correction, not a broader String or Regex API expansion.
Engine-profile verification remains mandatory once during VM/default-class
initialization; `Regex.new` must not repeat the same complete engine query for
every constructed object.

`Regex.new(String)` accepts only the two concrete runtime String storage
representations, `TYPE_LITERALSTRING` and `TYPE_DYNAMICSTRING`, before reading
their payloads. A value whose class ancestry reports `String` but whose runtime
tag is `TYPE_OBJECT` is not valid String storage and must receive the existing
`vm: Regex.new expects a String pattern.` error. This is a fail-closed native
representation check, not a source-level restriction: a source declaration
such as `class Evil : String` inherits `String.new`, which already returns an
exact `DynamicString`, and therefore remains accepted. Current source and
trusted `.dabcb` paths cannot create the mismatched live value; the check closes
a latent invalid-cast boundary for native embedding, memory corruption, or a
future allocator without claiming a currently exploitable vulnerability.

This remains a trusted-local-input runtime, not a sandbox. EX-010 performs no
matching and therefore does not silently select match, depth, or heap limits.
OR-057 alone admits/lower regex literals and must enforce this strict-UTF
contract while preserving EX-009 raw bytes. OR-058 alone adds matching; it must
never use `PCRE2_NO_UTF_CHECK`, must define deterministic invalid-subject byte
offsets, and must pin finite match/depth/heap limits and exact failures before
case matching.

The mutable implementation is limited to exactly eighteen repository paths:
VERSION; `Rakefile`; `premake5.lua`; `config/regex_engine.json`;
`lib/dab/regex_engine_dependency.rb`;
`spec/regex_engine_dependency_spec.rb`; `src/shared/classes.rb`; generated
`src/cshared/classes.h`; `src/cvm/dab_value.cpp`;
`src/cvm/default_classes.cpp`; new `src/cvm/regex.h` and `regex.cpp`; new
`spec/regex_runtime_spec.rb`; `test/dab/0155_regex.dabt`;
`test/legacy_source_vm_smoke/program.dab`; generated `docs/classes.md`;
generated `docs/classes/regex.md`; and `docs/_data/public_site.yml`, which must
classify the new generated class page explicitly under the existing fail-closed
public-site manifest. Only the expected Regex generated entries and that one
page-classification record may change. No nineteenth path, workflow, Modern parser, shared type metadata,
opcode, schema, loader, Ring, FFI, stdlib, README, OR-057, OR-058, or later-row
work is authorized.

### Final Modern Regex literal admission contract for Dab 0.0.86

OR-057 admits the frozen EX-009 regular-expression source wrapper as a Modern
runtime value without changing its lexical bytes or adding matching. Modern
continues to use `#` as its only line-comment introducer. `//` is the empty
Regex literal only when the parser explicitly requests a value-entry token; it
is never a comment. Outside value entry the scanner continues to return two
frozen one-byte ordinary slash tokens. Strings and `#` comments keep embedded
`//` opaque.

Admission is contextual and deliberately must not add `:regex_literal` to the
shared `LITERAL_KINDS` or `VALUE_KINDS`, because `parse_when_pattern` reuses
those sets and doing so would consume OR-058. A dedicated predicate admits a
Regex literal in exactly these existing value entries:

1. standalone function-body value, including its established postfix guard;
2. a value after the required space in `return`;
3. a `let` initializer;
4. a `var` initializer;
5. an ordinary reassignment right-hand side, excluding the Boolean-only
   `while`-guard reassignment form;
6. direct and nested call arguments;
7. a literal/member receiver position; and
8. a `case` subject, which retains evaluate-once behavior.

Complete parsing and preflight still cover nested, dead, unselected,
unreachable, and post-return source. A Regex value is nevertheless constructed
only when execution reaches its `Regex.new` call. Top level, declaration and
header positions, completed-value tails, bare `return`/`break`/`next` tails,
`if`/`elsif`/`unless`/`while` and postfix conditions, `when` patterns and comma
alternatives all remain rejected. Ordinary slash/operator-looking contexts and
already-scanned lookahead remain unchanged. `/a/im` admits `/a/` and then lets
the enclosing grammar reject `im`; it does not consume suffix flags. A Regex
receiver is parsed, but `/a/.class` retains the known-but-unsupported member
classification and `/a/.matches?(...)` remains unknown because OR-057 adds no
Regex method. Written `: Regex` annotations remain unsupported.

The literal body remains the exact EX-009 raw byte sequence. Empty bodies,
`#`, interpolation-looking `#{...}`, backslashes plus their next non-line byte,
embedded NUL, arbitrary non-LF/CR bytes, and invalid UTF-8 are not decoded,
interpolated, normalized, or assigned flags by the compiler. All EX-009 frozen
source parts, half-open spans, CR/CRLF behavior, and malformed diagnostics stay
byte-identical. Enclosing grammar retains precedence outside value entry; for
example, `when /a/` uses the existing expected-pattern diagnostic over the
complete form, while a top-level or post-value occurrence owns its first slash.

Lower each admitted body only through the existing semantic shape:

```ruby
DabNodeInstanceCall.new(
  DabNodeClass.new("Regex"),
  "new",
  [DabNodeLiteralString.new(raw_body, modern_source: true,
                            force_byte_assembly: true)],
  nil
)
```

The exact internal names may differ, but the emitted instruction families are
only existing `LOAD_STRING`, `LOAD_CLASS 20`, and `INSTCALL new`. Attach body
provenance to the String node and opening/body/closing provenance to the call.
Each reached evaluation constructs a fresh Regex; immutable body String
constants alone may deduplicate.

Add an internal `DabTypeRegex`, construct it directly for Modern Regex literal
flow, and pass that internal type object through member preflight without
admitting `Regex` through the general `DabType.parse` entry point. Written
Legacy and Modern `: Regex` annotations remain unsupported. Using `Object` as
the inferred type is forbidden because the current assignment relation would
incorrectly admit a Regex into String, numeric, and Boolean positions. Existing
type diagnostics therefore report actual type `Regex` and own the full literal
span without making `: Regex` public syntax.

Regex-origin literal Strings must force byte-wise `W_BYTE` assembly, and that
mode must participate in their constant-table key. This is a narrow transport
requirement: raw NUL or `0xFF` without a backslash otherwise takes `W_STRING`
and can raise Ruby `Encoding::CompatibilityError`, while `W_BYTE` preserves the
unchanged payload. The distinct constant key prevents an equal ordinary String
from making output depend on source order. Do not globally alter Modern String
transport and do not change assembler input policy.

PCRE2 compilation remains exclusively inside the EX-010 VM constructor. It
runs after bytecode/Ring loading and one-time engine-profile verification, and
only for a reached literal. Lexically valid but invalid-UTF, invalid-engine, or
oversized patterns compile to deterministic bytecode and fail at runtime with
the exact EX-010 status-1 messages; prior application stdout remains visible
and later code does not run. Compiler/preflight failures remain status 2 with
empty stdout and unchanged destination unit, constants, and functions. The
existing RAII, concrete String storage guard, 65,535-byte maximum, strict
UTF/UCP Unicode 16.0.0 profile, ownership, and trusted-local-input boundary are
unchanged.

PCRE2's zero-based pattern-relative byte offset maps without decoding to:

```text
absolute = body.source_span.start_offset + N
         = opening_slash.start_offset + 1 + N
```

Represent the compiler-side mapping as `DabSourceSpan.point(absolute)` for
every `N` in `0..body.bytesize`; `N == body.bytesize` is the point immediately
before the closing slash. Reject offsets outside that range. PCRE2 supplies an
offset, not an offending-width contract, so OR-057 must not invent a one-byte
highlight. Current `.dabcb` files carry no source map, therefore native stderr
keeps EX-010's pattern-relative `at byte N` wording. User-visible absolute
runtime locations would require a separate source-map/protocol decision.

The mutable implementation is limited to exactly ten repository paths:
`VERSION`; `docs/syntax-profiles.md`;
`src/compiler/modern_bootstrap_parser.rb`; `src/compiler/parts/types.rb`;
`src/compiler/nodes/node_literal_string.rb`;
`spec/modern_regex_literal_lexing_spec.rb`; `spec/regex_runtime_spec.rb`;
`spec/modern_source_fixture_spec.rb`;
`test/modern_source/0110_regex_literal_lexing.dabmtest`; and
`test/modern_source/README.md`. Convert fixture `0110` from its EX-009 negative
boundary into positive runtime coverage and register it in the exact native
fixture inventory. No eleventh path, native/shared/opcode/schema/assembler,
loader, Ring, FFI, build/dependency/workflow, generated-documentation, matching,
Regex method, case Regex pattern, suffix flag, interpolation, public Regex type
annotation, release, or OR-058 expansion is authorized.

### Final Regex case-matching contract for Dab 0.0.87

OR-058 admits the frozen EX-009/OR-057 `:regex_literal` wrapper only when
`parse_when_pattern` requests the first pattern or a pattern after a comma.
Do not add Regex to the shared `LITERAL_KINDS` or `VALUE_KINDS`. Existing
literal patterns, comma whitespace and separator rules, malformed Regex source
diagnostics, `/a/im` suffix rejection, and complete-form rejection of
identifiers, calls, members, and general expressions remain unchanged.

If any clause in a complete `case` contains a Regex pattern, the statically
known subject type must be exactly `String`. Complete-document preflight rejects
`NilClass`, Boolean and numeric types, `IntPtr`, `Float`, `Regex`, `Object`, and
every other type with:

```text
invalid Modern Regex case subject: expected String, got TYPE
```

The diagnostic owns the complete case-subject form. A local or parameter owns
its identifier, a literal owns its full token, and a direct call owns its
complete call span. This check applies even when an earlier literal alternative
would match. Literal-only cases remain byte- and behavior-identical; there is no
runtime false-for-non-String branch and no implicit `to_s` conversion.

Preserve OR-054 subject evaluate-once behavior and OR-056 source-ordered,
left-to-right short circuiting across clauses and mixed literal/Regex
alternatives. A reached Regex literal is constructed and compiled exactly once,
then matched exactly once. An unreachable, unselected, or later short-circuited
Regex is not constructed. The first true alternative selects the existing
shared body, including an empty body. Explicit `else` and existing no-match
behavior remain unchanged; OR-058 does not add OR-059's implicit `else nil`.

Matching is an ordinary unanchored PCRE2 search beginning at byte offset zero.
Users request whole-String matching explicitly with pattern anchors such as
`^...$`. An empty pattern matches every valid String at byte zero. Pass the
String's explicit data pointer and byte length losslessly so embedded NUL is
ordinary subject data. Keep the EX-010 strict UTF/UCP Unicode 16.0.0 profile,
perform no normalization, and never use `PCRE2_NO_UTF_CHECK`. Capturing groups
may affect matching but expose no match object, capture value, or binding.
Success produces only Boolean `true`; no match produces Boolean `false`.

Invalid subject UTF-8 fails with PCRE2's deterministic zero-based,
subject-relative byte offset from `pcre2_get_startchar()`:

```text
vm: invalid UTF-8 Regex match subject at byte N (PCRE2 error C): M.
```

Every match uses explicit production limits: match limit `100000`, depth limit
`1000`, and heap limit `8192` KiB. Pattern-side `(*LIMIT_...)` items may lower
but never raise these caller limits. Map the three PCRE2 limit results exactly:

```text
vm: Regex match limit exceeded.
vm: Regex match depth limit exceeded.
vm: Regex match heap limit exceeded.
```

An internal allocation failure is:

```text
vm: Regex match failed: out of memory.
```

Runtime match failures exit with status 1, preserve prior application stdout,
publish no Boolean result, and stop later code. Compiler/preflight failures
retain status 2, empty stdout, and transactional destination-unit behavior.

Do not add a new subject byte-length ceiling. Pass existing String storage and
`size_t`/`PCRE2_SIZE` lengths without NUL termination or narrowing. The finite
PCRE2 limits do not make Dab a CPU sandbox: an unanchored match counter may
restart at successive start positions and UTF validation remains linear in the
subject length. The runtime remains suitable only for trusted local input.

Lower matching through a compiler-internal, source-unspellable Regex instance
target over the existing `INSTCALL` machinery. Register that target only on
`Regex`; do not expose public `Regex#matches?`, an operator, or another Regex
method. Check the exact receiver payload, arity, and concrete supported String
storage tags before casting. One RAII-owned match context and the minimum match
data remain alive only for the call; the compiled pattern stays owned by
`DabRegex`, and the subject storage stays alive through `pcre2_match`. No new
opcode, schema, assembler, loader, Ring, FFI, capture API, or public Regex type
annotation is authorized.

The mutable implementation is limited to exactly thirteen repository paths:
`VERSION`; `docs/syntax-profiles.md`;
`src/compiler/modern_bootstrap_parser.rb`; `src/compiler/parts/types.rb`;
`src/cvm/default_classes.cpp`; `src/cvm/regex.h`; `src/cvm/regex.cpp`;
`spec/modern_regex_literal_lexing_spec.rb`; `spec/regex_runtime_spec.rb`;
new `spec/modern_regex_case_matching_spec.rb`;
`spec/modern_source_fixture_spec.rb`;
new `test/modern_source/0111_regex_case_matching.dabmtest`; and
`test/modern_source/README.md`. Generated documentation must remain
byte-unchanged. Stop on a fourteenth path. Rake/build/dependency/workflow
configuration, shared class metadata, generated headers/docs, opcodes, schema,
assembler, loader, Rings, FFI, stdlib, flags, interpolation, public Regex APIs,
general-expression expansion, OR-059, and later roadmap rows are excluded.

### Lowering-only implicit nil arm for statement-only Modern case in Dab 0.0.88

OR-059 preserves Modern `case` as a statement. A `case` without a written
`else` gains exactly one source-less `DabNodeLiteralNil` in its terminal
no-match lowering path. A zero-clause case evaluates its subject and then
lowers that nil node. A case with clauses places the nil only in the final
false arm after every source-ordered alternative has failed. This is the IR
shape of an explicit `else` body containing `nil`; it is not `return nil`.

The parser must preserve source fidelity. A missing `else` continues to have
`else_clause == nil`, and accepted source, rejected near misses, tokens, parts,
spans, diagnostics, contextual identifiers, and complete-document preflight
remain unchanged. Do not synthesize a parser-level `else` wrapper or a source
location. A written `else`, including an empty one, is unchanged and receives
no additional implicit arm.

The statement acquires no consumable result, branch value, inferred
`NilClass` or union, phi node, expression position, exhaustiveness rule,
return-path inference, coercion, binding, or truthiness. Unmatched execution
continues after the `case`; a terminal function fallthrough retains the
existing `AddMissingReturn` behavior. The integrated-language discussion of
inferred case results is aspirational and does not authorize that expansion.

Preserve OR-054 subject-once evaluation, OR-056 clause and alternative order,
lazy short circuiting and shared bodies, and OR-057/OR-058 Regex construction,
matching, UTF, error, and resource behavior. An empty selected body still
selects its clause. Reached invalid Regex patterns still fail before the
fallback; later short-circuited Regex patterns remain unconstructed. Explicit
`else`, post-case continuation, complete-document transactionality, Legacy,
and the trusted-local-input boundary remain unchanged.

Existing `StripUnusedValues` removes the side-effect-free implicit nil before
final assembly. Consequently every previously accepted source must retain
byte-identical assembly, artifact, disassembly, runtime behavior, and output.
Any artifact or golden hash drift is a stop condition, not an intended OR-059
compatibility change. OR-059 adds no diagnostic and requires no type,
backend, opcode, schema, assembler, loader, VM, native, Ring, serializer, FFI,
or public-API change.

The mutable implementation is limited to exactly seven repository paths:
`VERSION`; `src/compiler/modern_bootstrap_parser.rb`;
`spec/modern_case_subject_spec.rb`; new
`spec/modern_case_implicit_else_nil_spec.rb`;
`spec/modern_source_fixture_spec.rb`; new
`test/modern_source/0112_case_implicit_else_nil.dabmtest`; and
`test/modern_source/README.md`. The existing case-subject contract changes only
because it intentionally counts the zero-clause lowered children. Generated
documentation must remain byte-identical. Stop on an eighth path, artifact
drift, or any need for excluded compiler/runtime expansion. Assign VERSION
`0.0.88` only after exact live-master and merge-order revalidation in the
mutable task.

### Bounded expression splices in Modern interpolation for Dab 0.0.89

EX-011 generalizes every splice in a Modern interpolated String from an
identifier to one expression from the then-supported bounded return-value
grammar. A String may contain any number of such splices, including multiple
effectful calls. Each expression is evaluated exactly once in source order,
left to right, interleaved with literal segments and identifier reads. Existing
ordered interpolation components, `DabNodeModernStringAppend`, and
`Uncomplexify` provide that behavior; do not add a node, opcode, bytecode, VM,
or native mechanism.

The accepted expression union is limited to the current return-value forms:
nil, Boolean, in-range nonnegative integer, non-interpolated String, and Regex
literals; an earlier local or parameter reference; the approved literal-member
form; or a same-document direct call with the current return-call argument
subset. This does not add grouping, operators, unary negatives, receiver calls,
chains, general expressions, or call-result arguments nested inside a call.
Interpolated String expressions and interpolated String call arguments remain
rejected at their inner `#{` opener; EX-012 owns nested scanning and delimiter
balancing.

Each splice uses this exact boundary grammar:

```text
#{ ASCII-SPACE* expression ASCII-SPACE* }
```

Zero or more byte `0x20` SPACE characters are accepted immediately after the
opener and immediately before the closer. TAB, comments, LF, CR, and CRLF are
not boundary padding. Existing direct-call horizontal-whitespace rules around
names, parentheses, and commas remain unchanged. An ordinary non-interpolated
String or Regex token owns any internal `}`, delimiter, and escape before the
outer closer is considered. Escaped `\#{` inside an ordinary nested String
remains literal; it is not rescanned.

Every splice result must be statically exactly `String`. Today that admits a
plain String literal, an exact-String local or parameter, or a same-document
call declared exactly `String`. Supported nil, Boolean, integer, Regex,
`String#length`/`Int32`, absent-result/`Object`, and other non-String expressions
are parsed and receive existing inner target, arity, argument, member, and
declared-result validation first, then fail on the complete expression span
with:

```text
cannot interpolate Modern expression of type ACTUAL; EX-011 requires exact String
```

After a complete supported expression and its optional trailing boundary
spaces, any token other than the required closing brace fails on that token
with:

```text
invalid Modern String interpolation: expected "}" after expression
```

This replaces the identifier-era closer message. It intentionally omits
“immediately” because EX-011 permits ASCII boundary spaces before `}`.

The expression span excludes the opener, boundary spaces, and closer. The
splice span includes them; the wrapper retains its complete quote-to-quote
span. Unknown references keep their identifier-local diagnostic. A call
declared `String` remains statically String even if current function-body
completeness permits fallthrough; EX-011 adds no path analysis or runtime type
guard.

There is no implicit `to_s`, nil spelling, coercion, conversion dispatch, or
dynamic fallback. EX-013 owns the eventual explicit conversion contract.
Malformed and unsupported complete source remains preflighted even in dead or
unselected branches; failure retains status 2, deterministic stderr, empty
compiler stdout, and no partial unit, artifact, or application publication.
Preserve all five current String value slots, earlier interpolation behavior,
String escapes and backslash parity, Legacy literal `#{...}` behavior,
Regex/slash/comment behavior, OR-054 through OR-059 case behavior, byte
transport, artifact determinism, and the trusted-local-input boundary.

The mutable implementation is limited to exactly ten repository paths:
`VERSION`; `src/compiler/modern_bootstrap_parser.rb`;
`spec/modern_string_interpolation_spec.rb`;
`spec/modern_parameter_references_spec.rb`; `spec/modern_case_else_spec.rb`;
`spec/modern_source_fixture_spec.rb`; new
`test/modern_source/0091_non_string_interpolation.dabmtest`;
`test/modern_source/0093_non_string_parameter_interpolation.dabmtest`;
`test/modern_source/0113_interpolation_expression_splice.dabmtest`; and
`test/modern_source/README.md`. Generated documentation must remain
byte-identical. The two pre-existing spec files and fixtures 0091/0093 change only to replace their
superseded identifier-specific non-String interpolation diagnostic with the
EX-011 expression-wide diagnostic. Stop on an eleventh path or any need for nesting/balancing,
conversion, general expression parsing, node/backend/opcode/schema/loader/VM,
native, Ring, FFI, build, dependency, or workflow expansion. Assign VERSION
`0.0.89` only after exact live-master and merge-order revalidation in the
mutable task.

### Recursive nested Modern interpolation for Dab 0.0.90

EX-012 admits Modern interpolation recursively, with no artificial language
limit on nesting depth, in every String literal and direct-call-argument
position already supported by the bounded EX-011 expression grammar. Examples
such as `"outer #{ "inner #{name}" }"`,
`"outer #{wrap("inner #{name}")}"`, and further finite nesting are valid when
their existing grammar and type checks pass. This follows Ruby only in its
recursive nesting policy: it does not import Ruby's general expression grammar
or implicit text conversion.

The bounded expression union remains unchanged. Grouping, operators, unary
negatives, receiver calls or chains, direct call-result arguments nested inside
a call, interpolated member receivers, and unsupported member-argument
positions remain closed. Regex bodies remain raw and non-interpolating. Every
splice at every level must still be statically exactly `String`; inner
reference, target, arity, argument, member, and result validation retains its
existing precedence. A supported non-String expression continues to fail on
its complete unpadded expression span with:

```text
cannot interpolate Modern expression of type ACTUAL; EX-011 requires exact String
```

There is no `to_s`, coercion, nil spelling or conversion, runtime type guard,
dynamic fallback, or public matching/conversion API. EX-013 owns explicit text
conversion, and IN-015 owns later general integration.

Delimiter ownership follows the nearest open construction and reports the
first unmet grammar production at every depth. A complete splice expression
whose `}` is missing before the quote that closes its containing String fails
on that one-byte quote with the existing message:

```text
invalid Modern String interpolation: expected "}" after expression
```

For example, `"#{name"` owns half-open span `[7,8)`, and the corresponding
inner quote in `"#{ "inner #{name" }"` owns `[17,18)`. A call missing `)`
before the splice closer preserves
`invalid Modern call argument list: expected "," or closing ")" after argument`
on the one-byte `}`. A balanced splice whose containing String lacks its final
quote preserves `unterminated Modern String literal` on the zero-width EOF
span. EX-012 adds no dedicated delimiter-mismatch messages and does not retain
the former greedy quote misclassification.

Extra `}` or `)` in ordinary String text remains literal. Nested ordinary
String and Regex tokens retain ownership of internal braces, delimiters, and
escapes. Existing invalid escape or Unicode, invalid UTF-8, NUL, LF, CR, CRLF,
malformed Regex, and inner semantic diagnostics retain first-unmet precedence
and exact half-open byte spans. TAB, comments, and newline forms remain invalid
splice-boundary padding. Raw unescaped `#{` opens a splice, exact `\#{` remains
literal, backslash parity remains exact, and decoded escapes are never
rescanned.

Every nested token, wrapper, splice, and source part remains frozen and tied to
the identical `DabSourceUnit`. Wrapper spans run quote-to-quote, splice spans
opener-to-closer, and expression spans exclude opener, boundary spaces, and
closer. Nested source-token concatenation must round-trip the original bytes.
Both ring-independent and call-aware complete-document preflight recurse
through every nested wrapper exactly once in source order, including dead,
unreachable, and unselected source. A failure retains compiler status 2,
deterministic stderr, empty compiler stdout, and no partial unit, function,
artifact, or application publication.

Existing interpolation components, `DabModernBootstrapInterpolatedString`,
`DabNodeModernStringAppend`, direct-call argument lowering, and `Uncomplexify`
already provide recursive once-only left-to-right evaluation. Inner argument
computation completes before its enclosing call, while surrounding outer
components retain source order. Lone-splice identity and current static-folding
rules remain unchanged. No node, opcode, bytecode schema, assembler, loader,
VM, native, Ring, serializer, FFI, workflow, dependency, or toolchain change is
authorized.

Previously accepted Modern and Legacy source must retain byte-identical
assembly, artifacts, disassembly, runtime behavior, and output. Newly accepted
source is limited to forms rejected solely because an interpolated String
appeared recursively in an already supported EX-011 String or direct-call
position. Previously rejected malformed forms migrate only from the obsolete
EX-012 rejection or greedy quote accident to the diagnostics above. The runtime
remains suitable only for trusted local input; absence of a language depth cap
is not a sandbox or infinite-resource guarantee.

The mutable implementation is limited to exactly six repository paths:
`VERSION`; `src/compiler/modern_bootstrap_parser.rb`;
`spec/modern_string_interpolation_spec.rb`;
`spec/modern_source_fixture_spec.rb`; new
`test/modern_source/0114_nested_interpolation.dabmtest`; and
`test/modern_source/README.md`. Generated documentation must remain
byte-identical. Stop on a seventh path or any need for the excluded mechanisms.
Assign VERSION `0.0.90` only after exact live-master and merge-order
revalidation in the mutable task. Tests must cover recursive admission,
three-plus levels, recursive dead-source preflight, exact spans and delimiter
diagnostics, String/Regex/escape ownership, UTF-8 and newline failures,
effectful calls exactly once in source order, fixture 0114 determinism,
unchanged prior Modern and Legacy hashes, the authoritative complete gate on a
supported host, all eight exact-head CI jobs, and fresh exact-head review.

### Modern declared-return runtime representation for Dab 0.0.91

EX-038 deliberately replaces EX-002's metadata-only behavior for explicitly
declared Modern function results. Immediately before each such `RETURN`, Modern
lowering invokes one compiler-private normalization syscall. The syscall uses
the existing `SYSCALL` opcode, is absent from `SYSCALLS`, compiler builtins, and
source-callable `__` names, and returns the value that `RETURN` consumes. It
does not change the global `RETURN` opcode, Legacy lowering, functions without
explicit return metadata, bytecode schema, loader, stack-frame shape, or public
method surface.

Every non-`nil` numeric result is normalized once to its declared numeric
representation, regardless of whether it originated in a literal, parameter,
local, or call result. The accepted matrix remains every pair among `Fixnum`,
`Uint8`, `Uint16`, `Uint32`, `Uint64`, `Int8`, `Int16`, `Int32`, and `Int64`.
Narrowing and widening use modulo 2^N followed by two's-complement
interpretation for signed targets. Consequently `Int8(255)` is `-1`,
`Int8(128)` is `-128`, `Uint8(256)` is `0`, `Int16(511)` returned as `Int8` is
`-1`, `Int8(-1)` returned as `Uint16` is `65535`, and `Uint8(255)` returned as
`Int16` is `255`. `Fixnum` retains the implementation's signed 64-bit
representation.

The existing nullable-sentinel exception is preserved. `return nil` remains
legal for every currently supported declared Modern result type and returns
actual `NilClass`; it is tested before numeric normalization and is never
converted to zero, `false`, or an empty value. A nonnumeric value whose runtime
type exactly satisfies its declared result passes unchanged. Any other non-`nil`
runtime mismatch fails closed with a catchable `DabRuntimeError`; if uncaught,
the exact line is:

```text
vm: Modern return expected EXPECTED, got ACTUAL.
```

Public type spellings are used. Earlier effects and stdout remain, no call
result is published, later code does not execute, and no rollback occurs.

The private ABI validates malformed calls before semantic normalization, in
this exact order and with these exact uncaught messages:

```text
vm: internal Modern return normalization expects 2 arguments, got N.
vm: internal Modern return normalization requires a result register.
vm: internal Modern return normalization received an invalid value register.
vm: internal Modern return normalization received an invalid target register.
vm: internal Modern return normalization expects a supported declared result Class.
```

This boundary prevents an invalid or `RNIL` register from being mistaken for
the separately permitted `nil` value. It does not repair truncated stream
decoding, unknown syscall codes, or make hostile bytecode safe; the runtime
remains suitable only for trusted local input.

The EX-038 mutable change is limited to `VERSION`, the syscall declarations and
generated syscall header, Modern parser/requires and return lowering, one new
Modern return-normalization node, `src/cvm/syscalls.cpp`, the focused return,
call-result, and parameter specs, a new normalization spec, fixture inventory,
README, new fixture 0115, and only those existing fixture goldens whose Modern
declared returns necessarily acquire the new boundary. Any global `RETURN`,
Legacy, loader, frame, method-flag, public syscall, or unrelated golden change
is a stop condition. Tests must cover the complete 9x9 numeric matrix,
boundaries and provenance, `nil`, exact nonnumeric values, dynamic mismatches,
every malformed private-ABI branch, deterministic artifacts, Legacy
preservation, complete supported-host gates, ASan, and UBSan.

### Built-in explicit `to String` conversion for Dab 0.0.92

EX-036 adds one contextual, one-level form:

```text
ATOM to String
```

This is value conversion, not a checked cast. `as` and `as?` remain checked
casts, `to?` is deferred, and user-defined conversion declarations remain the
separate EX-037 contract. `to` and `String` are contextual; existing callable
identifiers such as `to()` and `to?()` remain valid.

The closed source set is exact `String`, `NilClass`, `Boolean`, `Fixnum`, every
signed `Int8`/`16`/`32`/`64`, and every unsigned `Uint8`/`16`/`32`/`64`.
`Regex`, `Object` or absent result metadata, `IntPtr`, and `Float` are not
supported. `String to String` returns the identical value without invoking the
converter. `nil` produces `nil`; Boolean produces lowercase `true` or `false`;
integers produce canonical untagged ASCII decimal, with one minus only for a
negative signed value and no plus, padding, grouping, prefix, suffix, width
tag, whitespace, locale, or exponent. Primitive results are owned Strings.

The form is admitted only in ordinary-call arguments, returned values, and
local initializer or reassignment slots, preserving each slot's existing left
ATOM subset. Thus `let text = 42 to String` is admitted, while a local slot that
does not currently admit an identifier does not gain `value to String` merely
through EX-036. Grouping, chains, operators, receiver calls, deeper call-result
arguments, and general expressions remain closed. A second contextual `to`
fails on that second token with:

```text
unexpected Modern conversion: chained conversions are not supported
```

Parenthesized forms remain non-candidates and retain the enclosing slot's
existing diagnostic on the first `(`.

Exactly one ASCII SPACE is required on each side of `to`. Recognized spacing
errors use:

```text
invalid Modern conversion: expected exactly one ASCII space before "to"
invalid Modern conversion: expected exactly one ASCII space after "to"
```

The target is exact case-sensitive contextual `String`; a wrong or missing
target uses `invalid Modern conversion target: expected String` on the target
token or missing-target position. The complete left atom is parsed and
preflighted first, then the target, then source-type admission. A statically
unsupported source fails on the complete left-ATOM span with:

```text
Modern conversion to String does not support ACTUAL
```

Compile-time failures have status 2, empty compiler stdout, and publish no
artifact or application, including in dead source.

Non-identity conversion lowers to a second private syscall using the existing
`SYSCALL` opcode. It validates exactly one value operand, a real result
register, and the closed runtime tag before formatting, and is not public or
source-callable. A valid call receiving an unsupported runtime type throws:

```text
vm: Modern conversion to String does not support ACTUAL.
```

Converter-local allocation failure throws:

```text
vm: Modern conversion to String failed: out of memory.
```

Both are catchable; uncaught status is 1, earlier effects remain, no String
result is published, later code does not run, and no rollback occurs. The
implementation must not call public `to_s`, use Ring override dispatch, or
route through generic Object formatting. Malformed private-ABI checks use
deterministic count, result-register, and value-register errors parallel to
EX-038. The trusted-local bytecode boundary remains unchanged.

The EX-036 mutable change is limited to `VERSION`, syscall declarations and
generated header, Modern parser/requires, one new String-conversion node,
`src/cvm/syscalls.cpp`, focused compiler/runtime specs, fixture inventory and
README, and new fixture 0116. No existing fixture golden should change. Tests
must cover every admitted type and boundary, every admitted slot, spacing,
target, chain and unsupported-type diagnostics, runtime mismatch and injected
allocation failure, private syscall visibility and malformed ABI, callable
`to` compatibility, Legacy preservation, deterministic artifacts, complete
supported-host gates, ASan, and UBSan.

### Implicit interpolation text conversion for Dab 0.0.93

EX-013 makes interpolation use the closed EX-036 conversion implicitly for
every expression already admitted by EX-011 and recursive EX-012. Source does
not write `#{42 to String}`, and EX-013 does not add `to` grammar inside a
splice. Exact `String` remains identity; `nil`, Boolean, `Fixnum`, and all
signed and unsigned integer widths use the exact EX-036 spelling and runtime
behavior. `Regex`, `Object` or absent result metadata, `IntPtr`, and `Float`
remain compile-time errors.

An unsupported splice fails on its complete inner expression span, excluding
the opener, boundary padding, and closer, with:

```text
Modern interpolation does not support ACTUAL
```

Inner parsing, reference, target, arity, member, argument, result, and nested
interpolation errors retain precedence. The failure has status 2, empty
compiler stdout, and publishes no artifact or application at every recursive
depth, including dead or unselected source.

Multiple and recursively nested splices evaluate exactly once from left to
right. Each expression completes and converts immediately before the next
splice. Nested direct-call arguments and inner interpolation complete before
their enclosing call. A conversion failure prevents every later expression;
earlier effects and stdout remain and there is no rollback. Runtime type and
allocation failures are exactly the EX-036 failures.

EX-013 preserves the bounded EX-011/EX-012 grammar and current left-associated
`String#+` lowering. It introduces no general expressions, grouping, chains,
receiver calls, public conversion method, opcode, schema, loader, or VM
mechanism; EX-035 separately owns the future `INTERPOLATE` opcode. A lone
String splice retains identity. Composed Strings retain the current trusted-
local limitation: current `String#+` construction can truncate an embedded NUL,
and EX-013 neither promises byte-exact NUL preservation nor repairs String
ownership. That requires separately authorized future work.

The EX-013 mutable change is limited to `VERSION`, the Modern parser and
existing interpolation node, affected interpolation/parameter/case/fixture
specs, fixture inventory and README, the existing 0091 and 0093 diagnostic
fixtures, and new fixture 0117. It must reuse EX-036 and may not touch C++,
syscall declarations, opcode/schema files, or generated native headers. Tests
must cover every admitted spelling and boundary, multiple effectful and nested
splices, exact order and failure cutoff, recursive unsupported types and dead
source, inherited EX-011/EX-012 near misses, String identity, the characterized
NUL limitation, deterministic artifacts, all earlier Modern and Legacy
fixtures, complete supported-host gates, and fresh exact-head review.

Example:

```ruby
class Client
  [from_libc]
  extern def socket(domain : Int32, type : Int32, protocol : Int32) : Int32

  def self.default
    Client.new
  end

  def connect(host : String, timeout : Int = 5)
    # ...
  end
end
```

A dedenting heredoc is one String expression:

```ruby
output.write(<<~HELP)
  Usage: tool [options]

  Options:
    -h, --help  show help
HELP
```

The body starts after the opening line and ends before a line containing only
the chosen identifier, with optional indentation. The common leading
indentation of nonblank body lines is removed. All remaining line breaks are
preserved, including the final line break immediately before the terminator.
`<<~IDENTIFIER` uses the same escapes and `#{...}` interpolation as an ordinary
double-quoted String. Raw heredoc syntax, if needed, remains a separate design
choice rather than changing this form contextually. This is the long-term
HEREDOC target; the Dab 0.1 roadmap delivers HEREDOC as its own later contract
after the narrower String and interpolation rows.

Annotations are metadata attached to the immediately following declaration.
They are general Ring inputs, not FFI-specific syntax:

```ruby
[from_libc]
[deprecated("use receive")]
extern def read(buffer : IntPtr, length : UInt64) : Int64
```

A lower Ring may interpret annotation metadata by running code that validates
or transforms the declaration, generates additional declarations, records
metadata, or installs an implementation through an FFI. `from_libc` is an
ordinary annotation defined by a lower Ring, not a compiler-reserved
annotation.

An annotation processor is an ordinary function visible from a lower Ring:

```ruby
def from_libc(declaration : Function, symbol : String? = nil)
  # attach an FFI implementation
end
```

The annotated declaration is passed implicitly as the first argument, followed
by the arguments written in the annotation. Therefore:

```ruby
[from_libc("read")]
extern def system_read(buffer : IntPtr, length : UInt64) : Int64
```

invokes the equivalent of `from_libc(declaration, "read")` during Ring
materialization. Processor lookup and argument checking use ordinary callable
rules. A missing processor or incompatible signature is a compilation error.
Dab does not introduce a separate annotation-processor declaration form.

Stacked annotations execute once in top-to-bottom source order. Each processor
observes the declaration state produced by every preceding processor:

```ruby
[generate_accessors]
[validate_api]
class User
end
```

Here `generate_accessors` runs first and `validate_api` sees its changes.

Annotation arguments are restricted to immutable metadata expressions:

- scalar literals;
- compile-time-resolvable declaration references;
- recursively immutable array, set, and map literals containing permitted
  metadata values.

Named annotation arguments use ordinary keyword syntax. Calls, construction,
assignment, mutation, field access, and other arbitrary expressions are not
valid annotation arguments:

```ruby
[deprecated("use receive", since: "0.2")]
[from_library(LibC, symbol: "read")]
[roles(["admin", "editor"])]

[from_library(find_library())] # compile-time error
[generated(counter += 1)]      # compile-time error
```

Annotation processors may still perform arbitrary work permitted to their
Ring. The restriction keeps attached metadata declarative and inspectable
without implicitly evaluating user code.

`extern def` supplies a callable signature without a Dab body. Dab has no
separate conventional build/link phase: lower Rings and their annotations
provide concrete implementations, including platform-specific FFI bindings.
An unresolved `extern def` may persist across any number of Rings and be
materialized by a much later Ring. Its signature remains available for static
checking throughout that period.

Calling an unresolved external declaration raises a catchable runtime
`NotMaterializedError`. If Ring N installs an implementation into its output
image, Ring N itself still observes the unresolved input declaration. The
implementation becomes callable only when Ring N+1 starts from that output
image, and remains callable in subsequent Rings and the final application
unless another later transformation changes it.

Rings are general transformations of a structural VM definition image, not
append-only linkage layers and not successive periods of application
execution. A Ring program may inspect the declaration and metadata objects in
its input image; execute transformation code in an isolated scratch VM; and
add, remove, replace, or mutate classes, protocols, functions, methods,
implementations, global declarations, annotations, metadata, and other
structural VM definitions.

The scratch VM has a temporary heap so transformation code can use ordinary Dab
objects. That heap is never serialized into the next Ring. Arbitrary instances
created while a Ring runs, their identities, and their object graphs disappear
when that Ring finishes.

Each Ring therefore has three strictly separated environments:

- an immutable executable input world loaded from the previous Ring's image;
- an ephemeral scratch execution environment layered over that input;
- a mutable, non-executable candidate-output image initialized from the input
  and populated through transformation APIs.

Ring transformation source may declare executable scratch helpers:

```ruby
foo()

scratch def foo : Nil
  puts("transformation helper")
end
```

A `scratch def` is compiled into the current Ring's scratch execution world,
may call input-world declarations and other scratch helpers, and may use
transformation APIs. Scratch helper declaration lookup does not depend on
textual order, so the call above is valid. A scratch helper cannot call or
instantiate candidate declarations through ordinary syntax.

Scratch helpers and everything reachable only from them disappear with the
Ring's scratch heap and are never serialized. `scratch def` is valid only in a
manifest-declared Ring transformation source unit; it is invalid in the CLI
entry unit and cannot define persistent application behavior. Ordinary `def`
always contributes a persistent candidate declaration and never doubles as a
same-Ring helper.

Ordinary name lookup, dispatch, reflection, allocation, and type checks during
Ring N consult only its immutable input world. Candidate definitions may be
inspected and composed through explicit transformation handles, but those
handles are image-builder metadata, not runtime class or function objects.
They cannot be instantiated, invoked, or discovered through ordinary
reflection in Ring N.

Transformation queries such as `class_exists?` observe the evolving candidate
image, including mutations already recorded earlier in the same Ring. This
allows generators to conditionally create, inspect, extend, or connect
candidate definitions. It does not make those definitions executable in the
current Ring. Every executable mutation becomes observable only after the
candidate has been validated, published, and loaded as Ring N+1's input.

### Deterministic Ring phase order

Every Ring uses this exact phase sequence:

1. **Collect declarations and scratch helpers.** Parse and resolve every source
   unit in the Ring's ordered manifest. Collect ordinary declarations, pending
   extensions, and `scratch def` helpers without running user transformation
   code. Candidate bodies resolve against the candidate declaration graph;
   scratch bodies resolve only against input-world declarations, other scratch
   helpers, and transformation APIs.
2. **Install ordinary declarations.** Add classes, protocols, declared fields,
   methods, functions, global definitions, and external signatures to the
   candidate image. This establishes the complete base declaration graph for
   later processors.
3. **Process annotations.** Process annotated members and declarations against
   the candidate metadata.
4. **Install extensions.** Apply declarative extensions to the annotated base
   graph.
5. **Execute manual transformation code.** Run ordinary top-level Ring
   statements and their scratch helpers against the immutable input VM while
   their transformation APIs inspect and mutate the assembled candidate image.
6. **Validate and publish.** Validate the complete candidate atomically. On
   success, serialize it as the next Ring's input; on failure, discard it.

The Ring manifest's source-unit order is semantically significant and is part
of the reproducible Ring input. Within one source unit, textual declaration or
statement order provides the next ordering key.

Annotation processing is deterministic:

- annotated fields and methods inside a type are processed in textual member
  order;
- stacked annotations on one declaration run top-to-bottom;
- annotations on the enclosing class or protocol run after its member
  annotations;
- top-level declarations are processed in manifest source-unit order and then
  textual declaration order;
- ordinary declarations generated by an annotation enter the candidate
  immediately and are visible to later transformation queries;
- extensions generated by annotations are queued after source-declared
  extensions in their creation order.

Extensions run after ordinary annotations so they may explicitly add to,
replace, wrap, or delete annotation-generated methods. Their installation order
is:

1. extension history inherited from earlier Rings;
2. source-declared extensions in manifest source-unit order and textual order;
3. annotation-generated extensions in creation order.

Annotations attached to an extension or one of its members run immediately
before that extension is installed. Within the resulting method chain, the
already approved layering rule remains: later extensions are outermost.

Manual top-level transformation statements run last, in manifest source-unit
order and textual statement order. ORM-style code may use input-world database
or FFI capabilities to create scratch objects and may inspect the fully
assembled candidate through transformation queries. Candidate mutations made
by manual code are ordered by call sequence and follow declarative extensions.
None of the candidate behavior becomes executable in the current Ring.

The persisted Ring result contains only validated structural state needed to
construct the next VM image: declaration identities and contracts, layouts and
GC tracing maps, executable bodies, extension and installation history,
materialized external implementations, initializer programs, metadata, and
literal payloads explicitly representable in the image format. Materializing
or replacing an `extern def` implementation is an ordinary instance of this
capability, not a privileged operation with a separate replacement rule.

Replacing a class is distinct from removing it and later declaring the same
name. An in-place replacement preserves the structural class identity, subtype
relationships, and static type references recorded in the unified image.
Removing a class ends that identity; a later declaration with the same name
creates a new, unrelated class and does not rebind old references.

Dab 0.1 introduces no dedicated class-layout migration syntax, automatic
instance migration, or migration hook for in-place class replacement because
no application instance heap crosses a Ring boundary. Scratch objects remain
tied to Ring N's immutable input class layout. A replacement recorded in Ring
N's candidate output never changes or reinterprets those scratch objects.

A replacement may change declared fields, byte layout, or the GC tracing map.
Before the application image can be sealed, the VM must validate the final
layout against every surviving field access, method body, type contract, and GC
descriptor in the complete image. Stale offsets and stale tracing assumptions
must be regenerated or cause publication to fail. This is layout validation of
one closed image, not migration of live application instances.

The next Ring compiles against the declarations and signatures present in the
transformed world. A transformation changes that new world and Rings derived
from it, while earlier Ring snapshots remain unchanged. Annotations are one
metadata-driven way to request transformations, but Ring code may also perform
them directly, as in Dab's ORM generator.

Every successfully completed Ring produces a complete, internally valid
structural image capable of booting the next scratch transformation VM. It does
not start the application. Source for Ring N is compiled against the static
declaration world produced by Ring N-1. Ring N cannot use a class, method,
function, implementation, extension, or other structural change that it adds
to its candidate output. Those transformed declarations become both
statically and dynamically visible only when Ring N+1 is compiled and started.

Producing a Ring is transactional with respect to VM state. Ring execution
records mutations in an isolated candidate-output builder without mutating its
execution world. Only successful execution followed by successful world
validation publishes the complete next snapshot. An uncaught error or invalid
resulting world discards the candidate; the previous Ring snapshot remains
unchanged, and no partial snapshot may become another Ring's input. Effects
already performed outside the VM through FFI or I/O are not automatically
rolled back.

Ring code has exactly the runtime capabilities exposed by its input VM world.
Rings receive no additional implicit access to host APIs and are not subject to
a separate Ring-only sandbox. If a lower Ring materializes filesystem,
network, database, or FFI functionality, higher Ring code may use it under the
same rules as ordinary code. A VM world that does not expose such functionality
cannot perform those effects.

### Closed application lifecycle

A Dab application is one closed system assembled before runtime:

1. Rings execute in order, each transforming an isolated candidate structural
   image and using only an ephemeral scratch heap.
2. Each successful Ring publishes structural definitions for the next Ring;
   no application object heap is carried forward.
3. After the final Ring, the VM combines all surviving definitions into one
   unified image.
4. Whole-image validation resolves layouts, GC tracing maps, dispatch,
   generics, extensions, globals, external materializations, and every static
   reference against that final world.
5. Final optimization runs only after that unified world is known.
6. The image is sealed, a fresh runtime heap and runtime global state are
   created, and only then does application execution begin.

Sealing is a hard semantic boundary. During application execution, the
structural image is immutable:

- classes, protocols, layouts, method tables, functions, extensions,
  conformances, and namespace declarations cannot be added, removed, or
  replaced;
- reflection may inspect structural definitions but cannot mutate them;
- runtime `eval`, dynamic code loading, hot class replacement, and
  post-startup extension installation are not part of Dab 0.1.

Runtime objects, their mutable fields, mutable globals, collections, and
external state remain mutable under their ordinary contracts. Dynamic dispatch
also remains dynamic, but it resolves within the fixed method tables of the
sealed image. A statically visible attempt to mutate structural state is a
compile-time error; a dynamic or reflective attempt fails with a structural
mutation error.

The application does not run for a while under Ring N and then continue under
Ring N+1. Rings are build-time world-construction stages even though they
execute ordinary Dab code to perform their transformations. Supporting
live-image upgrades after application startup would be a different feature and
is not part of Dab 0.1.

## 2. Universal object model and types

- Everything is an `Object`, including `nil`.
- An unannotated variable and a variable annotated `: any` have identical
  dynamic semantics.
- The compiler may prove and track a more precise flow type for an `any`
  variable, but this does not change its declared type or prevent later
  assignment of another type.
- Calls through `any` use dynamic dispatch.
- A reference annotated `: Object` exposes only the compile-time `Object`
  interface. It does not permit arbitrary dynamic calls.
- Subtyping is nominal.
- A class has at most one superclass and may implement multiple protocols.

The type forms are:

```ruby
Bar          # Bar or any subclass
exact Bar    # exactly Bar
Bar?         # Bar, any subclass, or nil
exact Bar?   # exactly Bar or nil
```

Nullable syntax is union sugar:

```ruby
Bar?       == Bar | Nil
exact Bar? == exact Bar | Nil
Bar??      == Bar?
```

`nil` is the singleton value and the sole instance of the final immutable type
`Nil`. Because `Nil` is final, `Nil` and `exact Nil` are the same contract.
Nullable unions are normalized by flattening nested unions and removing
duplicate members. `Optional[Bar]` is not an alias for `Bar?`; the name remains
available for a possible explicit wrapper type in later design.

Arbitrary unions are part of the public type system:

```ruby
let pet : Dog | Cat
```

Unions are reified contracts over transparent runtime values, not wrapper
objects. Normalization flattens nested unions, removes duplicates, and removes
members already covered by a broader member:

```ruby
Dog | Dog          == Dog
Poodle | Dog       == Dog
Dog | Animal       == Animal
exact Dog | Dog    == Dog
Dog | Nil          == Dog?
```

A method call on a union is valid only when the exact positional/keyword call,
argument types, parameter names, receiver constness, and mutability are valid
independently for every member. Return types are combined into a normalized
union:

```ruby
let pet : Dog | Cat
let sound = pet.sound # Bark | Meow when the branch methods return those types
```

Type-level `!` is not used. It is reserved for mutation-capable method names.
For a final class, `Bar` and `exact Bar` are equivalent.

Examples:

```ruby
var dynamic_value                 # implicit any; dynamic calls allowed
var explicit_dynamic : any        # identical to the line above
var object_only : Object          # only Object's static interface is visible
let token : const exact Token?    # read-only exact Token or nil
```

The core access distinction is:

| Static form | Accepted values | Member access |
| --- | --- | --- |
| unannotated or `: any` | any object, including `nil` | dynamic dispatch; an unavailable method fails at runtime |
| `: Object` | any object | only members in the compile-time `Object` interface |
| `: const any` | any object through a read-only view | dynamic dispatch subject to the compile-time and runtime mutability checks |
| `: T?` | `T`, any subclass of `T`, or `nil` | requires narrowing, optional chaining, or checked unwrap before ordinary typed access |

Truthiness does not bypass this distinction: conditions call the `truthy?`
method guaranteed by `Object`. Optional chaining first performs the fixed
`nil` check and then uses the ordinary static or dynamic dispatch rule of the
remaining receiver contract.

### Generics and variance

Dab uses nominal parametric generics with square-bracket syntax:

```ruby
class Box[T]
  var @value : T

  initialize(value : T)
    @value = value
  end

  def value : T
    @value
  end
end

let names : Array[String]
let lookup : Map[String, User]
let box = Box[Int].new(42)
```

`class Box[T]` introduces a type parameter; `Box[String]` applies one.
Equality intentionally retains the relational `equality with String` syntax.
C++-style template metaprogramming, duck-typed instantiation, and semantic
specialization are not part of Dab 0.1. A compiler may monomorphize generic
code as an optimization, but this cannot change language semantics.

Generic arguments are reified at runtime:

- objects retain their applied generic arguments as runtime type metadata;
- VM contract checks inspect those arguments;
- dynamic operations must preserve the reified argument contract;
- implementations for different arguments may still share generated code.

Reified contracts are not first-class source-language values in Dab 0.1.
Source code may use them through `is`, `as`, and an in-scope generic parameter
such as `T`, but cannot retrieve the complete descriptor from a value. There
is no `typeof` operator or public reflection accessor for it. `value.class`
continues to expose only nominal runtime class identity.

Every closed nominal generic application is an interned runtime class object.
Applications with different nominal arguments have distinct type identity,
runtime metadata, and `@@` class state even when they share executable code:

```ruby
Box[String] == Box[String] # true
Box[String] == Box[Int]    # false
Box == Box[any]            # true
```

An `exact` refinement remains a contract rather than a new nominal generic
source declaration. `Box[exact Dog]` and `Box[Dog]` retain different reified
argument contracts: the former accepts only values whose runtime class is
exactly `Dog`, while the latter also accepts subclasses. Invariant generic
assignability therefore makes neither application implicitly assignable to the
other.

Whether those contracts use one runtime class-state identity or distinct
applied descriptors is now explicitly unresolved. They may share executable
code and layout, but sharing `@@` state or contract-specific closed extensions
can violate the exact contract. The earlier shared-state rule is suspended
pending parked question 7A.

Variance projections such as `Array[out Animal]` are type views, not
constructible class objects.

Generic parameters are invariant by default. Declaration-site variance is
explicit:

```ruby
protocol ReadableArray[out T]
  def at(index : Int) : T
end

protocol Sink[in T]
  def push!(value : T) : Nil
end

class Array[T]
  # Mutable Array both produces and consumes T, so T remains invariant.
end
```

`out T` may appear only in type-safe output positions; `in T` may appear only
in type-safe input positions. Dab also supports use-site variance projections:

```ruby
def inspect(animals : const Array[out Animal])
  let animal : Animal = animals[0] # allowed
  animals.push!(Dog.new)           # compile-time error
end

def add_dog(animals : Array[in Dog])
  animals.push!(Dog.new)           # allowed
  let value : Object = animals[0]  # only Object can be guaranteed
end
```

An `out Animal` projection may refer to `Array[Dog]`, `Array[Poodle]`, or
another unknown `Animal` subtype, so no value can be inserted through that
projection. An `in Dog` projection may refer to `Array[Dog]` or a container of
a Dog supertype, so it accepts `Dog` but can return only `Object`.

`const Array[out Animal]` additionally prevents mutation of the array itself.
Because `const` is shallow, a mutable element reference obtained from the array
may still mutate the element.

A variance projection restricts operations according to their signatures; it
does not by itself freeze the container. Through mutable `Array[out Animal]`,
an operation such as `clear!` or `reverse!` remains available when its
signature does not consume a `T`. An operation such as `push!(value : T)` is
unavailable because the projection cannot prove which hidden `Animal` subtype
the underlying array accepts. Adding `const` rejects both categories of
receiver mutation.

An unapplied generic type supplies `any` for every parameter:

```ruby
Array       # Array[any]
Map         # Map[any, any]
Set         # Set[any]
```

This is a concrete dynamic element contract, not erasure or an existential
view; the `any` arguments remain reified. Because generic parameters are
invariant by default, `Array[Int]` is not assignable to `Array[any]`, and
`Array[any]` is not assignable to `Array[Int]`. Code that wants fully dynamic
interaction with an arbitrary array may erase the complete receiver to `any`
and use checked dynamic dispatch. Dab 0.1 does not currently define an
`Array[_]` existential view.

Partial application is invalid:

```ruby
Map[String]       # compile-time error: Map requires two arguments
Map[String, any]  # valid
```

Explicit generic arguments remain available. A previously considered rule
that inferred class arguments only for `Box.new(...)` was rejected as
inconsistent with ordinary class-method calls such as `Box.count!(...)`.
Instead, an unapplied generic class used as a call receiver triggers the same
inference for constructors and all class methods:

```ruby
Box.new(42)     # Box[Int].new(42)
Box.count!(42)  # Box[Int].count!(42)
```

The compiler infers every class argument from the call arguments, the selected
member signature, and an expected result type supplied by the immediate
expression context:

```ruby
let dogs : Box[Dog] = Box.empty  # Box[Dog].empty
```

If the complete application cannot be inferred uniquely, compilation fails
and the caller must write the applied class explicitly. It never silently
falls back to `any` at a class-member call. This call-site rule does not change
the meaning of bare `Box` in a type annotation, which remains `Box[any]`.
Generic method inference, described below, uses the same inputs and uniqueness
requirement.

For example, if `Container[T].initialize(capacity : Int)` neither accepts nor
returns a value involving `T`, `Container.new(16)` cannot infer `T` and is a
compile-time error. The caller must write an application such as
`Container[String].new(16)` or supply an expected result type that determines
`T`.

One previously proposed inference rule preserved the most precise known
argument contract, including `exact`:

```ruby
let precise = Box.new(Dog.new)              # Box[exact Dog]
let widened : Box[Dog] = Box.new(Dog.new)   # expected type widens T
```

That rule is not yet normative: parked question 7A must decide whether
constructor inference should instead produce nominal `Box[Dog]` by default and
require exactness explicitly. Either choice remains compiler and VM contract
metadata and does not require a source-level type-reflection operator.

Generic upper bounds use `<`, matching nominal subclass syntax and reserving
`:` for value type annotations:

```ruby
class Kennel[T < Animal]
end

class Index[K < Hashable, V]
end
```

A bound includes the named type itself as well as its nominal subtypes or
implementations. Multiple bounds use `&`:

```ruby
class Kennel[T < Animal & Trainable & Serializable]
end
```

A bound list may contain at most one concrete class and any number of
protocols. In this context, `&` is constraint conjunction; it does not
introduce general-purpose intersection types.

Methods may introduce their own generic parameters:

```ruby
def identity[T](value : T) : T
  value
end

def sort[T < Comparable](values : Array[T]) : Array[T]
  # ...
end

let inferred = identity(42)
let explicit = identity[Int](42)
```

A generic method is one parametrically checked implementation, not a family of
type-overloaded methods.

## 3. Protocols

- Protocol conformance is nominal.
- Protocols may require methods, including zero-argument methods used with
  property-style call syntax.
- Protocols may provide stateless default method implementations.
- Protocols have no storage and no constructors.
- A class implementation overrides a protocol default.
- Parameter names and receiver mutability are part of a protocol requirement.

Class inheritance and protocol conformance share one `<` clause. Multiple
requirements use `&`, consistently with generic bounds:

```ruby
class CachedMultiplier <
  Multiplier &
  Function[(value : Int) -> Int] &
  Hashable
end
```

At most one entry may be a concrete superclass; every other entry must be a
protocol. When the clause contains only protocols, the concrete superclass is
implicitly `Object`:

```ruby
class Multiplier < Function[(value : Int) -> Int]
end
```

## 4. `nil`, `Nil`, nullable access, and truthiness

- `T?` is the union `T | Nil`, not an Optional wrapper object.
- Ordinary access through a nullable static type is forbidden until the
  compiler proves that the value is not `nil`.
- Supported ways to handle a nullable value include flow narrowing, optional
  chaining, and an explicit checked unwrap.
- A dynamic call through `any` remains permitted; dispatching it on `nil` may
  raise the normal catchable dispatch error.
- Optional chaining on `any` first checks for `nil` and then performs ordinary
  dynamic dispatch. It suppresses only a nil-receiver failure, not an
  unknown-method failure on another object.
- Nullable values use their contained object or `nil` directly. The VM has no
  separate Optional instance dispatch or wrapper method table.
- `is` accepts type expressions and narrows unions in both control-flow
  branches. `is Dog` includes subclasses; `is exact Dog` tests only runtime
  class `Dog`. The false branch subtracts the tested type as precisely as the
  compiler's type algebra can represent.
- `nil?` is a reserved, non-overridable language predicate rather than an
  ordinary dynamically dispatched method. `value.nil?` is semantically
  equivalent to `value is Nil`: it returns `true` only for `nil`, returns
  `false` for every other object, and may be called through a const receiver.
- The compiler applies the same flow narrowing to `nil?` as to `is Nil`. The
  true branch narrows to `Nil`; the false branch removes `Nil`. A terminating
  postfix guard therefore narrows every continuing path:

  ```ruby
  let value : Int? = Int.parse(text)
  raise ParseError.new("invalid integer") if value.nil?

  # value : Int
  use_integer(value)
  ```

- No class, protocol, extension, or Ring may declare, replace, wrap, delete, or
  otherwise intercept the instance selector `nil?`.
- Every condition and logical truthiness check invokes `truthy?`.
- `Object#truthy?` returns `true` by default. Built-in and user-defined classes
  may override it.
- `truthy?` is non-mutating, must return exactly `Bool`, is callable through a
  `const` receiver, and may raise an ordinary catchable runtime error.

```ruby
class Object
  def truthy?
    true
  end
end

class QueryResults
  def truthy?
    !empty?
  end
end
```

The standard built-in behavior makes the following values falsey:

- `false`;
- `nil`;
- numeric zero;
- an empty string;
- an empty collection.

Every other built-in value is truthy.

### Checked casts

`as` is a checked type cast, not value conversion:

```ruby
let dog = pet as Dog
let direct_dog = pet as exact Dog
let nullable = value as Dog?
let dynamic = value as any
```

A proven upcast needs no runtime check. A possible downcast or union extraction
performs a runtime check and raises a catchable `TypeCastError` on failure. A
provably disjoint plain `as` cast is a compile-time error. Successful results
have exactly the requested static contract. Conversions such as String to
number remain explicit methods.

`as?` is the non-throwing safe cast:

```ruby
let dog = value as? Dog        # Dog?
let exact_dog = value as? exact Dog # exact Dog?
```

The source is evaluated exactly once. Failure returns `nil`, and nullable union
normalization prevents another layer when the target already includes
`Nil`. A provably impossible `as?` cast emits a warning and is
constant-folded to `nil` rather than rejected.

When the target already includes `Nil`, a failed safe cast and a successfully
cast `nil` are intentionally indistinguishable. Code that needs
the distinction uses `is` or a future explicit result type.

## 5. Bindings, fields, and reference mutability

Binding mutability and reference mutability are separate:

```ruby
let a : Foo          # fixed binding, mutable-capable reference
var b : Foo          # reassignable binding, mutable-capable reference

let c : const Foo    # fixed binding, read-only reference
var d : const Foo    # reassignable binding, read-only reference
```

- `let` prevents rebinding.
- `var` permits rebinding.
- Parameters are immutable bindings by default.
- Binding immutability does not freeze the referenced object.
- `const` is shallow, not transitive.
- A mutable reference obtained through a const receiver may mutate the child
  object, but direct mutation of the const receiver is forbidden.
- Fields also use `let` and `var`.

### Immutable classes

A class may declare that its instances are immutable after construction:

```ruby
immutable class Foo
  # ...
end
```

For an immutable class, mutable-capable and const receiver views are the same
contract. The type algebra therefore normalizes `const Foo` to `Foo`, and APIs
do not acquire distinct overloads, generic applications, or runtime checks
from writing the redundant const form.

`String` is an immutable class in Dab 0.1:

```ruby
String == const String
```

String operations that conceptually modify text return a new String rather
than altering the existing instance. The compiler and VM must prevent
post-construction instance mutation. The precise field, initializer, subclass,
dynamic-field, internal-cache, and class-object-state restrictions remain in
parked question 7G.

Ordinary String operations are character-oriented. A `Character` is one
extended grapheme cluster according to the Unicode data version pinned for the
Dab release. Iterating a String yields those Character values, so a
user-perceived character such as a base letter plus combining marks is not
silently split into unrelated elements. Collection-style String operations
such as `any?` use the same Character iteration.

`String#unicode_scalars` remains available as an explicitly lower-level view
for algorithms whose contract is defined in Unicode scalar values, such as the
locale-independent tie-break ordering used by `wordfreq`. Byte access is a
separate encoding operation and is not the default String iteration model.

`Character#letter?` and `Character#number?` return true when the grapheme
cluster contains at least one scalar with the corresponding Unicode Letter or
Number general category. They use the same pinned Unicode data as segmentation
and normalization.

`Path` is also immutable:

```ruby
Path == const Path
```

Joining, normalization, parent, filename, extension, and similar path
operations return new Path values. A Path does not mutate merely because the
process working directory changes; resolution against a working directory is
an explicit operation that produces another value.

`Path.new(text : String)` constructs a lexical Path value. Construction
performs no filesystem access, does not require the path to exist, and preserves
whether the supplied form is relative or absolute. It preserves literal `.`
and `..` segments rather than cleaning them automatically. Filesystem errors
belong to later operations that actually open, inspect, or modify a path.

Path uses `/` for lexical joining:

```ruby
let config = current_directory / "config" / "dab.toml"
```

The operator has one callable contract whose right operand is `Path | String`;
this is union-typed argument handling, not overloading. It returns a new Path
and performs no filesystem access. The right operand must be relative. An
absolute Path or absolute String component is an invalid join rather than a
request to discard the left operand; its exact public error class remains part
of the Path error taxonomy. Joining also preserves literal `.` and `..`
segments.

Lexical cleanup is explicit:

```ruby
let path = Path.new("reports/./drafts/../final.txt")
let cleaned = path.normalized
```

`normalized : Path` is a zero-argument method that returns a new Path. It
performs lexical normalization only: it does not access the filesystem, inspect
symlinks, require the path to exist, or claim to produce a canonical filesystem
identity. Leading `..` segments that cannot be resolved are preserved in a
relative Path. An absolute Path cannot traverse above its root, so excess
leading `..` segments collapse at that root:

```ruby
Path.new("../../foo").normalized   # "../../foo"
Path.new("/../../foo").normalized  # "/foo"
```

Filesystem canonicalization and symlink resolution, if provided, are separate
operations.

Dab 0.1 standardizes locale-independent normalized Unicode default case
folding:

```ruby
let folded : String = text.normalized_casefold
```

The `normalized_casefold : String` instance method on String is the canonical
general-purpose operation:

```text
NFC(DEFAULT_CASE_FOLD(NFC(self)))
```

It returns a new immutable NFC String and may expand one input scalar into
several output scalars. Canonically equivalent inputs therefore produce the
same folded result. Its behavior is defined by a Unicode data version pinned
for the Dab release and cannot vary with the host locale or platform Unicode
version. Raw normalization and unnormalized case-folding primitives, if
exposed, belong to an explicitly lower-level Unicode API rather than ordinary
String usage.

The lower-level standard-library Unicode surface may also expose raw canonical
NFC normalization that returns a new immutable String. Dab 0.1 does not treat
canonically equivalent scalar sequences as different text when an API
explicitly requests NFC. The spelling and representation of those lower-level
normalization forms remain open.

The Unicode surface also provides default word-boundary segmentation from the
same pinned Unicode data version. Its general iterator and segment API remain
open, but behavior cannot depend on the host locale or a platform library's
unversioned defaults.

The initial implementation is intentionally materialized by a lower Ring
through a pinned native Unicode FFI provider. The provider, native ABI, and
allocation strategy are implementation details; Dab code observes only the
stable String `normalized_casefold` contract and ordinary Dab errors.

## 6. Methods, properties, and mutation

- `def` always introduces an ordinary dispatchable method. Special
  construction and equality declarations do not use it.
- Properties are zero-argument methods, not a separate language feature.
- A normal method is non-mutating by default.
- `mutable def run` explicitly declares a mutation-capable method whose name is
  `run`.
- `def run!` declares a method whose name is `run!`; the bang is a language
  guarantee that the method is mutation-capable.
- A bang method cannot be declared const and cannot be called through a const
  reference.
- `def run!` and `mutable def run` are different methods.
- Every ordinary callable name ending in `?` has the guaranteed return contract
  `Bool`. When its return annotation is omitted, `: Bool` is implicit. Writing
  an explicit non-`Bool` return annotation is a compile-time error.
- The predicate guarantee applies to functions, instance methods, class-object
  methods, protocol requirements, and `extern def` declarations. It does not
  apply when `?` belongs to another syntactic form rather than the callable
  name, including `as?`, optional chaining, and conditional keyword labels such
  as `top?:`.
- Return annotations are optional. When omitted, the compiler uses the most
  precise safe return contract it can prove and falls back to `any` when it
  cannot prove a narrower contract. A method whose normally completing paths
  produce only `nil` therefore needs no explicit `: Nil`.
- An explicit return annotation remains a checked callable contract: every
  normally returned value must satisfy it.

Examples:

```ruby
def size : Int
  # callable through Foo and const Foo
end

mutable def clear
  # callable only through Foo
end

def run!
  # selector is run! and the method is always mutation-capable
end

def empty?
  # implicit return contract: Bool
end
```

For dynamically typed const references:

```ruby
var value : const any = object

value.size     # allowed
value.run!     # compile-time error because the selector is visibly mutable
value.sneaky_method_that_is_mutable_but_without_a_bang
               # dynamic call; raises MutabilityError if the resolved method
               # is mutation-capable
```

Receiver mutability is part of override and protocol compatibility:

- a mutation-capable implementation cannot satisfy or override a const
  requirement;
- a const implementation may satisfy a mutable non-bang requirement;
- a bang method remains mutation-capable in every override.

## 7. Dispatch, inheritance, and final declarations

- Instance methods are dynamically dispatched and overridable by default.
- `final def` prevents overriding a specific method.
- `final class` prevents subclassing.
- The compiler may use static dispatch when the receiver or method is provably
  final.
- Dab has no type-based method overloading.
- Dab has no arity-based method overloading.
- A class has at most one method declaration for a given name.
- Different accepted runtime types are handled explicitly inside one
  dynamically typed method.
- Different supported arities are represented with default parameters or
  a final variadic parameter rather than multiple declarations.

## 8. Arguments and callable contracts

Every declared parameter may be supplied positionally or by name:

```ruby
def connect(host : String, timeout : Int = 5)
end

object.connect("foo.com")
object.connect(host: "foo.com")
object.connect("foo.com", timeout: 2)
object.connect(host: "foo.com", timeout: 2)
object.connect(timeout: 2, host: "foo.com")
```

Argument binding follows these rules:

- positional arguments bind left-to-right;
- keyword arguments bind by parameter name and may appear in any order;
- after the first keyword argument, no positional argument may follow;
- a parameter cannot be supplied twice;
- every required parameter must be supplied.

Therefore these calls are invalid:

```ruby
object.connect(host: "foo.com", 2)
object.connect(timeout: 2, "foo.com")
object.connect("foo.com", host: "bar.com")
object.connect(timeout: 2)
```

Because every parameter is keyword-addressable, parameter names are part of
the public callable contract:

- overrides must preserve parameter names;
- protocol implementations must preserve parameter names;
- reflection exposes the canonical parameter names;
- renaming a parameter of a public method is an API-breaking change.

Default arguments are restricted to literals: `nil`, booleans, numbers,
strings, and recursively literal Array, Set, and Map values. Calls, variable
references, computed expressions, and object construction are not allowed as
defaults. Nontrivial defaults belong in the method body.

Conditional keyword arguments forward a nullable value while preserving the
callee's declared default:

```ruby
def connect(host : String, timeout : Int = 5)
end

var timeout : Int? = nil
connect(host: "example.com", timeout?: timeout) # equivalent to omitting timeout

timeout = 0
connect(host: "example.com", timeout?: timeout) # passes timeout: 0
```

The `?` belongs to the argument label: `name?: expression` means “supply
`name:` only when the expression is not `nil`.” Its rules are:

- the expression is evaluated exactly once at its ordinary argument-evaluation
  position;
- only `nil` causes omission; falsey values such as `false`, `0`, `""`, and
  empty collections are passed normally;
- after excluding `Nil`, the expression's remaining type must satisfy the
  declared parameter contract;
- the target parameter must declare a default, because omission must be a valid
  call;
- the default is materialized exactly as if the argument had not appeared; and
- supplying both `name:` and `name?:`, or two conditional arguments for the
  same parameter, is a compile-time duplicate-argument error regardless of
  their runtime values.

Conditional keyword arguments do not make explicit `nil` mean omission:
`name: nil` remains an ordinary supplied value and must satisfy the parameter's
declared type.

Collection literal syntax is:

```ruby
[1, 2, 3]                         # Array[Int]
{"read", "write"}                 # Set[String]
{"host": "localhost", "port": 80} # Map[String, Object]

[]  # empty Array[any]
{}  # empty Map[any, any]
{,} # empty Set[any]
```

Set and Map literals share braces. A key-value colon distinguishes a non-empty
Map from a non-empty Set. Empty literals are never contextually reinterpreted:
`{}` is always Map and `{,}` is always Set. Expected types may infer their
generic arguments, but cannot change which collection class the literal
materializes.

Every evaluation of a collection literal creates a fresh collection. In
particular, a collection used as a default argument is created separately for
each omitted call and is never shared between invocations:

```ruby
def process(items : Array[String] = [])
  # ...
end

def configure(options : Map[String, Object] = {})
  # ...
end

def authorize(roles : Set[String] = {,})
  # ...
end
```

Outside a default or metadata expression, collection elements and entries may
be arbitrary ordinary expressions. Inside a default or metadata expression,
they must recursively be permitted literals.

Map access uses ordinary index syntax:

```ruby
counts[word] = 0 unless counts.has?(word)
counts[word] += 1
```

For `Map[K, V]`, `has?(key : K)` returns `Bool`. `map[key]` returns `V` when
the key exists and raises the ordinary missing-key error otherwise;
`map[key] = value` requires mutable access to the Map and stores a `V`.
Compound indexed assignment evaluates the receiver and key exactly once,
performs the corresponding operation on the retrieved value, and writes the
result through the indexed setter. It has the same missing-key behavior as the
indexed getter, which is why the example initializes the entry first.

`Map#entries` returns a fresh mutable `Array[MapEntry[K, V]]` snapshot of the
entries present when the call begins. It is available through both mutable and
const Map receivers. Mutating or reordering the returned Array does not mutate
the Map, and later structural Map changes do not alter the snapshot.

The snapshot is shallow: each immutable `MapEntry` stores the same key and
value references held by the Map. It does not deep-copy referenced objects or
make them transitively const. Entries appear in the Map's iteration order,
whose general contract remains a separate collection decision. Creating the
snapshot takes linear time and space.

Collection copying uses explicit depth terminology from the start. A bare
`copy` method is not part of the Dab 0.1 collection contract:

- `shallow_copy` creates a new outer collection and preserves references to its
  existing elements, keys, and values;
- `deep_copy` is a separate graph-copy operation whose availability and exact
  identity, cycle, resource, and unsupported-object behavior must be defined
  before it is added.

APIs never choose between shallow and deep copying from context.

Positional variadics use a named splat parameter:

```ruby
def log(prefix : String, *values : Object)
  # values has type Array[Object]
end

log("result", 1, "two", Dog.new)
```

`*values : T` must be the final positional parameter. It accepts zero or more
remaining positional arguments and exposes them inside the method as
`Array[T]`. The splat is attached to a real parameter; Dab does not use a bare
`*` as a keyword-only separator.

Calls may expand an array into positional arguments:

```ruby
let values : Array[Object] = [1, "two", Dog.new]
log("result", *values)
```

The `*expression` is evaluated exactly once and its `Array` elements are
passed in order. Dab 0.1 does not implicitly expand arbitrary iterable objects.
Because an expansion supplies positional arguments, it cannot appear after the
first keyword argument.

Arbitrary keyword capture uses a named double-splat parameter:

```ruby
def request(url : String, **options : Object)
  # options has type Map[String, Object]
end

request("/users", timeout: 5, cache: false)
```

`**options : T` must be the final parameter. Declared parameters bind first;
otherwise-unmatched keyword arguments are collected as `Map[String, T]`.
Without a double-splat parameter, an unknown keyword is a compile-time error
when statically provable and an argument-binding error for a dynamic call.
Keyword capture is intended for forwarding and genuinely open adapter APIs,
not as the default replacement for declared parameters.

Calls may expand a keyword map:

```ruby
def proxy(**options : Object)
  target.request(**options)
end
```

`**expression` is evaluated exactly once, must produce a `Map` with `String`
keys, and binds its entries as keyword arguments. Supplying the same parameter
explicitly and through an expansion, or through multiple expansions, is an
argument-binding error.

## 9. Object construction

- Construction uses `Type.new(...)`.
- Allocation invokes the class's construction-only `initialize` declaration.
- `initialize` is implicitly mutation-capable.
- A successful `initialize` returns the newly allocated instance, not an
  arbitrary return value.
- A subclass initializer calls `super(...)` exactly once before using `self` or
  initializing subclass fields.
- The compiler may insert an argumentless `super()` automatically when valid;
  otherwise omission is an error.
- `initialize` is absent from ordinary static and dynamic method dispatch.
  `object.initialize(...)` is therefore invalid, including through `any`.
- Ordinary reflection may describe initializer signatures but cannot invoke
  them.
- Only `Type.new(...)` and `super(...)` from another initializer may invoke an
  initializer.
- Each class has at most one `initialize` declaration. Default parameters
  represent optional construction inputs; named alternatives are ordinary
  class methods that ultimately call `new`.

Initializer declarations omit `def` because they are not ordinary methods:

```ruby
class IPAddress
  var @ip : String

  initialize(ip : String)
    @ip = ip
  end
end
```

For data-carrying classes, `autoinitialize` generates the initializer from
public instance fields:

```ruby
class CommandLine
  public let @top : Int = 20
  public let @files : const Array[String] = []
  public let @help : Bool = false

  autoinitialize
end
```

This is equivalent to:

```ruby
initialize(
  top : Int = 20,
  files : const Array[String] = [],
  help : Bool = false
)
  @top = top
  @files = files
  @help = help
end
```

The generated-construction rules are:

- public instance fields declared directly in the class become parameters in
  field declaration order;
- a field without a default produces a required parameter;
- a field with a default produces an optional parameter with the same default;
- collection defaults follow the ordinary fresh-per-omitted-call
  materialization rule, so separate objects do not share a default collection;
- the generated initializer assigns each parameter directly to its field and
  is checked by the ordinary field-initialization invariant;
- non-public fields are not exposed as parameters and must already have valid
  field defaults, otherwise `autoinitialize` is a compile-time error;
- ordinary superclass initialization rules still apply, including the need for
  a valid implicit `super()` when one is required;
- `autoinitialize` and an explicit `initialize` declaration are mutually
  exclusive; and
- the generated parameters use the normal positional and keyword argument
  rules, including conditional keyword arguments.

`autoinitialize` is construction shorthand, not a new object category. Dab 0.1
does not introduce `struct` as an alias for this feature. A future `struct`
design would require an independent decision about value semantics, copying,
identity, equality, layout, boxing, GC, FFI, and inheritance.

## 10. Field model

Fields use the same declaration syntax as local variables, with mandatory `@`
to keep field and local access unambiguous:

```ruby
var value              # local, implicit any
var @value             # instance field, implicit any
let value : Int        # typed local
let @value : Int       # typed instance field
```

`: any` is implicit when no type is written.

Dab uses a hybrid Objective-C-like storage model:

- declared instance fields are allocated directly at fixed offsets in the
  object;
- inherited declared fields participate in the object layout;
- undeclared instance fields are stored conceptually in
  `EXTRA_INSTVARS[object_identity][field_symbol]`;
- declared fields always win and cannot be shadowed by extra fields;
- undeclared extra fields have type `any`;
- reading a missing extra field returns `nil`;
- assigning an undeclared field mutates the receiver and therefore requires a
  mutation-capable context;
- extra fields are removed with the object's lifetime before its identity or
  address can be reused;
- reflection distinguishes declared fields from extra fields.

Class-object fields use `@@`:

```ruby
class Counter
  var @@count : Int?

  def self.next!
    # @@count is a field on the receiving class object
  end
end
```

`@@` is not Ruby's hierarchy-shared class variable. Subclass class objects may
hold separate values. Undeclared `@@` fields use the same extra-field mechanism.

Direct access to another object's `@` or `@@` fields is forbidden. Such access
requires an explicit reflection API. A `public` instance-field declaration
instead generates ordinary public property methods while keeping the storage
itself encapsulated:

```ruby
class Settings
  public let @name : String
  public writable var @port : Int
  public var @generation : Int
  public let @enabled : Bool
end
```

The generated interface is conceptually:

```ruby
def name : String
  @name
end

def port : Int
  @port
end

mutable def port=(value : Int)
  @port = value
end

def generation : Int
  @generation
end

def enabled?
  @enabled
end
```

The field rules are:

- a field without an explicit `public`, `protected`, or `private` modifier
  generates no property methods;
- an explicit visibility modifier generates a reader with that same
  visibility; the examples below use `public`, and `protected` or `private`
  follow the identical generation rules within their narrower access domains;
- `public let @name : T` generates only a non-mutating `name : T` reader;
- `public var @name : T` also generates only the reader, while methods with
  mutable access to the owning object may still assign `@name`;
- `public writable var @name : T` generates the reader plus a mutation-capable
  `name=(value : T)` writer;
- a field declared exactly as `Bool` generates a predicate reader by appending
  `?`, so `public let @enabled : Bool` exposes `enabled?`; nullable `Bool?`,
  `any`, and other declared contracts use the unsuffixed reader name because a
  `?` callable must return exactly `Bool`;
- a `public writable var @enabled : Bool` field keeps ordinary assignment
  spelling: `object.enabled = true` invokes `enabled=(true)`, while its reader
  remains `object.enabled?`;
- `object.port = value` invokes the generated writer, but `object.@port`
  remains a compile-time error;
- readers return the field's declared reference contract exactly, so
  the absence of `writable` controls reassignment through the property rather
  than deep object mutability; use a `const T` field contract when callers must
  receive a read-only reference;
- generated accessors participate in ordinary method lookup, override,
  protocol, constness, and reflection rules; and
- a generated selector that collides with another declaration is a
  compile-time error rather than an overload.

For example:

```ruby
private writable var @cursor : Int = 0
private let @values : Array[String] = []
```

These declarations generate private `cursor`, `cursor=`, and `values` property
methods while retaining direct `@cursor` and `@values` access inside the class.

`writable` is valid only on a `var` field with an explicit visibility modifier.
`public writable let` is a compile-time error because a `let` field cannot be
reassigned, while unqualified `writable var` is rejected because it does not
declare the generated writer's visibility.

## 11. Field initialization invariant

After `initialize` returns successfully, every declared field contains a value
permitted by its declared type.

- Fields declared as `Type` or `exact Type` must be assigned on every
  successful construction path.
- Fields declared as `Type?`, `exact Type?`, or `any` may default to `nil`.
- A `let` field may be assigned at most once during initialization.
- A non-nullable `var` field must be initialized before construction
  completes; later assignments must still satisfy its declared type.
- Reading a provably uninitialized non-nullable field is a compile-time error.
- `self` cannot escape or be used before all required fields are initialized.
- A constructor path that raises or does not return does not need to complete
  initialization.

## 12. Visibility

- Methods are public by default.
- Fields are not externally accessible through syntax such as `point.@x`;
  `public` fields expose generated property methods, never direct storage.
- A subclass may access inherited declared fields unless a field is private.
- `private`, `protected`, and `public` apply to one declaration only. They never
  establish a Ruby- or C++-style visibility section for later declarations.

```ruby
private var @token : String
protected def layout
end

public def render
end
```

## 13. Runtime errors

- Failed dynamic dispatch raises a catchable dispatch/no-method error.
- If uncaught, the error terminates execution with a diagnostic and stack
  trace, except for the explicitly silent CLI-boundary handling of
  `BrokenPipeError` defined below.
- A dynamically resolved mutation-capable non-bang call through `const any`
  raises a catchable `MutabilityError`.

Only instances of `Error` or its subclasses may be raised:

```ruby
class ParseError < Error
end

raise ParseError.new("invalid token")
```

Raising a statically known non-`Error` value is a compile-time error. Raising
such a value through `any` raises a catchable runtime `TypeError` instead.
`Error` supplies the common exception contract used for diagnostics and stack
traces.

The core standard-library error categories used by Dab 0.1 I/O and Unicode
code are nominal `Error` subclasses:

- `PathError` reports invalid lexical path values;
- `IOError` reports file and stream open, read, write, and close failures;
- `BrokenPipeError < IOError` reports a write whose pipe reader has closed;
- `UnicodeError` reports Unicode-provider, normalization, segmentation, and
  decoding failures; and
- `UTF8DecodeError < UnicodeError` reports malformed or incomplete strict UTF-8
  input.

`BrokenPipeError` remains catchable when an application deliberately wants to
handle a closed pipe. If it reaches a CLI process boundary uncaught, the runner
terminates silently rather than printing the ordinary uncaught-Error
diagnostic. On POSIX this uses native `SIGPIPE` semantics: the producer is
signal-terminated, shells conventionally expose status `141`, and a pipeline
without `pipefail` normally reports the final consumer's status. A non-POSIX
runner uses its platform's silent broken-pipe termination equivalent.

Exception handling uses `begin`, `rescue`, `ensure`, and `end`:

```ruby
begin
  socket.read
rescue NotMaterializedError
  use_fallback
ensure
  socket.close
end
```

Every `rescue` body implicitly defines a local named `error`. Its static
contract is the type matched by that clause:

```ruby
rescue NotMaterializedError
  puts(error.message) # error : NotMaterializedError
```

An explicit binding may provide an additional alias using Dab's ordinary
`name : Type` order:

```ruby
rescue io_error : IOError
  puts(io_error.message)
  puts(error.message) # the same object
```

Dab does not use Ruby's `Type => error` binding syntax.

Multiple `rescue` clauses are tested once in top-to-bottom source order, and
the first matching clause runs. Matching uses ordinary Dab type contracts,
including nominal subclasses, unions, and `exact`:

```ruby
begin
  operation
rescue TimeoutError
  retry_later(error)
rescue io_error : IOError | ProtocolError
  report(io_error)
rescue Error
  log(error)
end
```

The compiler warns when an earlier clause makes a later clause unreachable.

Bare `rescue` catches every catchable `Error` and is exactly equivalent to
`rescue Error`:

```ruby
begin
  operation
rescue
  log(error) # error : Error
end
```

Fatal VM corruption and process termination are outside the catchable `Error`
mechanism.

Within an active `rescue`, bare `raise` rethrows the same error object and
preserves its original stack trace:

```ruby
rescue IOError
  log(error)
  raise
```

Bare `raise` outside an active `rescue` is a compile-time error.

Raising a different `Error` while handling an active rescued error
automatically records the handled error as the new error's `cause`. `Error`
exposes the cause as an optional `Error?` zero-argument method, and uncaught
diagnostics print the complete cause chain. Bare rethrow does not create a new
chain entry because it preserves the same error object.

`ensure` is optional and runs when control leaves the protected region.
If it completes normally, the pending return, loop transfer, or error
continues. If `ensure` performs its own `return`, `break`, `next`, or `raise`,
that new control flow replaces the pending one. An error replaced by another
error remains available through automatic cause chaining. The compiler warns,
but does not reject, `return`, `break`, or `next` inside `ensure`.

Abrupt control flow inside a closure invoked by `ensure` belongs to the
closure's own callable boundary. It does not count as abrupt control flow by
the `ensure` clause itself:

```ruby
def result : String
  begin
    return "body"
  ensure
    let cleanup = do
      return "closure"
    end
    cleanup()
  end
end
```

Here `cleanup()` returns `"closure"` to the `ensure` clause, the clause then
completes normally, and the pending outer return still produces `"body"`.

`begin` / `rescue` is an expression. Its value is the last expression from the
successful protected body or from the selected rescue clause:

```ruby
let config = begin
  load_config
rescue FileNotFoundError
  default_config
end
```

Its static result contract is the normalized union of all normally completing
body and rescue results. An unmatched propagated error contributes no result
type. The value produced by `ensure` is ignored unless `ensure` performs abrupt
control flow as described above.

An optional `else` clause runs only when the protected body completes without
raising:

```ruby
begin
  let raw = read_config
rescue IOError
  default_config
else
  parse_config(raw)
ensure
  close_file
end
```

Errors raised inside `else` are not handled by the preceding rescue clauses;
`ensure` still runs. When present, the `else` value replaces the protected
body's value on the successful path and participates in result-contract
inference instead of that body value.

`try`, `catch`, and `finally` are not alternate spellings in canonical Dab.
There is no exception-specific `retry` keyword; retry policies use ordinary
loop control with explicit state, limits, and delays.

Catchable runtime errors are intended for exceptional failures, not ordinary
branching.

## 14. Logical and nil-coalescing operators

The logical operators short-circuit and return operands rather than
automatically converting their results to `Bool`:

```ruby
a || b  # returns a when a is truthy; otherwise evaluates and returns b
a && b  # returns a when a is falsey; otherwise evaluates and returns b
a ?? b  # returns a unless a is nil; otherwise evaluates and returns b
```

`!value` negates truthiness and always returns `Bool`; `!!value` is an explicit
truthiness conversion to `Bool`. Conditions, `!`, `&&`, and `||` use the
dynamically dispatched `truthy?` hook. `??` never calls `truthy?`; it tests
only whether its left operand is `nil`.

`and`, `or`, and `not` are strict aliases of `&&`, `||`, and `!`. Unlike Ruby,
the word and symbolic forms have identical precedence:

```text
! / not
&& / and
|| / or
??
assignment forms
```

Therefore `a ?? b || c` means `a ?? (b || c)`. Mixing `??` with `&&` or `||`
without parentheses is valid and well-defined, but the compiler emits a
warning encouraging explicit grouping.

All three short-circuiting operators have assignment forms:

```ruby
value ||= fallback   # assign only when value is falsey
value &&= transform  # assign only when value is truthy
value ??= fallback   # assign only when value is nil
```

The assignable target is evaluated exactly once. The right side is evaluated
only when assignment is required.

## 15. Equality and binary operator relations

- `==` is non-mutating value equality and always produces `Bool`.
- `Object` defaults to identity equality when no value relation is declared.
- Cross-type equality is an explicitly declared symmetric relation over an
  unordered pair of runtime types.
- The runtime invokes a matching equality relation exactly once regardless of
  source operand order; it does not use `NotImplemented` or user-written
  reverse delegation.
- The object of the class owning the relation is normalized to `self`; the
  other operand is available through the implicit name `other`.
- Declaring the same unordered equality pair twice is an error.

Equality uses a dedicated declaration:

```ruby
class IPAddress
  equality with String
    @ip == other
  end
end
```

`equality with Type` is distinct from an ordinary method parameter list and
does not use `def` because it is not an ordinary dispatchable method. Its
result type is implicitly and necessarily `Bool`. User-defined
`operator==` and `operator!=` declarations are not allowed. `==` invokes the
matching equality relation, and `!=` is its exact logical negation.

Hashability is optional nominal protocol conformance:

```ruby
protocol Hashable
  def hash : UInt64
end
```

`Object` does not conform to `Hashable` by default, and declaring an equality
relation does not automatically make either participant hashable. APIs that
require hash keys express that requirement with `Hashable`. The language gives
`Hashable` no privileged relationship with equality: conformance,
implementation, inheritance, and overriding follow the same rules as for any
other protocol.

Other binary operators may explicitly declare commutativity:

```ruby
class Vector
  def commutative operator*(Number) : Vector
    Vector.new(@x * other, @y * other)
  end

  def operator/(Number) : Vector
    Vector.new(@x / other, @y / other)
  end
end
```

The commutative multiplication relation handles both `vector * 3` and
`3 * vector`, with `self` normalized to the `Vector`. Division remains
directional.

When several operator or equality relations match through nominal subtyping,
the unique most-specific type pair wins. If applicable matches are
incomparable, the compiler reports an ambiguity when it can prove one;
otherwise dispatch raises a catchable runtime `DispatchAmbiguityError`.

## 16. Case matching

`case` evaluates its subject exactly once. It tests `when` entries lazily in
source order and selects the first successful match.

For a pattern other than a class or an `exact` type contract, a
`when pattern` entry calls `pattern.matches?(subject)`. `Object#matches?`
defaults to equality:

```ruby
class Object
  def matches?(subject)
    self == subject
  end
end
```

Ranges, regular expressions, and user-defined pattern objects may override
`matches?`. Dab does not expose Ruby's `===` as a second spelling for this
protocol.

A `when` branch may contain comma-separated alternatives. They are evaluated
lazily from left to right through the same matching rules, and the branch is
selected when the first alternative succeeds:

```ruby
case argument
when "--help", "-h"
  show_help!
when /^--top=/
  parse_limit!(argument)
when /^-/
  raise UsageError.new("unknown option: '#{argument}'")
end
```

The `/pattern/` form is the canonical regular-expression literal syntax. It
produces a regular-expression pattern object whose `matches?` implementation
matches a String subject. The standard-library class name and full expression
syntax, flags, escaping, and Unicode contract remain to be specified.

A `Class` pattern is handled directly by `case`, without calling `matches?`.
It succeeds exactly when the subject `is` the represented class, including its
subclasses:

```ruby
case value
when Dog
  # equivalent to: value is Dog
when exact Cat
  # exact runtime class Cat; subclasses do not match
when 3
  # 3.matches?(value)
end
```

`when exact Dog` reuses the existing `exact Dog` type contract and matches only
runtime class `Dog`, excluding subclasses. The compiler narrows the subject to
that exact contract inside the branch.

Dab does not add a separate pattern-expression mini-language. In particular,
`when is Dog` and comparison-like forms such as `when < 5` are not supported.
Equivalent behavior is expressed by passing a suitable pattern object.

A `case` without an explicit `else` has one implicit `else nil`. Its inferred
result therefore includes `Nil` even when the compiler recognizes type
patterns that appear to cover every current subtype. Dab 0.1 does not require
exhaustive `case` expressions.

Because class-pattern behavior is a language guarantee rather than overridable
dispatch, the compiler narrows the subject inside a class-pattern branch. An
arbitrary user-defined `matches?` implementation does not imply type narrowing
unless a later language feature explicitly establishes such a contract.

## 17. Closures and blocks

Canonical trailing closures use Ruby-style `do |parameters| ... end` syntax:

```ruby
users.each do |user|
  puts(user.name)
end

let total = numbers.reduce(0) do |sum, number|
  sum + number
end
```

The block is passed as the call's final callable argument. Block parameter
types are inferred when omitted and may be written explicitly:

```ruby
users.each_with_index do |user : User, index : Int|
  puts("#{index}: #{user.name}")
end
```

A parameterless block omits the pipes:

```ruby
transaction do
  save_records
end
```

The same `do ... end` form is a standalone first-class closure expression:

```ruby
let formatter = do |user : User|
  user.name
end

let short_formatter = do |user| user.name end

print(formatter(user))
```

Canonical Dab has no brace-closure shorthand. Braces are reserved for Set and
Map literals. There is no separate `lambda` or `->` expression syntax. A
trailing block is the same closure value as a standalone block, passed as the
call's final argument.

Callable types use signature syntax:

```ruby
let formatter : (user : User) -> String =
  do |user| user.name end

def apply(
  user : User,
  formatter : (user : User) -> String
) : String
  formatter(user: user)
end
```

Parameter names are part of the callable contract because every parameter is
keyword-addressable. Zero-argument and multi-argument callable types use the
same form:

```ruby
() -> Int
(left : Int, right : Int) -> Int
```

The `->` token appears here only in type syntax. It is not a closure-expression
operator.

`Function[signature]` is the built-in nominal protocol for callable objects.
The arrow signature is its canonical shorthand:

```ruby
(value : Int) -> Int
# exactly equivalent to:
Function[(value : Int) -> Int]
```

`Function` is a protocol rather than a superclass so an instance of any class
may also be callable. Compiler-created closure classes conform automatically.
A user class declares conformance explicitly:

```ruby
class Multiplier < Function[(value : Int) -> Int]
  let @factor : Int

  initialize(factor : Int)
    @factor = factor
  end

  def call(value : Int) : Int
    value * @factor
  end
end
```

The conformance check includes the complete `call` signature: parameter names
and types, result type, and invocation mutability. Merely declaring a compatible
`call` method permits a direct call when the concrete type is known, but does
not implicitly make the class assignable to a callable signature type.

Callable signature parameters are contravariant and results are covariant:

```ruby
let implementation : (animal : Animal) -> Dog = ...

let required : (animal : Dog) -> Animal =
  implementation  # valid
```

The assignment is safe because `implementation` accepts every value permitted
by `required` and returns a value within `required`'s result contract.
Parameter names match exactly because they define the keyword-call interface.
Arity and keyword structure must also be compatible. Invocation mutability is
checked independently under the callable mutability rules below.

Callable types record whether a parameter may be omitted, but not the concrete
literal supplied by an implementation. The abstract signature uses
`= default`:

```ruby
def format(value : Int, radix : Int = 10) : String

(value : Int, radix : Int = default) -> String
```

`default` in a callable type means that the callee supplies the argument when
it is omitted. The concrete literal is implementation behavior and is not part
of type identity.

Compatibility is based on the complete set of accepted call shapes. A callable
declared as `(value : Int, radix : Int = 10) -> String` can satisfy
`(value : Int) -> String`, because it accepts every call allowed by that
narrower contract. The reverse is invalid: a one-parameter callable cannot
satisfy `(value : Int, radix : Int = default) -> String`, because the latter
also promises that callers may provide `radix`.

Callable types use the same variadic parameter syntax as declarations:

```ruby
(*values : Int) -> Int

(**options : String) -> String

(
  prefix : String,
  *values : Int,
  **options : String
) -> String
```

The element types and positional-versus-keyword roles are part of the callable
contract. The local collector names, such as `values` and `options`, are not
part of type identity because callers never use them as keyword labels.

All callable compatibility follows one accepted-call-set rule: callable `A`
may satisfy contract `B` only when every argument list accepted by `B` is also
accepted by `A`, with compatible parameter types, result type, and invocation
mutability.

For example, this assignment is valid:

```ruby
let implementation : (
  prefix : Object,
  *values : Object,
  **options : Object
) -> Dog = ...

let required : (
  prefix : String,
  value : Int
) -> Animal = implementation
```

The implementation accepts every positional and keyword form exposed by
`required`. In contrast, this assignment is invalid:

```ruby
let implementation : (*values : Object) -> Dog = ...
let required : (value : Int) -> Animal = implementation
```

The required contract permits `value: 1`, while positional `*values` does not
accept keyword arguments. The same universal rule covers fixed, defaulted,
positional-variadic, and keyword-variadic parameters without separate
assignability exceptions.

Callable types mirror method mutability:

```ruby
let square : (value : Int) -> Int =
  do |value| value * value end

var count = 0

let next : mutable () -> Int = do
  count += 1
  count
end
```

An unqualified callable type is non-mutating and may be invoked through mutable
or `const` access. A `mutable` callable type may mutate the closure's captured
cells and requires mutable access. Invocation still uses ordinary call syntax,
such as `next()`; a bang selector guarantees mutation capability but is not
required for every mutation-capable call.

The compiler infers a closure's invocation capability from its body. A
non-mutating callable may satisfy a mutable callable requirement, while a
mutable callable cannot satisfy a non-mutating requirement.

Direct object invocation is syntax sugar for ordinary `call` method dispatch:

```ruby
class Multiplier
  let @factor : Int

  initialize(factor : Int)
    @factor = factor
  end

  def call(value : Int) : Int
    value * @factor
  end
end

let double = Multiplier.new(2)

double(5)      # equivalent to double.call(5)
```

Closures are ordinary compiler-created objects with an appropriate `call` or
`mutable call` method. Invocation through `any` dynamically dispatches `call`
and raises the ordinary missing-method error when the receiver has no matching
method.

Bare calls use lexical shadowing to resolve the only potential ambiguity:

1. If the bare name resolves to a visible lexical binding, `name(arguments)`
   invokes that value's `call` method.
2. Otherwise it is an ordinary implicit-receiver method or function call.
3. An explicit receiver always removes the ambiguity.

```ruby
def execute
  let run = do puts("closure") end

  run()       # invokes run.call()
  self.run()  # invokes the run method on self
end
```

The `::` operator explicitly references a function or method without invoking
it:

```ruby
let parser = ::parse
let run = Worker::run
```

`::parse` references a lexically resolved function. `Type::method` creates an
unbound method reference whose callable signature has a compiler-generated
first parameter named `self`:

```ruby
Worker::run
# (self : Worker, job : Job) -> Result
```

An unbound method reference preserves ordinary virtual dispatch. It references
the selector and its static receiver contract, not the implementation currently
declared by the named type:

```ruby
class Worker
  def run(job : Job) : Result
    # ...
  end
end

class FastWorker < Worker
  def run(job : Job) : Result
    # ...
  end
end

let run = Worker::run
run(self: FastWorker.new, job: job)  # invokes FastWorker.run
```

Final receiver or method information may permit the compiler to optimize this
dispatch without changing its semantics.

The receiver parameter preserves method mutability:

```ruby
Worker::size
# (self : const Worker) -> Int

Worker::run
# (self : Worker, job : Job) -> Result
```

A normal method accepts a `const` receiver; a `mutable def` or bang method
requires a mutable-capable receiver. The unbound callable itself is not
mutation-capable merely because invoking it may mutate its explicit `self`
argument.

The synthetic receiver is an ordinary keyword-addressable parameter:

```ruby
run(worker, job)
run(worker, job: job)
run(self: worker, job: job)
```

As with every call, a positional argument may not follow the first keyword
argument. `run(self: worker, job)` is therefore invalid.

An instance expression may not appear to the left of `::`; `worker::run` is a
compile-time error. Binding a receiver requires an explicit closure, making
capture and lifetime behavior visible:

```ruby
let run = do |job| worker.run(job) end
```

The distinguished `self` parameter is also available to any callable. An
expected receiver-callable type lets a trailing block adopt a statically typed
context without naming context variables:

```ruby
class Routes
  def self.draw(block : (self : RouteScope) -> Nil) : Nil
    let root = RouteScope.new
    block(self: root)
  end
end

class RouteScope
  def scope(
    path : String,
    block : (self : RouteScope) -> Nil
  ) : Nil
    let nested = RouteScope.new(path)
    block(self: nested)
  end

  def post(path : String) : Nil
    # ...
  end
end

Routes.draw do
  scope("api") do
    post("create")
  end
end
```

Inside a receiver closure, bare method calls use its contextual `self`.
Nested receiver closures receive their own `self`, while lexical bindings
continue to shadow implicit-receiver methods. This is an ordinary statically
typed argument, not a dynamic context stack. Code that needs the enclosing
receiver captures it explicitly before the context changes:

```ruby
let controller = self

Routes.draw do
  controller.log("creating routes")
  post("create")
end
```

Closures implicitly capture outer lexical bindings as shared cells:

```ruby
var count = 0

let next = do
  count += 1
  count
end

next()  # 1
next()  # 2
count   # 2
```

A closure may reassign a captured `var`, while a captured `let` remains
non-reassignable. Reassignment outside the closure is visible inside it.
An escaping closure keeps its captured bindings alive for as long as the
closure can reach them.

`return` always exits the innermost callable, whether that callable is a method
or a closure:

```ruby
def process(value : Int) : String
  let classify = do |number|
    return "negative" if number < 0
    "positive"
  end

  let result = classify(value)
  "result: #{result}"
end
```

The `return "negative"` statement exits `classify`, not `process`. Dab has no
Ruby-style non-local block return. This remains valid for escaping closures and
does not require a separate block-versus-lambda distinction.

`break` and `next` are strictly lexical. They may target only a loop inside the
same callable and never cross a method or closure boundary:

```ruby
let callback = do |values|
  for value in values
    next if value < 0
    break if value == 0
  end
end
```

Consequently, a `break` in an iterator closure with no loop of its own is a
compile-time error:

```ruby
values.each do |value|
  break if value == 0  # compile-time error
end
```

Closure-local `return` skips the remainder of one closure invocation.
Early-terminating iterator behavior must be exposed explicitly by the iterator
API rather than by hidden non-local closure control flow.

All closures use `do ... end`, so Dab has no Ruby-style brace-versus-`do`
attachment or precedence difference. A one-line closure is valid source, while
the canonical formatter may expand it when the body is not short and
single-expression.

This replaces legacy `^ (...) { ... }` block syntax in canonical Dab.

## 18. Modules and namespaces

Namespace paths use `.`, while `::` remains reserved for explicit callable
references:

```ruby
namespace Net.HTTP

class Client
  def send(request : Request) : Response
    # ...
  end
end

let client = Net.HTTP.Client.new
let send = Net.HTTP.Client::send
```

The forms have distinct meanings:

- `Net.HTTP.Client` performs qualified namespace and type lookup;
- `Net.HTTP.Client::send` creates an unbound method reference;
- `client.send(request)` performs ordinary method invocation.

Namespaces are file-scoped lexical declaration containers, not runtime values:

```ruby
namespace Net.HTTP

using Foo.Bar
using Security.TLS

class Downloader
  def download(url : URL) : Response
    # ...
  end
end
```

The namespace directive:

- may appear at most once in a source file;
- must precede `using` directives and declarations;
- has no matching `end` and introduces no indentation;
- applies to every declaration in that file;
- gives the example class the full name `Net.HTTP.Downloader`;
- permits multiple files to contribute declarations to the same namespace.

A file without a namespace directive contributes to the root namespace.
A namespace has no runtime identity, superclass, fields, methods, or value
representation. Namespaced functions are declarations resolved through the
namespace, not methods on a hidden namespace object.

`using` may import a namespace's direct declarations, one exact declaration,
or declarations matching a simple pattern:

```ruby
using Foo.Bar              # all direct public declarations in Foo.Bar
using Foo.Bar.Client       # exactly one declaration
using Foo.Bar.*Client      # matching direct declarations
using Foo.Bar.HTTP*        # matching direct declarations
```

The only pattern metacharacter is `*`, it is case-sensitive, and it may appear
only in the final path segment. A pattern may match public classes, protocols,
functions, and other declarations directly inside the named namespace. It
does not recurse into child namespaces.

An exact path that resolves to a declaration imports only that declaration.
An exact path that resolves to a namespace imports its direct public
declarations. Imports are resolved against the declaration world available to
the current Ring.

An exact declaration or namespace import may use an `as` alias:

```ruby
using Foo.Bar.Client as BarClient
using Foo.Bar as Bar

let first = BarClient.new
let second = Bar.Client.new
```

An aliased namespace remains a lexical qualifier and does not become a runtime
value. Aliasing a namespace does not also import its members unqualified.
Pattern imports cannot use `as`, because one alias cannot denote their
potentially multiple matching declarations.

Unqualified imported-name lookup uses this precedence:

1. declarations in the current namespace;
2. exact imports and explicit aliases;
3. namespace-wide and pattern imports.

An exact import or alias that gives a different declaration the same visible
name as a current declaration or another exact import is an immediate
compile-time error. Repeated imports of the same declaration are harmless.
An exact import wins over any matching namespace-wide or pattern import.

When multiple namespace-wide or pattern imports provide the same name, the
compiler reports an ambiguity only if code actually uses that name
unqualified. Fully qualifying the declaration or adding an explicit alias
resolves the ambiguity. Lexical value bindings continue to shadow declaration
names in value and bare-call contexts under the general lexical-shadowing
rule.

Namespaces and `using` directives exist only to resolve names inside one source
unit. A source unit is processed directly against the current VM world:

1. its names resolve against declarations available in the input VM state and
   declarations supplied by the source unit;
2. processing installs the resulting classes, protocols, functions, and other
   declarations into the isolated candidate VM state;
3. namespace-qualified declaration identities, such as
   `Net.HTTP.Downloader`, persist in that VM state;
4. `using` directives do not persist as runtime dependencies because every
   reference has already been resolved.

Dab 0.1 has no language-level module object, module loader, dependency graph,
export list, separate linker, or conventional build phase. Access control
determines whether a source unit may resolve a declaration. Successful source
processing participates in the ordinary transactional Ring publication model.

Declaration availability does not depend on textual order. Functions may
reference later functions, mutually recursive functions are valid, and classes
or protocols may refer to declarations appearing later in the same source
unit:

```ruby
def even(value : Int) : Bool
  value == 0 || odd(value - 1)
end

def odd(value : Int) : Bool
  value != 0 && even(value - 1)
end
```

This is a semantic guarantee, not a requirement for C++-style source headers or
a prescribed compiler algorithm. An implementation may use deferred
resolution, declaration placeholders, multiple internal passes, or another
equivalent strategy. Parsing source does not require a declaration to have
appeared earlier.

Every persistent candidate declaration in an atomic source batch is available
for candidate-body resolution without depending on textual order. Scratch
helper declarations are independently available before transformation-time
top-level execution, so a helper may be called before its textual declaration:

```ruby
foo()

scratch def foo : Nil
  puts("foo")
end
```

Replacing `scratch def` with ordinary `def` in this example is invalid in the
current Ring because ordinary `def` installs non-executable candidate behavior.

Executable scratch bindings are different. Their initializers run in textual
order during Ring transformation, and a binding cannot be read before
initialization:

```ruby
puts(value)  # compile-time error: value is not initialized
let value = 42
```

Duplicate or incompatible declarations fail before any top-level statement
executes.

The VM processor may accept an atomic batch of source units. Declaration
resolution spans the complete batch. Each source unit retains its own
file-scoped namespace and `using` lookup environment, while declarations from
every unit in the batch participate in body resolution.

Declaration visibility and type checking do not depend on source-unit order,
and cross-unit mutual recursion is valid within one batch. The complete batch
either updates the isolated candidate VM state or contributes nothing. A unit
processed in an earlier, separate operation cannot refer to a declaration
introduced only by a future operation.

Ordinary top-level `let` and `var` bindings are local to source-unit
transformation and disappear with its scratch heap.

A sealed CLI application has one explicit exception. Its runner or package
manifest designates exactly one source unit as the CLI entry unit. Declarations
in that unit contribute to the structural image normally, while its
non-declaration top-level statements and lexical bindings are persisted as one
implicit runtime callable. They do not execute during Ring transformation.
Other source units retain ordinary transformation-time top-level semantics, so
libraries cannot accidentally become executable.

The CLI entry callable receives a bare standard-library runtime scope:

```ruby
arguments         : const Array[String]
program_name      : const String
startup_directory : const Path
env               : const Map[String, String]
stdin             : InputStream
stdout            : OutputStream
stderr            : OutputStream

def current_directory : Path
```

`arguments` contains only user-supplied arguments and never includes the
program name. `program_name` and `startup_directory` are separate fixed
bindings. Filesystem paths are represented by the first-class `Path` type
rather than platform-formatted strings. `program_name` is the basename of the
name used to invoke the program. It removes directory components but preserves
an alias or symlink name and does not resolve the canonical executable path.

`startup_directory` captures the process working directory when CLI execution
begins. `current_directory` is a zero-argument method that queries the live
process working directory on every call. Property-style call syntax keeps bare
`current_directory` readable; a program may retain any later directory value
by assigning it to an ordinary binding. `env` is a read-only Map snapshot of
the process environment captured at CLI startup. Whether Dab exposes any
separate process-global environment mutation API remains undecided.

Top-level `return` from that implicit callable supplies the process exit status
as an `Int`. No source-level `main` declaration or `[entrypoint]` annotation is
required. The standard CLI Ring validates the designated unit and installs the
runtime entry into the sealed image. The exact uncaught-error-to-process-status
mapping remains part of the standard-library error contract.

Outside the CLI entry unit, persistent named runtime binding definitions are
explicit:

```ruby
namespace App.Config

let parsed = parse_arguments()

global let VERSION : String = "0.1"
global var request_count : Int = 0
```

`parsed` and every ordinary object created while evaluating it disappear after
source-unit processing. An installed closure may persist only captures that
the structural image format explicitly represents as validated literal data;
it cannot preserve a live scratch object identity.

`global let` installs a fixed namespace-qualified binding definition, while
`global var` installs a reassignable binding definition:

```ruby
puts(App.Config.VERSION)
App.Config.request_count += 1
```

The global's initializer program is persisted, not the scratch object produced
while a Ring runs. Runtime global initialization executes in the specified
top-level order only after the final unified image has been validated,
optimized, and sealed. Namespace qualification is static name lookup, not
property access on a hidden namespace object.

Persistent globals have explicit identity-preserving replacement and
identity-destroying deletion operations:

```ruby
replace global App.Config.VERSION = "0.2"

delete global App.Config.legacy_flag
```

Redeclaring an existing binding with plain `global let` or `global var` is an
error. Ordinary assignment may update an accessible `global var`.
`replace global` may update either binding kind while preserving the global
identity, declared type, `let`/`var` contract, reference constness, and
visibility. Its expression must satisfy the existing type contract.

`delete global` removes the binding identity. Changing its type, binding
mutability, reference constness, or visibility requires explicit deletion
followed by a fresh global declaration. Previously compiled references are not
silently rebound to that new identity. Replacement, deletion, and
re-declaration participate in the candidate-world transaction.

Declaring a class whose fully qualified name already exists in the input VM
state or the current atomic batch is a compile-time error. A plain `class`
declaration never silently reopens or replaces an existing class identity.

Additions to an existing class use an explicitly named extension:

```ruby
namespace Net.HTTP

extension Client+SSL
  def connect_tls(endpoint : Endpoint) : Connection
    # ...
  end
end
```

`Client+SSL` identifies the `SSL` extension attached to the existing
`Net.HTTP.Client` class. The target class must resolve successfully; class
replacement remains a distinct explicit Ring transformation.

The pair consisting of the target class identity and extension name is unique
within one VM world. A second declaration of `Client+SSL` is a
duplicate-declaration error.

An extension is an explicit named VM patch and supports these method
operations:

```ruby
extension Client+SSL
  replace function
    puts("new")
  end

  prepend connect
    puts("before")
  end

  append close
    puts("after")
  end

  around request
    puts("before")
    let result = super()
    puts("after")
    result
  end

  delete obsolete_function

  def new_function : Nil
    # ...
  end
end
```

- `def` adds a selector that does not currently exist.
- `replace` preserves the existing method signature and replaces its
  implementation.
- `prepend` runs its body before the next implementation and then invokes that
  implementation automatically. An explicit return or raised error prevents
  the later invocation.
- `append` invokes the next implementation first, then runs its body after a
  successful return. It preserves the earlier result unless its body explicitly
  returns another value.
- `around` controls exactly when or whether `super()` invokes the next
  implementation in the method chain.
- `delete` removes the selector.

After the final extension layer, `super()` reaches the class's original method;
ordinary superclass dispatch follows from that implementation. Extension
operations that target an existing selector reuse its parameter bindings,
types, result, visibility, and mutability contract. Changing a signature
requires an explicit `delete` followed by an ordinary `def`, rather than hiding
the contract change inside `replace`.

Method layers compose in VM installation order, with the newest layer
outermost. For example, if `Client+Tracing` installs an `around request` layer
and `Client+SSL` installs another one later, invocation enters `SSL`, then
`Tracing`, then the original method, and unwinds in the opposite order:

```text
ssl before
trace before
original
trace after
ssl after
```

Consequently, `super()` walks from newer layers through older layers to the
original implementation. Later `prepend` bodies run earlier, and later
`append` bodies run later. Extension names provide stable identity and audit
metadata but do not establish alphabetical priority.

Across Rings, persistent VM installation history defines the order. Within one
Ring, extensions follow the deterministic Ring phase order: source-declared
extensions use manifest source-unit order and textual extension order, followed
by annotation-generated extensions in creation order and then any explicit
manual transformation operations in call order.

`replace` installs a terminal newest layer. It does not call `super()` and
therefore hides every older layer and the original implementation. Older chain
entries remain below it in installation history, but normal invocation cannot
reach them. A later `prepend`, `append`, or `around` layer may wrap the
replacement normally.

`delete selector` removes the complete selector from dispatch, including every
installed layer. Later static lookup fails, while surviving older dynamic calls
fail with the ordinary missing-method error. `replace`, `prepend`, `append`,
and `around` require the target selector to exist and are invalid after
deletion. A subsequent ordinary `def` may introduce the selector again with a
fresh signature and method chain:

```ruby
delete function

def function(value : String) : Result
  # ...
end
```

Extensions may declare typed associated fields:

```ruby
extension Client+SSL
  var @tls_enabled : Bool = false
  var @tls_session : Session? = nil
  let @protocol_name : String = "TLS"
end
```

Extension fields never alter inline class layout. Runtime instances created
from the final image store them in the class's `EXTRA_INSTVARS` side table.
Their names participate in the class-wide field namespace, so collisions with
the class or another extension are compile-time errors.

Associated fields use ordinary `let` and `var`, visibility, shallow constness,
and type checking. Every extension field requires a default value valid for its
declared type. Defaults are restricted to the already approved immutable scalar
literals, including `nil`. Missing side-table storage reads as the declared
default, allowing lazy allocation on first write after application startup.

A required non-null field without a valid literal default is rejected. Code
instead uses a nullable field with lazy initialization. There is no Ring
instance migration because no application heap exists until the final image is
sealed.

An extension may explicitly add nominal protocol conformances through the
existing `< ... & ...` syntax:

```ruby
extension Client+SSL <
  TLSCapable &
  SecureTransport

  def connect_tls(endpoint : Endpoint) : Connection
    # ...
  end
end
```

Every entry in an extension conformance clause must be a protocol; an extension
cannot change the target class's superclass. Conformance attaches to the
existing structural class identity and therefore applies to every runtime
instance created from the final image.

Protocol requirements may be satisfied by the original class, inherited
methods, earlier extensions, or declarations in the current atomic batch. The
complete candidate VM world is validated before publication. Deleting or
incompatibly replacing a method required by any active conformance invalidates
the candidate world.

Redeclaring an identical existing conformance is harmless. Contradictory
generic protocol applications are compile-time errors.

A later Ring may atomically remove a named extension:

```ruby
delete extension Client+SSL
```

Removal reverses the complete patch:

- method layers contributed by the extension are removed, revealing older
  layers and original implementations hidden by its `replace`;
- selectors deleted by the extension are restored;
- methods introduced by its ordinary `def` are removed;
- its associated-field declarations and defaults are removed from the
  structural image;
- protocol conformances contributed only by that extension are removed, while
  an identical conformance provided elsewhere remains active.

The complete candidate VM world is validated after reversal. If a later
extension or active declaration depends on something removed with the patch,
the removal fails and the transaction rolls back. After successful deletion, a
fresh extension with the same class-and-extension name may be installed.
Earlier immutable Ring snapshots remain unchanged.

A named extension may target one closed generic class application:

```ruby
extension Box[Dog]+CanineTools
  def first_dog : Dog
    self.value
  end
end
```

The target must resolve to one concrete interned runtime class application.
The extension affects every runtime instance of `Box[Dog]` created from the
final image, but not `Box[Animal]` or `Box[Poodle]`. Variance projections such as
`Box[out Animal]` are not valid targets because they are type views rather than
class identities. Bare `Box` continues to mean the concrete application
`Box[any]`.

Closed-extension identity for `Box[exact Dog]` versus `Box[Dog]` follows the
applied-descriptor decision in parked question 7A. Until that is resolved,
neither target spelling is assumed to address the other's extension-name
namespace or method chain. All ordinary uniqueness, layering, associated-field,
conformance, and removal rules apply after the target identity is known.

An extension may also target an open generic class family:

```ruby
extension Box[T]+Inspection
  def value_type_name : String
    # T is available here
  end
end
```

The extension target introduces the generic parameters, which are checked
parametrically. An extension may strengthen their bounds:

```ruby
extension Box[T < Animal]+Feeding
  def feed_all! : Nil
    # ...
  end
end
```

A family extension applies to every existing and future closed application
whose reified argument contracts satisfy its bounds. Each affected application
receives the patch in ordinary VM installation order. The extension identity is
the generic family plus extension name.

A family extension and a closed extension with the same name may not both
affect one application; that is a uniqueness conflict. Removing a family
extension atomically reverses its contributions across all affected
applications and removes its rule for applications materialized later. The
complete affected candidate world must validate before publication.

Named extensions may target a protocol's stateless default-method surface:

```ruby
extension Iterable[T]+Algorithms
  def to_array : Array[T]
    let result = Array[T].new

    each do |value|
      result.push!(value)
    end

    result
  end
end
```

A protocol extension may add a default method or use `replace`, `prepend`,
`append`, `around`, and `delete` on an existing protocol default
implementation. It cannot declare fields, constructors, associated storage,
protocol inheritance changes, or new abstract requirements in Dab 0.1.

A concrete class implementation continues to override a protocol default.
Existing and future conforming classes receive the extended default only when
they do not provide their own implementation. Generic-family, uniqueness,
installation-order, and reversible-removal rules work as for class-family
extensions. Candidate-world validation ensures that no active conformance loses
its required callable contract.

## Memory management

Dab 0.1 uses tracing garbage collection for the managed Object heap. Every
0.1 VM uses GC; memory management is not selectable per class, per object, or
per library.

Managed references are strong by default. Dab also provides Objective-C-style
`weak` and `unowned` reference contracts:

```ruby
weak var @delegate : Delegate? = nil
unowned let @owner : Owner
```

Neither contract keeps its referent alive:

- a `weak` reference is nullable and is automatically cleared to `nil` when
  its referent is reclaimed;
- an `unowned` reference expresses a non-owning, non-null lifetime invariant.
  Access after the referent has been reclaimed fails with a defined
  dangling-reference error rather than permitting unsafe memory access.

These contracts remain meaningful under tracing GC: they control reachability
and object-graph semantics, not manual retain counts. Native resources and
foreign memory still require separate deterministic lifetime APIs; GC does not
turn external handles into managed Object memory.

Resource-producing APIs may provide both scoped and escaping forms through the
same ordinary block-taking method:

```ruby
File.open(path) do |file|
  file.write!(contents)
end # file is closed deterministically

let file = File.open(path)
# The resource may escape this scope; its owner must eventually call close!.
```

The block form guarantees deterministic cleanup on normal completion, early
return from the block, or error propagation, and returns the block's result.
The non-block form returns the live resource and permits lifetimes longer than
one method call. It transfers cleanup responsibility to the caller. This is an
ordinary library API pattern built from Dab blocks and error handling, not a
special `using` statement.

Classes that wrap files, sockets, network connections, database connections,
and similar native resources may declare an explicit finalizer:

```ruby
class File
  finalize
    close! unless closed?
  end
end
```

A finalizer is a nondeterministic safety net for an abandoned resource. It may
release the underlying native resource, but code cannot rely on when it runs.
Explicit `close!` or a scoped block remains the deterministic contract.

Finalizers have a deliberately restricted lifecycle contract:

- a finalizer runs at most once for an object;
- a finalizing object cannot be resurrected by storing or otherwise publishing
  `self` into the live object graph;
- the VM provides no ordering guarantee between finalizers, including
  finalizers for related objects;
- the VM does not guarantee that pending finalizers run during normal or
  abnormal VM shutdown.

Programs must therefore not use finalizers for application-visible control
flow, persistence, commits, protocol messages, or any cleanup whose completion
is required for correctness.

If a finalizer raises an error, the VM reports it through its uncaught-error or
diagnostic handler. The error does not propagate into application code that
happened to be running when finalization was scheduled, and it does not stop
the VM from processing other pending finalizers. A finalizer failure does not
cause that finalizer to be retried.

For Dab 0.2, a whole-VM ARC mode is a planned design option. A VM would select
either tracing GC or ARC as one coherent object-memory policy. Mixing GC and
ARC at class or object granularity is explicitly out of scope. The common
language-level `weak` and `unowned` contracts are intended to work under either
VM policy, while the exact 0.2 ARC runtime contract remains a later design
decision.

## Parked open questions

This section is an inventory, not approved semantics. It preserves unresolved
questions while findings are being processed. Confirmed decisions elsewhere on
this page remain normative. Questions should return to the MASTER THREAD one at
a time; their answers move into the relevant normative section only after owner
confirmation.

### Ring and image construction

1. **Generated annotation expansion.** If an annotation processor generates a
   declaration carrying annotations, should those annotations automatically run
   later in the same annotation phase? The parked recommendation is yes: append
   them in FIFO creation order, process each annotation instance at most once,
   and reject cycles or expansion beyond a finite compiler limit.
2. **Cross-stage values.** Define the exact literal and captured-value payloads
   representable in a structural Ring image. Arbitrary scratch object identity
   and `scratch def` behavior are already forbidden from crossing the boundary,
   but the versioned representation of strings, collection literals,
   declaration references, and other metadata still needs a complete contract.
3. **Transformation API.** Define the exact candidate-image handle and query
   surface, including lookup, creation, replacement, deletion, provenance, and
   diagnostics. Candidate handles are already non-executable and distinct from
   ordinary runtime reflection. Also define class replacement in the presence
   of active named extensions. The parked recommendation is that replacement
   preserves those extensions and their installation order, then revalidates
   their selectors, signatures, fields, and conformances against the replacement
   class as part of the same candidate transaction. Any incompatibility rejects
   the candidate instead of silently deleting or detaching an extension. Also
   define argument forwarding for extension layers: whether bare `super()`
   forwards the original positional and keyword arguments, how a layer
   deliberately replaces them, and whether `prepend` and `append` bodies
   receive the target method's parameter bindings implicitly.
4. **Manifest and reproducibility.** Define Ring manifest versioning,
   source-unit identity and order, declared external inputs, provenance,
   deterministic serialization, cache keys, and invalidation. Arbitrary FFI or
   I/O effects are already outside transactional rollback and therefore need an
   explicit reproducibility policy. Decide whether standard Ring tooling must
   provide a scratch directory, capability manifest, sandbox, or transactional
   providers for common filesystem and database work. Such tooling can contain
   supported effects, but cannot make arbitrary external FFI effects
   rollback-safe. The manifest must also identify the designated CLI entry unit
   explicitly, and tooling should show whether each source unit contributes
   transformation-time statements or the one implicit runtime entry body.
5. **Application startup.** CLI entry-source selection and its implicit runtime
   callable are defined above. Define the exact cross-source order of runtime
   global initialization, failure behavior during initialization, whether any
   orderly-shutdown hook exists, and how non-CLI application kinds select their
   entry. Application execution already begins only after final sealing.

### Construction and initialization

6. **Split initialization and setup.** Resolve partially initialized dispatch
   through two explicit construction phases. The current parked proposal is:
   `initialize` establishes declared-field invariants, may use the required
   explicit `super(...)` chain, and cannot invoke ordinary methods on or escape
   `self`. After the most-derived initializer returns successfully and every
   required field is initialized, the VM automatically runs a special
   argumentless `setup` declaration from the root class to the most-derived
   class. Each class may declare at most one `setup`; it is implicitly
   mutation-capable, absent from ordinary dispatch, and cannot be called
   manually. Parent chaining is automatic, so `super` inside `setup` is
   forbidden and hook order cannot be skipped or rearranged. Only after every
   setup hook succeeds does `Type.new(...)` return the object. This means a
   parent setup observes final field values written by the child initializer.
   An explicit `initialize` is optional when declaration defaults initialize
   every required field and the superclass provides an argumentless
   construction path. In that case the compiler synthesizes the argumentless
   initializer and required `super()` call; `new()` still runs the complete
   setup chain. A class must declare `initialize` when it needs constructor
   arguments, imperative field initialization, or arguments for a superclass
   initializer. Still decide the evaluation restrictions and ordering of
   declared field defaults, what happens when setup raises, whether `self` may
   escape before the complete setup chain succeeds, and whether extensions may
   contribute setup hooks. Specify one construction state machine covering
   allocation, superclass-argument evaluation, field defaults, every
   initializer, invariant validation, root-to-leaf setup, and failure cleanup.
   The parked recommendation keeps `self` unpublishable until all setup hooks
   succeed and forbids extension-contributed setup hooks in Dab 0.1.

   The proposed initializer call boundary is specifically about the
   under-construction instance:

   ```ruby
   @parent_field = instfun(number)          # invalid implicit self call
   @parent_field = self.instfun(number)     # invalid explicit self call
   @parent_field = Child.classfun(number)   # valid qualified class-method call
   @parent_field = purefun(number)          # valid lexical pure-function call
   ```

   Calls on constructor arguments and other fully formed objects remain
   ordinary calls. A class method must use its explicit class receiver inside
   `initialize`; bare lookup must not silently reinterpret it as a class-method
   call. A pure function declared lexically inside the class has no receiver,
   so bare lookup may call it without exposing the initializing instance.

### Declared and dynamic fields

7. **Separate field sigils.** Eliminate implicit creation of undeclared `@`
   fields. The parked proposal is that every `@field` reference must resolve to
   a field declared by the class, an ancestor, or an active extension; a typo
   such as `@namm` is always a compile-time error. Declared primary-class fields
   retain inline storage, while declared extension fields retain typed
   `EXTRA_INSTVARS` side-table storage.

   A distinct `$field` spelling explicitly accesses an undeclared dynamic field
   on the current instance:

   ```ruby
   @name = "Alice"       # requires a declared @name
   @namm = "Bob"         # compile-time error

   $nickname = "Al"      # dynamic field creation, type any
   puts($missing)        # nil
   ```

   Dynamic `$` fields use `EXTRA_INSTVARS`, have type `any`, return `nil` when
   missing, and may exist in any number. Writing one is mutation and therefore
   requires mutable receiver access. Like `@`, bare `$field` means the current
   instance; direct `other.$field` access remains forbidden and uses explicit
   reflection instead. Reflection distinguishes inline declared fields,
   declared extension fields, and dynamic `$` fields.

   Still decide whether `$field` is permitted during `initialize`, whether a
   dynamic class-object equivalent exists, whether `$name` and declared
   `@name` may coexist, and the exact deletion/enumeration APIs. The `$` sigil
   also deliberately differs from Ruby's global-variable convention because
   Dab globals already use explicit `global` declarations. Also define whether
   code in a class may directly access private fields on another instance of
   that same class, and which private or protected members a named extension of
   that class may access.

### Type and dispatch coherence

7A. **Applied generic identity and `exact`.** The earlier rule gave
    `Box[Dog]` and `Box[exact Dog]` different reified contracts but shared
    `@@` state and one closed-extension chain. This is unsafe when class state
    or an extension depends on `T`: a value valid for the broader contract may
    violate the exact contract. Decide whether full applied descriptors own
    distinct class state and closed-extension identity while sharing code and
    layout, or whether `exact` is forbidden in reified generic applications.
    Separately decide whether constructor inference should infer nominal `Dog`
    by default and require explicit `Box[exact Dog]`, instead of making
    exactness propagate automatically.
7B. **Metatypes and class values.** Define the static type and runtime identity
    of class values such as `Dog` and `Box[Dog]`, including whether the spelling
    is `Class[T]`, `Type[T]`, or another form. Specify their relationship to
    `Object`, class-method dispatch, storage in variables, generic inference,
    protocol names, `value.class`, and preservation of complete applied generic
    contracts.
7C. **Nullable and omitted-annotation surface.** Define concrete optional
    chaining and checked-unwrap syntax, result typing, evaluation order, and
    failure class. Specify the default for omitted parameter annotations.
    Omitted return annotations already use the most precise safe compiler-proven
    contract and fall back to `any`. The value/type spellings are fixed as
    lowercase `nil` and final singleton type `Nil`.
7D. **Protocol default conflicts.** When several active protocols provide the
    same selector and a class supplies no implementation, define an explicit
    conflict rule. The parked recommendation rejects installation-order
    selection and requires either a class implementation or an explicit
    qualified choice.
7E. **Operator relation model.** Reconcile the rule that `def` introduces an
    ordinary receiver-dispatched method with commutative pair dispatch and
    most-specific relation selection. Decide whether operators use a dedicated
    relation declaration parallel to `equality with`, or remain ordinary
    explicit-parameter methods without pair dispatch.
7F. **Callable labels and local names.** Public parameter names remain keyword
    labels under the current accepted-call-set model. Decide whether a
    contextual closure may inherit those external labels from its expected
    callable type while using different local pipe names, and whether methods
    eventually need distinct external labels and implementation-local names.
7G. **Immutable-class enforcement.** `immutable class` and the equivalence of
    `Foo` with `const Foo` are fixed. Define whether immutable classes may have
    `var` fields during construction, whether any lazy internal cache is
    permitted, whether `$` dynamic fields are always forbidden, whether every
    subclass must also be immutable, and whether the modifier constrains only
    instances or also the class object's `@@` state. Preserve the public
    guarantee that no observable instance mutation is possible after
    construction.

### Runtime and native boundary

8. **Foreign memory and unsafe code.** Define owned native buffers, borrowed
   pointers, pinning, allocation and release, FFI argument lifetimes, and
   failure behavior. Decide whether raw-pointer dereference, pointer arithmetic,
   and unchecked native casts require an explicit `unsafe do ... end`, while
   validated wrappers remain safe ordinary code. Independently, define and
   verify a trap-safe implementation of `unowned`: access after target
   collection must raise the specified dangling-reference error without first
   dereferencing reclaimed storage. The language need not mandate tombstones,
   dependent-pointer tables, or another specific VM representation. The first
   concrete acceptance slice is the pinned native provider behind String case
   folding, NFC normalization, and default word-boundary segmentation; specify
   its UTF-8 buffer and length ABI, iterator or callback ABI, output ownership,
   cleanup, provider discovery and packaging, and native-failure translation.
9. **Resource protocol and diagnostics.** Decide whether Dab 0.1 standardizes a
   `Resource` or `Closable` protocol and whether statically visible abandoned
   resources produce a compiler warning. Scoped block cleanup, explicit
   `close!`, and nondeterministic finalizers are already defined. The current
   examples also give `File.open(path)` both an escaping `File` result and a
   trailing-block result despite the no-overloading rule. Decide whether to use
   distinct precise APIs such as `File.open(path)` and
   `File.with_open(path) do ... end`, or define another single-signature
   mechanism that preserves precise result types.
10. **Concurrency model.** Decide whether Dab 0.1 is single-threaded or exposes
   threads, tasks, or async I/O. Any concurrency contract must define scheduling,
   synchronization, mutable-global behavior, closure capture across execution
   contexts, and GC/finalizer interaction.
11. **Runtime reflection.** Define the read-only reflection surface of the
   sealed application image, dynamic invocation contracts, metadata
   availability, and exact failure behavior. Runtime structural mutation is
   already forbidden. Include inspection of the effective ordered method chain
   and each layer's extension and Ring provenance so developers can explain
   `replace`, `prepend`, `append`, and `around` composition without
   reconstructing installation history manually.
12. **Runtime error taxonomy.** Assign exact public error classes to structural
    mutation, dangling `unowned` access, dispatch ambiguity, failed dynamic
    argument binding, and native-boundary failures where the current text names
    only a category. Also decide whether a lexical callable binding that
    shadows a same-named implicit-receiver method produces a warning suggesting
    explicit `self.name(...)`; resolution itself remains the already-defined
    lexical-first rule. Specify provenance-rich namespace and `using`
    ambiguity diagnostics that enumerate every matching fully qualified
    declaration and the directive that made it visible.

### Core values and standard library

13. **Pure functions and compile-time evaluation.** Define a verified
    `pure def` form for free or namespace functions. The current proposal is
    that a pure function has no `self`, can call only other pure callables, and
    cannot read or mutate object fields, mutable globals, I/O, FFI, time,
    randomness, runtime reflection, or other effectful state. The compiler
    verifies purity transitively and may evaluate a pure call at compile time
    when every input is a compile-time value; the same function remains callable
    at runtime.

    The parked proposal allows a pure call in a default value, declared field
    default, or annotation argument when every argument is itself a compile-time
    value and evaluation produces a value permitted in that context:

    ```ruby
    pure def default_port(scheme : String) : Int
      scheme == "https" ? 443 : 80
    end

    pure def replacement_message(name : String) : String
      "use " + name
    end

    def connect(port : Int = default_port("https"))
      # ...
    end

    [deprecated(replacement_message("send"))]
    def receive
      # ...
    end
    ```

    Such a context requires compile-time completion. Exceeding the deterministic
    evaluator budget, raising an error, or producing a nonrepresentable result
    is a compilation error; it never silently becomes runtime default or
    metadata evaluation. A collection result is stored as immutable image data
    and freshly materialized for each defaulted call under the existing
    no-shared-default rule.

    A `pure def` written lexically inside a class is a type-scoped function, not
    an instance or class method: it has no receiver, is available through bare
    lexical lookup inside that class, and may be explicitly type-qualified from
    outside according to its visibility. Built-in arithmetic and other
    compiler-verified pure primitives remain usable from pure functions.

    Still decide whether pure functions may allocate non-literal values, raise
    deterministic errors during ordinary runtime calls, accept pure callable
    parameters, read immutable image constants, or evaluate a pure declaration
    introduced in the same Ring without violating the candidate non-execution
    boundary. Also define qualification syntax, collision rules with instance
    and class methods, generic-type-parameter access, evaluator budgets, and
    how user-defined operators prove purity. Keep semantic purity distinct from
    a possible later compile-time-required declaration spelling.
14. **Numeric contract.** Define built-in integer widths, literal inference,
    overflow behavior, numeric promotion and conversion, floating-point
    semantics, and their equality and hashing interaction.
15. **String contract.** String instances are immutable, and their
    `normalized_casefold` method provides release-pinned, locale-independent
    `NFC(DEFAULT_CASE_FOLD(NFC(self)))` through a standard-library contract.
    Default word-boundary segmentation is also required, while the lower-level
    normalization API remains open. Define encoding, Unicode validity,
    indexing units, slicing, support for other normalization forms, and the
    remaining FFI conversion boundaries.
16. **Collection contracts.** Define `Array`, `Map`, and `Set` equality,
    hashing requirements, iteration order, duplicate literal entries, mutation
    during iteration, and element, key, and value type inference. Literal
    syntax, fresh default materialization, explicit `shallow_copy`, and the
    absence of an ambiguous bare `copy` alias are already fixed. Define the
    separate `deep_copy` graph contract, including alias preservation, cycles,
    resources, and unsupported object kinds. Decide the normative
    hash-collection law for separately defined equality and
    `Hashable`: when two values compare equal and both are valid hash keys,
    whether they must produce the same hash, including across different runtime
    classes participating in a symmetric equality relation.
17. **Minimum standard library.** Define the Dab 0.1 supported contracts for
    collections, files, sockets, time, processes, environment access,
    randomness, and other APIs required by the selected general-purpose
    acceptance programs. `Path` is already fixed as an immutable class, while
    `Path.new(String)` and `/` are fixed as non-accessing lexical construction
    and relative-only joining that preserve literal `.` and `..` segments.
    Explicit `normalized` performs lexical cleanup without filesystem access or
    symlink resolution. Relative normalization preserves unresolved leading
    `..`, while absolute normalization cannot traverse above its root. Platform
    representation, filesystem resolution, comparison, exact errors, and
    filesystem interaction remain to be specified. The `wordfreq` acceptance
    program requires incremental `InputStream` consumption whose strict UTF-8
    decoding and Unicode word segmentation produce results independent of
    underlying chunk boundaries. Concrete programs and library contracts are
    developed in
    [Dab 0.1 Standard Library and Acceptance
    Programs](Dab-0.1-Standard-Library-and-Acceptance-Programs).

### Explicitly deferred beyond Dab 0.1

18. **Whole-VM ARC.** Define the optional Dab 0.2 ARC policy and its observable
    compatibility with the common `weak` and `unowned` contracts. Per-class and
    per-object GC/ARC mixing remains excluded. GC-authored programs may contain
    strong reference cycles that are correct under tracing GC but leak under
    ARC, so selecting ARC cannot be advertised as operationally transparent
    without an ownership audit. Define an opt-in ARC-readiness analyzer,
    including diagnostics for statically evident cycles and guidance for
    intentional cycles that require `weak` or `unowned`; ordinary Dab 0.1 GC
    builds should not warn merely because a sound GC-managed cycle exists.
19. **Explicit wrapper results.** Decide whether later Dab adds nominal
    `Optional[T]`, `Result[T, E]`, or similar wrappers alongside transparent
    unions and `as?`.
20. **Additional frontends and loading models.** Reassess alternative syntax
    frontends, package/module loading, runtime code loading, and live-image
    upgrades only after the canonical Dab 0.1 image and tooling are stable.
    These features are not part of Dab 0.1.

Implementation truth, artifact hardening, and acceptance gates remain tracked
separately in the [Scenario B work log](Scenario-B-Modernization).
