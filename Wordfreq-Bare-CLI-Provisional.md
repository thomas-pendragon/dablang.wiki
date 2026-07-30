# Provisional `wordfreq` Bare CLI

**Status:** executable design specimen; not yet canonical Dab 0.1 source  
**Program:** `wordfreq`  
**Layer:** bare CLI

This page turns the confirmed `wordfreq` behavior into one complete program so
that further language and standard-library discussion can critique concrete
code. The behavioral target remains
[Dab 0.1 Standard Library and Acceptance
Programs](Dab-0.1-Standard-Library-and-Acceptance-Programs).

The source below deliberately proposes names for APIs that have not yet been
finalized. Those names are collected after the program. Presence in this
specimen is not confirmation of the API.

## Complete provisional source

```ruby
class UsageError < Error
end

class CommandLine
  public let @top : Int = 20
  public let @files : const Set[String] = {,}
  public let @help : Bool = false
  public let @stdin : Bool = false

  autoinitialize
end

class CommandLineParser
  private writable var @top : Int? = nil
  private let @files : Set[String] = {,}
  private let @remaining : Array[String]
  private writable var @option_mode = true
  private writable var @stdin = false

  initialize(values : const Array[out String])
    @remaining = values.shallow_copy
  end

  mutable def parse_arguments : CommandLine
    while !@remaining.empty?
      let argument = @remaining.shift!

      unless option_mode?
        add_source!(argument)
        next
      end

      if argument == "-"
        @stdin = true
      elsif argument == "--"
        @option_mode = false
      elsif argument == "--help" || argument == "-h"
        return CommandLine.new(help: true)
      elsif argument == "--top" || argument == "-n"
        raise UsageError.new("missing value for #{argument}") if @remaining.empty?
        @top = parse_top(@remaining.shift!)
      elsif argument.start_with?("--top=")
        @top = parse_top(argument.delete_prefix("--top="))
      elsif argument.start_with?("-")
        raise UsageError.new("unknown option: '#{argument}'")
      else
        add_source!(argument)
      end
    end

    CommandLine.new(
      top?: @top,
      files: @files,
      stdin: stdin? || @files.empty?
    )
  end

  private def add_source!(argument : String)
    @files.add!(argument)
  end

  private def parse_top(text : String) : Int
    raise UsageError.new("--top may be specified only once") unless @top.nil?

    let value : Int? = Int.parse(text)

    raise UsageError.new("invalid value for --top: '#{text}'") if value.nil?
    raise UsageError.new("--top must be non-negative: '#{text}'") if value < 0

    value
  end
end

class Counter
  let @standard_input : InputStream
  let @counts : Map[String, Int] = {}

  initialize(standard_input : InputStream)
    @standard_input = standard_input
  end

  def process!(filename : String)
    File.open(Path.new(filename)) do |file|
      count_words!(file)
    end
  end

  def process_stdin!
    count_words!(@standard_input)
  end

  def counts : const Map[String, Int]
    @counts
  end

  private def counted_segment?(segment : String)
    segment.unicode_scalars.any? do |scalar|
      scalar.letter? || scalar.number?
    end
  end

  private def count_segment!(segment : String)
    if counted_segment?(segment)
      let word = segment.nfc.casefold.nfc
      let previous = @counts.get(word) ?? 0
      @counts.set!(word, previous + 1)
    end
  end

  private def count_words!(input : InputStream)
    let decoder = UTF8.strict_decoder
    let segmenter = Unicode.default_word_segmenter

    input.each_chunk do |bytes|
      decoder.push!(bytes) do |text|
        segmenter.push!(text) do |segment|
          count_segment!(segment)
        end
      end
    end

    decoder.finish! do |text|
      segmenter.push!(text) do |segment|
        count_segment!(segment)
      end
    end

    segmenter.finish! do |segment|
      count_segment!(segment)
    end
  end
end

def sorted_counts(
  counts : Map[String, Int]
)
  let rows = counts.entries

  rows.sort! do |left, right|
    if left.value > right.value
      -1
    elsif left.value < right.value
      1
    else
      left.key.compare_unicode_scalars(right.key)
    end
  end

  rows
end

def write_results!(
  counts : Map[String, Int],
  limit : Int,
  output : OutputStream
)
  let rows = sorted_counts(counts)
  var emitted = 0

  for row in rows
    break if emitted >= limit
    output.write("#{row.value}\t#{row.key}\n")
    emitted += 1
  end
end

def write_help!(output : OutputStream)
  output.write(<<~HELP)
    Usage: wordfreq [options] [file...]

    Count Unicode words from files or standard input.

    Options:
      -n N, --top N, --top=N  output at most N words (default: 20)
      -h, --help              show this help and exit

    A file named '-' reads standard input.
    With no file arguments, standard input is read.
  HELP
end

def write_usage_error!(
  name : String,
  usage_error : UsageError,
  output : OutputStream
)
  output.puts("#{name}: #{usage_error.message}")
  output.puts("Try '#{name} --help' for more information.")
end

def write_processing_error!(
  name : String,
  processing_error : Error,
  output : OutputStream
)
  output.puts("#{name}: #{processing_error.message}")
end

begin
  let command_line = CommandLineParser.new(arguments).parse_arguments

  if command_line.help?
    write_help!(stdout)
    return 0
  end

  let counter = Counter.new(stdin)

  counter.process_stdin! if command_line.stdin?

  for filename in command_line.files
    counter.process!(filename)
  end

  write_results!(counter.counts, command_line.top, stdout)
  return 0
rescue usage_error : UsageError
  write_usage_error!(program_name, usage_error, stderr)
  return 2
rescue processing_error : Error
  write_processing_error!(program_name, processing_error, stderr)
  return 1
end
```

## Behavior represented by the source

- Before `--`, one or more explicit `-` arguments select the same borrowed
  `stdin` once and are not retained in `CommandLine.files`. If the resulting
  file Set is empty, stdin is also selected by default.
- After `--`, every token is a literal filename, including `-`; a literal `-`
  is retained in `CommandLine.files`.
- Repeated occurrences of the same named file collapse to one Set member, just
  as repeated `-` arguments collapse to one stdin selection.
- Named files are closed by the scoped `File.open` block. Their processing
  order follows the still-provisional iteration contract of `Set`.
- One `Counter` owns the aggregate map; each `process!(filename)` call consumes
  exactly one named source and adds its words to that shared result.
- Options are recognized anywhere before `--`.
- `--top`, `--top=`, and `-n` share one non-negative integer limit and reject
  duplicates.
- The nullable parsed limit is forwarded through the confirmed `top?: top`
  conditional-keyword syntax, so `nil` selects the initializer's declared
  default while `0` remains an explicitly supplied limit.
- `--help` and `-h` return immediately without opening input or constructing
  the Unicode decoder and segmenter.
- All files contribute to one `Map[String, Int]`.
- Input is decoded and segmented incrementally, including across stream chunk
  boundaries.
- No output rows are written until every input has been consumed successfully.
- Rows use descending count and ascending Unicode-scalar key order.
- Usage failures return `2`; input and processing failures return `1`; success
  returns `0`.

## Provisional APIs exposed by the program

The program makes the following design proposals visible:

| Surface | Provisional contract used here |
| --- | --- |
| Integer parsing | `Int.parse(text, base: 10) : Int?` and strict `Int.parse!(text, base: 10) : Int`; omitting `base` selects decimal |
| String prefixes | `start_with?` and immutable `delete_prefix` |
| String Unicode | `unicode_scalars`, `nfc`, `casefold`, and `compare_unicode_scalars` |
| Unicode scalar | `letter?` and `number?` |
| Map | `get`, `set!`, and an `entries` array whose elements expose `key` and `value` |
| Array | `shallow_copy`, `shift!`, `empty?`, `any?`, and comparator-based `sort!` |
| Set | the empty literal `{,}`, `add!`, `empty?`, and iteration over unique values |
| Input stream | `each_chunk`, yielding byte buffers in source order |
| UTF-8 decoder | `UTF8.strict_decoder` returns a stateful decoder; `push!` accepts bytes and yields zero or more decoded String chunks, while `finish!` validates and yields any remaining text |
| Word segmentation | `Unicode.default_word_segmenter`, incremental `push!`, and `finish!` |
| Files | scoped, read-only `File.open(Path) do ... end` |
| Output stream | `write` and `puts`, both raising on output failure |

The comparator passed to `sort!` follows the familiar negative/zero/positive
contract. `compare_unicode_scalars` is locale-independent and compares the NFC
keys by Unicode scalar value.

`shallow_copy` creates a new mutable Array while preserving references to the
same elements. That is sufficient here because String is immutable and the
parser mutates only the outer Array. Dab does not provide an ambiguous bare
`copy` alias. `deep_copy` is a distinct future graph-copy contract rather than
an alternate interpretation selected by context.

`UTF8.strict_decoder` returns the incremental decoder object itself. It does
not return or yield one Unicode code point at a time. Its `push!` blocks receive
decoded String chunks; code-point iteration begins later through
`string.unicode_scalars`.

`for value in collection` and `collection.each do |value|` consume the same
iteration protocol, but they are not syntactic synonyms. A `for` body is a
lexical loop body, so its `break` and `next` target that loop and `return`
returns from the enclosing callable. An `each` body is a closure under Dab's
confirmed closure rules; its `return` returns only from that closure, and it
cannot use `break` or `next` to control the iterator. The scalar predicate uses
`any?` because that directly expresses the required Boolean reduction.

## Deliberately provisional choices

This specimen makes several concrete choices solely so it can be complete:

- encountering `--help` returns immediately and ignores every later argument;
- an attached short form such as `-n10` is rejected as an unknown option;
- before `--`, one or more `-` arguments select a single stdin pass before the
  named files; after `--`, `-` is a literal filename;
- `File.open(Path)` means read-only binary input and its block argument
  conforms to `InputStream`;
- exact diagnostic text is shown but is not yet a confirmed stable interface;
- decimal is the default for `Int.parse` and `Int.parse!`; whether they accept
  leading `+`, non-ASCII digits, or surrounding whitespace still needs a
  decision;
- the decoder and segmenter callback APIs are proposals, including how
  `finish!` yields any remaining text or segment; and
- `File.open` still exposes the known no-overloading question between scoped
  and escaping resource forms.

These are now reviewable lines of code rather than abstract questions.
