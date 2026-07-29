# Dab 0.1 Language Design Decisions

**Status:** owner-confirmed working design baseline<br>
**Scenario:** B — incremental modernization of the existing Dab implementation<br>
**Recorded:** 2026-07-29<br>
**Compatibility posture:** Dab 0.1 may make unrestricted breaking changes because
there is no real Dab software whose source compatibility must be preserved.

This page records target language decisions made in the Scenario B MASTER
THREAD. It is normative for subsequent design work, but it does **not** claim
that the current compiler or VM implements these semantics. Implementation
changes still require focused specifications, tests, and the safety gates in
the [Scenario B work log](Scenario-B-Modernization).

## 1. Canonical syntax and frontends

- Dab 0.1's canonical syntax is Ruby-esque.
- Multiple frontends over shared semantics and runtime remain an architectural
  goal. A brace-based frontend may coexist with canonical Dab, but it is not
  the default syntax.
- Calls with arguments require parentheses.
- Both `response.length` and `response.length()` call the same zero-argument
  method. The canonical formatter omits parentheses for zero-argument calls.
- Parentheses around conditions are optional. During migration, the canonical
  formatter may preserve existing condition parentheses.
- Semicolons are optional. During migration, the canonical formatter may
  preserve existing semicolons.
- Native function declarations use bodyless `extern def`.
- Class-object methods use `def self.name`.

Example:

```ruby
class Client
  extern def socket(domain : Int32, type : Int32, protocol : Int32) : Int32

  def self.default
    Client.new
  end

  def connect(host : String, timeout : Int = 5)
    # ...
  end
end
```

The exact native-library/link annotation remains undecided.

## 2. Universal object model and types

- Everything is an `Object`, including `Nil`.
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
Bar?         # Bar, any subclass, or Nil
exact Bar?   # exactly Bar or Nil
```

Type-level `!` is not used. It is reserved for mutation-capable method names.
For a final class, `Bar` and `exact Bar` are equivalent.

Examples:

```ruby
var dynamic_value                 # implicit any; dynamic calls allowed
var explicit_dynamic : any        # identical to the line above
var object_only : Object          # only Object's static interface is visible
let token : const exact Token?    # read-only exact Token or Nil
```

## 3. Protocols

- Protocol conformance is nominal.
- Protocols may require methods, including zero-argument methods used with
  property-style call syntax.
- Protocols may provide stateless default method implementations.
- Protocols have no storage and no constructors.
- A class implementation overrides a protocol default.
- Parameter names and receiver mutability are part of a protocol requirement.

## 4. `Nil`, nullable access, and truthiness

- Ordinary access through a nullable static type is forbidden until the
  compiler proves the value is non-`Nil`.
- Supported ways to handle a nullable value include flow narrowing, optional
  chaining, and an explicit checked unwrap.
- A dynamic call through `any` remains permitted; dispatching it on `Nil` may
  raise the normal catchable dispatch error.
- Truthiness is a fixed language rule and cannot be customized by user-defined
  classes.

The following values are falsey:

- `false`;
- `Nil`;
- numeric zero;
- an empty string;
- an empty collection.

Every other value is truthy.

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

## 6. Methods, properties, and mutation

- Properties are zero-argument methods, not a separate language feature.
- A normal method is non-mutating by default.
- `mutable def run` explicitly declares a mutation-capable method whose name is
  `run`.
- `def run!` declares a method whose name is `run!`; the bang is a language
  guarantee that the method is mutation-capable.
- A bang method cannot be declared const and cannot be called through a const
  reference.
- `def run!` and `mutable def run` are different methods.

Examples:

```ruby
def size : Int
  # callable through Foo and const Foo
end

mutable def clear : Nil
  # callable only through Foo
end

def run! : Nil
  # selector is run! and the method is always mutation-capable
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
  explicit argument handling rather than multiple declarations. Variadic
  parameter syntax has not yet been decided.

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

Default arguments are restricted to literals. Arbitrary default expressions
are not allowed; nontrivial defaults belong in the method body. The exact set
of permitted literal categories is still open, as recorded below.

## 9. Object construction

- Construction uses `Type.new(...)`.
- Allocation invokes `initialize`.
- `initialize` is implicitly mutation-capable.
- A successful `initialize` returns the newly allocated instance, not an
  arbitrary return value.
- A subclass initializer calls `super(...)` exactly once before using `self` or
  initializing subclass fields.
- The compiler may insert an argumentless `super()` automatically when valid;
  otherwise omission is an error.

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
- reading a missing extra field returns `Nil`;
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
requires an explicit reflection API.

## 11. Field initialization invariant

After `initialize` returns successfully, every declared field contains a value
permitted by its declared type.

- Fields declared as `Type` or `exact Type` must be assigned on every
  successful construction path.
- Fields declared as `Type?`, `exact Type?`, or `any` may default to `Nil`.
- A `let` field may be assigned at most once during initialization.
- A non-nullable `var` field must be initialized before construction
  completes; later assignments must still satisfy its declared type.
- Reading a provably uninitialized non-nullable field is a compile-time error.
- `self` cannot escape or be used before all required fields are initialized.
- A constructor path that raises or does not return does not need to complete
  initialization.

## 12. Visibility

- Methods are public by default.
- Fields are not externally accessible through syntax such as `point.@x`.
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
  trace.
- A dynamically resolved mutation-capable non-bang call through `const any`
  raises a catchable `MutabilityError`.

## Open design edge

Only this boundary of the decisions above remains unresolved:

- Default argument values must be literals, but Dab still needs to decide
  whether mutable collection/object literals are forbidden or create a fresh
  value for every call. The current recommendation is to allow only immutable
  scalar literals such as `Nil`, booleans, numbers, and strings.

Further design questions should be resolved one at a time in the MASTER THREAD
and appended here only after owner confirmation.
