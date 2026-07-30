# Dab 0.1 Standard Library and Acceptance Programs

**Status:** active example-driven design track<br>
**Scenario:** B — incremental modernization of the existing Dab implementation<br>
**Started:** 2026-07-30

This page designs the Dab 0.1 standard library through complete representative
programs. It complements the
[language design baseline](Dab-0.1-Language-Design-Decisions): the language page
owns general semantics, while this page owns concrete library contracts and the
programs that exercise them.

## Method

Each acceptance program must produce:

- canonical Dab source that reads as a complete program rather than an isolated
  syntax example;
- the standard-library types and callable contracts required by that source;
- any language semantics exposed or challenged by the program;
- the compiler and VM capabilities required to execute it;
- behavioral acceptance tests, including failures and edge cases.

Examples drive design but do not silently decide it. An API or semantic choice
remains proposed until the owner confirms it in the MASTER THREAD. Confirmed
general language semantics are copied into the language design baseline;
confirmed library contracts remain here.

## Program sequence

1. **Word-frequency CLI — confirmed first program.** Exercise command-line
   arguments, files and standard input, UTF-8 text, iteration, strings,
   collections, sorting, errors, resource cleanup, standard output and error,
   and process exit status.
2. **JSON HTTP service — proposed later program.** Exercise networking,
   serialization, routing, concurrency, cancellation, and structured errors.
3. **SQLite-backed application — proposed later program.** Exercise FFI,
   resource lifetimes, transactions, timestamps, and domain modeling.
4. **Reusable library plus executable — proposed later program.** Exercise
   namespaces, public API design, testing, packaging, and documentation.

Only the first program is currently selected. The later sequence is a working
proposal and may change as the first program exposes dependencies.

## Program 1: word-frequency CLI

### Confirmed purpose

Build a Unix-style command-line program that reads text from files or standard
input and prints the most frequent case-insensitive segments defined by the
Unicode default word-boundary rules. It does not claim language-tailored or
dictionary-quality tokenization. It must be substantial enough to force
coherent foundational library contracts while remaining small enough to
specify and implement end to end.

### Confirmed command behavior

With no positional file arguments, `wordfreq` reads text from `stdin`. This is
the normal pipeline form:

```text
cat novel.txt | wordfreq --top 20
```

The bare, structured-parser, and declarative implementations must produce the
same result for the same standard-input bytes and options.

When several files are supplied, `wordfreq` treats them as one combined corpus
and emits one aggregate frequency table:

```text
wordfreq chapter1.txt chapter2.txt chapter3.txt
```

Before `--`, a positional `-` represents `stdin`, including when mixed with
file paths. All sources contribute to the same aggregate corpus:

```text
cat notes.txt | wordfreq chapter.txt - appendix.txt
```

The parsed named-file collection is a `Set[String]`. Repeating the identical
filename argument String selects that named source once; lexical alternatives,
symlinks, and other paths to the same filesystem object are not deduplicated.
One or more pre-terminator `-` arguments select one stdin pass. After `--`,
every token is a literal path, so `-` names a file rather than stdin.

Wordfreq deliberately processes stdin before every named file. Named files may
be processed in any order, regardless of their original command-line
positions. Successful aggregate output does not depend on source order; when
several named inputs would fail, which named-file failure is reported first is
unspecified. This is part of the program contract rather than an accidental
consequence of a particular Set implementation.

The aggregate is all-or-nothing. If any requested file cannot be opened,
cannot be read completely, or fails strict UTF-8 decoding, the complete
invocation fails and emits no frequency rows on `stdout`. The error is reported
through `stderr`; exact wording and status belong to the common CLI error
contract.

`--top N` limits output to at most `N` words. When the option is omitted, it
defaults to `20`:

```text
wordfreq novel.txt
wordfreq --top 20 novel.txt
```

These two invocations have identical behavior.

`-n N` is an exact short alias for `--top N`. Both forms use the same integer
parsing, validation, defaulting, error classification, and output semantics.
The long option also accepts an attached value: `--top=N` is exactly
equivalent to `--top N`.
The option is single-valued. Any second occurrence—whether repeated with the
same spelling or mixed as `--top` and `-n`—is a validation error with status
`2`; Dab does not silently choose the last value.
`--` terminates option parsing. Every later token is a positional file path,
including a name beginning with `-`; for example, `wordfreq -- --top` reads a
file literally named `--top`.
Before the terminator, recognized options may appear anywhere among positional
inputs. Thus `wordfreq first.txt --top 10 second.txt` reads both files and
applies one global result limit.

`N` must be a non-negative integer. `--top 0` is valid, succeeds, and emits no
frequency rows. A negative or non-integer value is a command-line validation
error; its exact diagnostic and exit status are defined later with the common
CLI error contract. The bare implementation parses it with `Int.parse(text)`;
decimal is the default when the integer parser's `base` argument is omitted.
`Int.parse(text) : Int?` returns `nil` when the text cannot be represented as
an Int. Its strict counterpart, `Int.parse!(text) : Int`, returns the parsed
value or raises an `Error`; the exact public parsing-error subtype remains part
of the numeric error taxonomy.

Default output is one headerless tab-separated row per selected word:

```text
42	the
17	language
9	dab
```

The exact row format is `COUNT<TAB>WORD\n`: an unpadded decimal count, one tab,
the word, and one newline. All three implementations must emit the same bytes.

The process status contract is:

- `0` for success;
- `2` for command-line syntax and option-validation errors;
- `1` for expected file, input, decoding, Unicode-provider, and output I/O
  errors.

All three implementations use the same classification. Expected failures are
reported through `stderr`; frequency rows belong only on `stdout`.

The standard-library surface uses `IOError` for file and stream failures,
`PathError` for invalid lexical paths, and `UnicodeError` for Unicode-provider,
segmentation, and decoding failures; the strict decoder's more specific
`UTF8DecodeError` is a `UnicodeError`. The bare program wraps expected input
failures in its own `InputError` with either the filename or `standard input`
in the message. Dab's automatic cause chain retains the original error.
Output `IOError` values are reported directly. Other `Error` subclasses are
not caught by the program's ordinary processing-failure handler.

A closed output pipe is the deliberate exception. Wordfreq does not print a
`BrokenPipeError` diagnostic and does not convert it to ordinary status `1`.
The error escapes to the CLI runner's silent broken-pipe boundary. On POSIX,
`wordfreq huge.txt | head` therefore behaves like `cat`, `yes`, and `seq`: the
producer ends through `SIGPIPE` (conventionally observed as `141`), while the
pipeline without `pipefail` reports the successful final consumer.

`--help` is a successful early-exit path. It writes the command's help text to
`stdout`, returns status `0`, and does not open or read any input or initialize
the Unicode provider. The bare implementation's committed help bytes are the
golden result that the structured parser and declarative DSL must generate.
`-h` is an exact alias: both forms produce byte-for-byte identical output and
behavior.

Rows are ordered by descending count. Equal counts are ordered by ascending,
locale-independent Unicode scalar sequence of the NFC
`normalized_casefold` word. Output ordering never depends on the process
locale.

The implementation obtains rows through `counts.entries`.
`Map#entries` returns a fresh mutable snapshot Array even when called through a
const Map receiver. Sorting that Array therefore cannot mutate the frequency
Map; its entries retain the same key and value references under Dab's shallow
const rules.

The program represents decoded text and words with immutable `String` values.
`normalized_casefold` produces a new String rather than mutating input text.

Every input is decoded strictly as UTF-8. An invalid byte sequence is a fatal
input error for the complete invocation; `wordfreq` never silently inserts a
Unicode replacement character. The diagnostic identifies the filename or
standard input, the status is `1`, and no frequency rows are emitted.

Each extracted word is transformed with locale-independent normalized Unicode
default case folding before counting and output:

```text
Dab, DAB, dab       -> dab
Straße, STRASSE     -> strasse
```

The program calls the standard `normalized_casefold : String` instance method
on String. Its initial implementation is materialized by a lower Ring through
a pinned native Unicode FFI provider. The provider is not exposed to
application code, and all three wordfreq implementations must produce
identical results for the Unicode data version pinned by the Dab release.

The exact word-key operation is one ordinary String call:

```ruby
let word = segment.normalized_casefold
```

Its contract is `NFC(DEFAULT_CASE_FOLD(NFC(segment)))`; the normalization
steps are guaranteed by `String#normalized_casefold`, not repeated manually by
applications.

Canonically equivalent spellings therefore share one count, and emitted words
are NFC. For example, precomposed `café` and `cafe` followed by a combining
acute accent produce the same `café` row.

Input text is tokenized with the Unicode default word-boundary algorithm from
the same release-pinned data version. `wordfreq` retains a segment only when it
contains at least one Unicode Letter or Number. Surrounding punctuation and
whitespace are not words; numeric segments such as `2026` are counted; and
standard internal word punctuation such as the apostrophe in `don't` follows
the pinned Unicode boundary rules rather than host-locale behavior.

Each input is processed incrementally through an `InputStream`; `wordfreq` does
not read a complete file or complete `stdin` into one String before counting.
The observable result must be independent of the stream's chunk sizes. In
particular:

- the strict UTF-8 decoder carries an incomplete scalar sequence across a chunk
  boundary and rejects malformed input or an incomplete sequence at end of
  stream;
- Unicode word-boundary segmentation carries sufficient state across chunks,
  so splitting a word between two reads does not split the logical word; and
- normalization and case folding are applied to complete extracted words, not
  independently to arbitrary byte or text chunks.

The decoder and segmenter `process do ... end` lifecycle flushes and validates
its stage only after the body completes normally. If the body raises, the stage
discards unfinished state and propagates the original error without a normal
final flush. Cleanup cannot replace that primary failure with a secondary
decoder or segmenter error.

The implementation retains the frequency map and only the decoder, segmenter,
and current-token state needed for streaming. A single unusually long word and
the set of unique normalized words can still consume corresponding memory, but
memory use does not otherwise scale with the full input byte length. The
all-or-nothing output rule still applies: no frequency rows are written until
every input stream has been consumed and validated successfully.

This deliberately makes `wordfreq` an acceptance test for native library
materialization, UTF-8 buffer passing, returned-buffer ownership and cleanup,
incremental decoding and segmentation, native-error translation, cross-platform
packaging, and deterministic Unicode versioning.

### Confirmed implementation ladder

The same word-frequency behavior will be expressed at three abstraction
levels:

1. **Bare CLI.** Use `arguments`, `env`, standard streams, paths, and explicit
   parsing directly. It consumes every selected `InputStream` incrementally.
   This version defines the foundational process and I/O contracts.
2. **Structured CLI layer.** Use a standard argument parser that separates
   options from positional inputs. Conceptually,
   `["--top", "10", "input.txt"]` becomes an option mapping such as
   `{"top": "10"}` plus positional inputs `["input.txt"]`.
3. **Declarative CLI DSL.** Describe the command through standard Ring
   annotations and declarations, then generate or install behavior over the
   same structured and bare layers.

All three implementations must share the same core word-frequency behavior and
acceptance fixtures for equivalent inputs. Higher layers may add validation,
generated help, and corresponding layer-specific fixtures, but they do not
receive a separate runtime model.

The owner supplied this initial DSL sketch:

```ruby
[cli]
class Wordfreq
  option :top, Integer, "maximum number of words"

  def run!
    # ...
  end
end
```

This records intent rather than final syntax. The exact `option` declaration,
symbol representation, numeric type name, generated members, and interaction
with the canonical parentheses rule remain to be designed.

The first complete bare implementation is maintained separately as the
[Provisional `wordfreq` Bare CLI](Wordfreq-Bare-CLI-Provisional). It is an
executable design specimen rather than canonical source: confirmed behavior is
implemented in one place, while every API name and edge behavior introduced
only to make the program complete is identified as provisional on that page.

### Confirmed CLI execution model

The runner or package manifest designates one source unit as the CLI entry
unit. That unit's top-level executable statements form an implicit runtime
callable in the sealed image; ordinary source units continue to execute their
top-level statements only during Ring transformation.

The entry unit uses a bare standard-library process scope:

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

`arguments` excludes the executable name. `program_name` and
`startup_directory` are provided separately, and filesystem paths use a
first-class `Path` value rather than a `String`. `program_name` is the basename
used to invoke the program: directory components are removed, while aliases
and symlink names are preserved without canonical executable resolution.

For example, invoking `/usr/local/bin/wordfreq` exposes `"wordfreq"`. A
canonical executable path, if Dab later needs one, is a separate API.

`startup_directory` is the fixed launch-time working directory.
`current_directory` is a zero-argument method that returns the live process
working directory, while property-style syntax allows it to be read without
parentheses:

```ruby
let original = startup_directory
let observed_now = current_directory
```

`Path` is an immutable class, so `Path` and `const Path` are the same contract.
Joining, normalization, and component operations produce new values rather
than changing an existing path.

`Path.new(text : String)` constructs a lexical path without filesystem access.
It does not require the path to exist and preserves relative versus absolute
form. It also preserves literal `.` and `..` segments. The bare `wordfreq`
implementation converts each non-`-` positional input with this constructor
before attempting to open it.

Path uses `/` for lexical joining with a `Path | String` component and returns
a new value:

```ruby
let fixture = startup_directory / "fixtures" / "novel.txt"
```

Joining does not touch the filesystem. The right operand must be relative; an
absolute right operand is an invalid join and never silently discards the left
side. Its exact error class remains open. Joining preserves literal `.` and
`..` segments rather than cleaning them automatically.

Lexical cleanup is available only through the explicit zero-argument
`normalized : Path` method:

```ruby
let normalized_fixture = (
  startup_directory / "fixtures" / "." / "drafts" / ".." / "novel.txt"
).normalized
```

`normalized` returns a new Path and performs no filesystem access. In
particular, it does not inspect or resolve symlinks, require the path to exist,
or serve as filesystem canonicalization. Unresolved leading `..` segments are
preserved for relative paths, while an absolute path cannot traverse above its
root:

```ruby
Path.new("../../foo").normalized   # "../../foo"
Path.new("/../../foo").normalized  # "/foo"
```

Filesystem canonicalization and symlink resolution require separate operations
if the standard library later provides them. Further general-purpose Path
design is outside the `wordfreq` acceptance-program discussion.

`env` is a `const Map[String, String]` snapshot captured at CLI startup.
Process-global environment mutation, if any, is a separate future API and
cannot be performed through this Map.

It returns an `Int` process status directly:

```ruby
if arguments.empty?
  stderr.puts("usage: wordfreq [options] [files...]")
  return 2
end

# ...

stdout.puts(result)
return 0
```

There is no required source-level `main` function and no `[entrypoint]`
annotation. The standard CLI Ring validates the designated unit and installs
the runtime callable. Exact uncaught-error status and diagnostic behavior
remain open.

### Design areas

- executable entry point and process exit contract;
- command-line argument representation and parsing;
- stdin, stdout, stderr, and filesystem paths;
- deterministic file ownership and cleanup;
- buffered byte and text streams;
- UTF-8 decoding and invalid-input behavior;
- word segmentation, case handling, and normalization;
- `Map` counting, sorting, and deterministic tie-breaking;
- integer parsing and numeric failure behavior;
- user-facing diagnostics and testability.

### Open design sequence

Resolve these one at a time:

1. exact command invocation, inputs, outputs, and exit statuses;
2. command-line argument API;
3. path, file, and stream API;
4. UTF-8 decoding and word definition;
5. collection and sorting API;
6. error and diagnostic mapping;
7. complete canonical Dab source;
8. behavioral acceptance suite.
