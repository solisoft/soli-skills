# Soli language reference (verified on soli 2.28.2; rechecked on 2.36.3, changes up to 3.12.0 on 3.12.0)

Run anything below with `soli file.sl` or `soli -e '...'`. Scripts execute
top-to-bottom; no `main`.

## Variables and constants

```soli
name = "Alice"            # declares (no `let` needed)
let age: Int = 30         # `let` for a type annotation
const MAX_SIZE = 100
x = 5
x += 1                    # also -=, *=, /=, %=
x ||= 10                  # assign if falsy (nil or false only, since 3.0)
y = nil
y ??= 5                   # assign only if nil (keeps false / 0)
flag = false
flag ??= true             # stays false
h = {"a": 1}
h["b"] ||= 2              # works on hash entries
```

Inside a block (`each do`, `fn`), assigning to a name that exists outside
**mutates the outer variable** (closures capture by reference):

```soli
total_sum = 0
[1, 2, 3].each do |n|
  total_sum += n
end
total_sum   # 6
```

In a script, through 3.11.0, a block did not see a variable born in the `if`,
loop or `try` around it at the top level (nil, or the former value).

Use `let` inside the block only when you want a fresh local with the same name.
Avoid naming a variable after a builtin/global function (`url`, `response`,
`post` in specs…): `defined("url")` tells you whether a name is taken.

## Types and truthiness

`type(v)` / `v.class` return lowercase names: `int`, `float`, `string`,
`null`, `array`, `hash`; class instances report the class name (`Point`).

| Value | Truthy? |
|---|---|
| `false`, `nil` | falsy |
| everything else: `0`, `0.0`, `""`, `[]`, `{}`, `"a"` | truthy |

Since 3.0, as in Ruby. On 2.x `0`, `""`, `[]` and `{}` were falsy too.

`nil == null` is `true`. Write `nil`.

**Static type checker.** `soli script.sl`, `soli -e` and `soli check` type-check
first. Any value is a condition (`if items.length`, `if hash` pass). An
unannotated local reassigned with another type widens (`total = 0` then
`total = total * 1.5` is a Float) — only an annotated binding (`let x: Int`, a
typed parameter) refuses a value of another type, and so does a bare
`helper = 5` where `helper` is a `def` of the file, or a builtin at the top
level (both engines rebind the function; `let helper = 5` shadows it). Inside
a def, method, lambda or block, `len = 3` is a plain local: the builtin stays. `T?` takes `nil`:

```soli
def label(count: Int?) -> String
  return "none" if count.nil?

  "#{count} item(s)"
end
label(nil)           # "none" — accepted by the checker and both engines
```

Unions: `def show(id: Int | String)`, `-> String | nil` (`| nil` = `?`),
`(Int | String)[]`. A value that fits no member is refused; a union value
only goes where every member fits; reading one gives `Any` (no narrowing).
Between a block's pipes the `|` closes them — write `|x: (Int | String)|`.
Both engines check union return types.

A function declared `-> Float` (or `-> Float?`, `-> Float | String`) returns an
Int as that number as a Float, return types checked or not (after 3.3.4):
`def total -> Float` ending on `[].sum` returns `0.0`. Up to 3.3.4 it raised
"expected to return Float, got int" — `.sum.to_f` is no longer needed.

Generics: `class Box<T>` (brackets against the name; `class B<A` is still
inheritance), `def first<T>(xs: T[]) -> T`, `def map<U>(f: (T) -> U) ->
Box<U>`, annotations `Box<Int>`, `Hash<String, Int>`, `Array<Int>`. Erased at
run time; `soli check` infers `Box.new(41)` as `Box<Int>` and `first(["a"])`
as `String`, and checks what follows.

Every statement of a body is checked even after an error, so `soli check`
lists all of a file's errors. Skip the checker with `--no-type-check`.

`Klass.new(…)` is an instance of `Klass`: a member the class does not have is
an error (`Cannot access member 'totl' on type 'Pricing' (did you mean
'total'?)`). An `@x = …` in a method or the constructor makes `x` a field,
declared or not. Every `def` is checked for arity (defaults counted). In an
application, `soli check` knows the other auto-loaded files by their
declarations — a sibling's `def` arity, a sibling class's members, a parent
in another file — except `Model` fields, classes under `< Controller`, and a
name two files declare.

Levels: `# soli: off|loose|standard|strict` among a file's top comment lines
(scripts honour it; `off` = unchecked), else `soli check --level`, else
`[check] level` in `soli.toml`. `loose` reports only undefined names/types,
unknown members, non-callables and wrong arity; `strict` also requires every
parameter and return type (`E0404`; `&block` and constructors' return exempt,
a def returning nothing writes `-> Void`).

For known functions and methods, use the declared parameter names. Named
arguments can skip defaults and have the same type checks as positional ones.
Unknown labels and missing required named arguments report `E0405`. Strict
mode also rejects duplicate bindings. Explicit array and hash types constrain
mutations through direct aliases, including hash keys and values. Untyped
literals remain dynamic. Use positional array arguments. `push` takes one value and `insert` takes an index and one or more values. Declared element types also apply to `<<`, `+`, `+=` and spreads in typed array literals. `soli fmt` preserves explicit `: Any` annotations.

In strict mode guard nullable receivers before use (`E0406`), for example
with `return "" if s.nil?`. Both branches of a final `if` or `unless` must
satisfy the declared return type. Short-circuit guards such as `s != nil && s.upcase == "A"` protect the right operand. Reassignment invalidates guards. A nullable call result or `s&.upcase` still needs a fallback for a non-nullable return.

In strict mode, `!s.nil? && s.upcase == "A"` protects the call just like
`s != nil && s.upcase == "A"`. The right side of `!s.nil? || ...` can run
when `s` is nil.

A variable assigned in an `if`, `case`, loop or `try` may be read after it
(nil when the branch did not run). Through 3.11.4 `soli check` refused it though
the program ran: assign it before the block there. A `let`, a `for` or `catch`
variable and what a block creates stay inside.

`soli check` also reads the views' code (`--no-views` skips): a misspelt
helper, a wrong argument count or an unknown member of a known class is
reported; `@x` and bare names a partial is passed are not. An undefined
`*_path`/`*_url` in an application is a route helper, never an error.

## Numbers

```soli
10 / 3          # 3   — Int / Int is integer division
10 % 3          # 1
9223372036854775807 + 1   # raises "integer overflow: 9223372036854775807 + 1 does not fit in an Int (range …)"
                          # += -= ++ -- raise the same way and leave the variable unchanged; they never wrap
7 / 2.0         # 3.5
7.to_f / 2      # 3.5
(-5).abs        # 5   — note: -3.abs parses as -(3.abs) = -3
16.sqrt         # 4   (floats with no fraction print without ".0")
2.pow(10)       # 1024
3.5.round       # 4
3.14159.round(2) # 3.14, extra precision preserves tiny Floats
"abcdef".truncate(2) # ".." (suffix included)
"aaa".gsub("a", "b", 2) # "bba" (same limit on replace_all)
5.round         # 5 — Int answers round/floor/ceil/truncate too
1250.round(-2)  # 1300
10.5.floor      # 10
10.2.ceil       # 11
5.between?(1, 10)  # true
0.zero?            # true — `User.count.zero?` reads better than `== 0`
5.positive?        # true; (-3).negative? true; 0 is neither
4.even?            # true; 7.odd? true (Int only — a Float has zero?/positive?/negative?)
7.clamp(1, 5)   # 5
1_000_000       # underscores allowed
int("42")       # 42
float("3.5")    # 3.5
str(5)          # "5"
```

There is no `Math` namespace, no `sqrt()`/`abs()`/`max()` globals, no
`format`/`sprintf`; `"..." % [...]` is not supported. Random: `Crypto.random_hex(n)`.

## Strings

```soli
greeting = "Hello #{name}!"          # only interpolation form; works in '...' too
"Value: " + 42                       # "Value: 42" (auto-converts)
"Name: #{person["name"]}"            # quotes inside #{} are fine
r"C:\Users\name"                     # raw, single line
q = """
  raw, multi-line: \n stays literal, "quotes" fine
"""
"a\tb\n\u00e9\u{1F600}"              # escapes: \n \t \r \\ \" \' \0 \e \u
buf = ""
buf << "ab"                          # append (plain variables only)
buf += "c"
```

Not valid: `\(name)` (lexer error), `@"..."` (parse error), `[[ … ]]` strings
(that is a nested array now; `soli fmt --migrate-raw-strings` rewrites old
code), `${}`. A string with its own `#{}` nested inside an interpolation
(`"outer #{"#{a}.#{b}"}"`) lexes since 2.35.0; up to 2.34.0
it failed with "Unterminated string" — build the inner string in a variable
there.

`length`, `len`, `size`, `index_of` and the padding widths count
**characters** (`"é".length` is 1, `"😀".length` is 1); `bytesize` counts
UTF-8 bytes. Up to 2.41 `length` and `index_of` counted bytes. String methods:
see `stdlib-builtins.md`. `s[i]` indexes by **character** too: `"héllo"[1]` is
`"é"`, `"héllo"[-1]` is `"o"` (negative counts from the end, both engines).
Out of range raises `Index out of bounds: 5 (length 5)` (the length in
characters) instead of returning nil; write `s[i] rescue nil` for an "or nil"
read.

## Arrays

```soli
numbers = [1, 2, 3]
combined = [...a, ...b]     # spread; `a + b` and `a.concat(b)` also work
numbers[0]                  # 1
numbers[-1]                 # 3
%w[a b c]                   # ["a", "b", "c"]
[[1, 2], [3]]               # nested array (not a string)
```

Guard a missing index before lookup. For example, `levels[index ?? -1]`
chooses the last level when `index` is nil. For zero-based positions use
`return nil if index.nil? || index < 0 || index >= levels.length` first.

`[1, 2, 3] - [2]` is `[1, 3]`: array difference drops every element equal to
one on the right (on both engines since the post-2.29.3 VM fixes; the VM
raised "Cannot subtract array from array" before).

## Hashes

```soli
person = {"name": "Alice", "age": 30}
h = {name: "Al", age: 3}    # bare keys become string keys: h["name"]
person.name                 # dot access (preferred) — nil if missing
row = {"size": 2048, "key": "abc"}
row.size                    # 2048 — a key named like a method is the key
row.size()                  # 2    — parentheses always call the method
row.key("abc")              # "key"
{"a": 1}.size               # 1    — no such key: the method answers
person["name"]
person.email = "a@b"        # dot assignment adds a key
person["city"] = "Paris"
key = "region"
fields = {key => 9}         # {"key": 9} even though key holds "region"
fields = {}
fields[key] = 9             # {"region": 9}
```

Iterate with `h.each do |key, value| … end` or `for key in h.keys`.
**`for k, v in h` binds k = key and v = an index (0, 1, …)** — silently wrong.

## Control flow

```soli
if n < 0
  "neg"
elsif n == 0
  "zero"
else
  "pos"
end

print("adult") if age >= 18
print("minor") unless age >= 18
label = x > 2 ? "big" : "small"

while i < 3
  i += 1
end

for i in 0...3              # 0, 1, 2  (`0..3` is 0, 1, 2, 3 since 3.0)
  next if i == 1
  break if i == 2
end
for item, i in ["a", "b"]   # value, index
end
for i in range(0, 3)        # 0, 1, 2
end
5.times { |i| print(i) }
xs.each do |x|
  # return here exits this invocation of the block. Use for … in to return from a method.
  next if x.nil?            # in a block: skip this element, go on to the next
                            # (2.36.0–2.36.2 under `soli serve`: ended the whole loop — upgrade)
  break if x == :stop       # in a block: stop the iterator
end
xs.map { |x| next if x < 0; x * 2 }   # a skipped element is nil, not dropped
xs.map { |x| next 0 if x < 0; x * 2 } # `next v` gives v for that element (3.11.5+; a compile error before)
email = row["email"] || next          # 3.11.5+: next/break/return after ||, &&, ??, in ? : and match arms
[x * 2 for x in xs if x > 1]          # comprehension: this one drops the others
{x: x * 2 for x in xs}                # hash comprehension, x is the key (through 3.11.3 the key was the text "x")
3.times { print("hi") }     # a block may leave out the index
```

```soli
# case / when — since 3.3.1; a parse error up to 3.3.0: use `match`
label = case status
when "draft", "review" then "pending"   # several values: any of them
when 1..5 then "a range contains it"    # `...` leaves the end out
when Animal, Int then "a class: is_a"   # built-in types too: Int, Float, String, Array, Hash
else "other"                            # no match, no else: nil
end
case                                    # no subject: the first true `when`
when n < 0 then "neg"
else "pos"
end
```

`case` is a value like `if`; to destructure or bind names, use `match`. No
`if … then … else … end` as an expression on one line (use `c ? a : b`), no
`loop do`.

## Functions

```soli
def add(a: Int, b: Int) -> Int
  a + b
end

def greet(name)
  "Hi #{name}"
end
greet "Bob"                  # parens optional on calls with args (prefer them)

def kw(a, b: Int = 2)
  a + b
end
kw(1)                        # 3
kw(1, b: 5)                  # 6
invoice.with_fee(fee: 10)    # labels work on method calls too, with the receiver as `this`:
                             # @helper(urgent: true), the bare private _helper(k: v),
                             # Klass.build(k: v), obj&.m(k: v) (a nil receiver gives nil)

def sum_all(numbers: Int[]) -> Int
  numbers.sum
end
sum_all([...xs, 3])          # no *splat params: pass an array
```

Guards: early `return`, then a blank line.

```soli
def status_label(code)
  return "ok" if code == 200
  return "moved" if code == 301

  "error"
end
```

### Lambdas and closures

```soli
double = fn(x) { x * 2 }
halve = |x| { x / 2 }
counter = 0
inc = fn() { counter = counter + 1 }
inc()
inc()                       # counter == 2

def make_adder(n)
  fn(x) { x + n }           # with braces. Through 3.7.5 write `return fn(x) …`:
end                         # the line was parsed as a named function declaration
```

An iterator's block may declare fewer parameters than the iterator passes and
gets only those (`xs.each_with_index { |x| … }`, `n.times { … }`,
`h.each { … }`). A one-parameter `reduce` callback gets the `[acc, x]` pair.
A direct call stays strict: `f = fn() { 1 }` then `f(5)` is "Wrong number of
arguments: expected 0, got 1".

A brace-less `fn(x) x * 2` / `|x| x * 2` on its own line swallows the next
statements (parse error at EOF). A line starting with `(` is its own
statement: `(a + b) * 2` is not a call on the previous line. But `def name`
(no parens) whose body starts with `(` → parse error; write `def name()`.

### Blocks

`{ |x| … }` and `do |x| … end` both work on any iterator, including `.map`
assigned to a variable:

```soli
v = [1, 2, 3].map do |x|
  x * 10
end
```

A block's last expression is its value — no `return`. So is a bare block's or a
`match` arm's: `x = { let a = 2; a * 3 }` is `6` (since 3.11.4; before, `2`, its
first variable).

`break` in a block stops the iterator that called it (`each`, `map`, `times`…),
which answers nil, as in Ruby; in a block passed to your own `def`, that `def`
returns nil.

Passed to your own `def`, a trailing block binds to its `&blk` parameter; with
none, to its last parameter when no argument filled it (`def with_cb(cb)` →
`with_cb() do |x| … end`), else it is ignored (`def k(x = 0, y = 0)` called as
`k(y: 1) do … end` is `[0, 1]`). Same on both engines.

## Classes

```soli
class Person
  name: String
  age: Int
  count: Int = 0            # field default

  new(name: String, age: Int)
    @name = name
    @age = age
  end

  def greet -> String
    "Hello, I'm #{@name}"
  end

  def adult?                # ? and ! suffixes allowed
    @age >= 18
  end

  static def build(name)
    Person.new(name, 20)
  end

  def self.kind             # also a class method
    "person"
  end

  private

  def _secret               # private: callable only on self
    42
  end
end

p1 = Person.new("Ann", 30)
p1.name                     # fields are public
p1.name = "Bo"
Person.build("Z")
Person.kind
```

- Instantiate with `Klass.new(...)`; with no args `Klass.new` and
  `Klass.new()` both build an instance (both engines; `soli check` types it).
- A declared field starts as its default — or `nil` without one — before the
  constructor runs, the parent's first (a subclass default wins); an
  array/hash default is copied per instance. `Klass.new({..})` /
  `Klass.new(k: v)` on a class without a constructor keeps the defaults of the
  fields it is not given. (Up to 2.29.3 the VM raised "Cannot access
  property" on an unassigned declared field.)
- A guard `return` ends a constructor early (`return if amount.nil?`); `new`
  still gives the instance. (Up to 2.29.3 the VM made such a `new` `nil`.)
- `static NAME: Int = 8080` declares a class field; read as `Klass.NAME`
  (`this.NAME` inside static methods). A field given a value needs no type
  (`static LIMIT = 3`, `count = 0`), and an upper-case `NAME = "k"` is a class
  constant like `const NAME = "k"` (since 2.36.0).
- Inherited `Model` instance methods resolve on the implicit self like your
  own: `save` (or `save()`) inside a model method calls `Model#save` — up to
  2.34.0 it raised "Undefined variable 'save'"; write `@save` there.
- `const MAX = 10` in a class body is a class constant (since 2.35.0): a
  bare `MAX` reads it in the class's instance and static
  methods, constructor and the blocks inside them, and in the class body's own
  calls (`validates("kind", {"inclusion": KINDS})`; 3.2.0 to 3.3.4 raised
  "Undefined variable" there — write the list out, or `Klass::KINDS` outside a module); outside it is `Klass.MAX` or
  `Klass::MAX`, and `@MAX` / `obj.MAX` still work. A parameter or local named
  `MAX` wins in its method. Up to 2.34.0 only `@MAX` worked: bare `MAX` was an
  undefined variable and `Klass.MAX` raised.
  A static field, a field default and a `scope` block read it too since 3.11.5
  (`static LIST = KINDS`; before, "Undefined variable"). A **subclass** does not
  read a parent's constant by its bare name: write `@MAX` or `Parent::MAX`.
- Declare a class at the top level or in a module: `soli check` does not know a
  class declared inside a `def`.
- Inheritance: `class B < A`; constructor `super(args)`; parent method
  `super.method_name()`. Calling `super()` inside a regular method does not
  call the parent method.
- `"#{obj}"`, `str(obj)`, `print`, `"…" + obj`, `join` and `<%= obj %>` use the
  class's own `to_s` since 3.0 (2.x printed the inspect form: call `obj.to_s`
  there). Inside an array or a hash an instance keeps the inspect form.
- Calling a `private` method from outside raises
  `private method 'x' called for an instance of Klass`.
- `@@class_vars` are not supported (use a static field).

### Interfaces and abstract classes

```soli
# 2.39.5 and earlier: brace form only, annotations repeated in the class
interface Drawable {
  def draw() -> String;
}

# since 2.40.0: the `end` form (braces still parse,
# `soli fmt` writes this one), parentheses optional
interface Drawable
  def draw -> String
end

class Circle implements Drawable
  def draw -> String
    "circle"
  end
end
```

- Up to 2.39.5, an implementation must repeat the signature's annotations
  (`def draw` for `-> String` is "does not match interface signature"); after
  2.39.5 an unannotated param/return matches, and a real mismatch names the
  parameter or return that differs.
- A param/field typed with an interface (`repo: Repository`): calling its
  methods (`repo.find(id)`) is a type error up to 2.39.5 ("Cannot access
  member 'find' on type 'Repository'") — leave it unannotated there. Fixed
  after 2.39.5, where a subclass of an implementer is accepted too.
- Runtime: up to 2.39.5 `x.is_a?("Drawable")` is false and an interface name
  is "Undefined variable" — use `x.respond_to?("draw")`. After 2.39.5
  `x.is_a?("Drawable")` is true (class or superclass implements it) and
  `Circle.implements?("Drawable")` exists. `is_a?` always takes a string.
- In an app, after 2.39.5 `soli serve` refuses to boot when a class lacks a
  method of its interface (`soli lint`: `smell/unimplemented-interface`);
  before, nothing checked it in an app.
- After 2.39.5 too: `interface Person extends Named` (a `Person` class is a
  `Named` for params, `is_a?`, `implements?`); `interface Repo<T>` bound by
  `implements Repo<String>` and read through `repo: Repo<String>`.
- Through 3.1.0 an interface has no value (`print(Named)` and
  `implements?(Named)` are "Undefined variable": pass the name as a string),
  `interface` inside a `module` is a parse error, a qualified name after
  `implements` or in a type (`-> Billing::Invoice`) is a parse error, and a
  `def f -> Named` returning an implementer RAISES at run time ("expected to
  return Named, got Person") — leave such returns unannotated there.
  Since 3.2.0 all four work. A module declares its ports
  (`module Billing` / `interface PaymentGateway … end`), named bare in any
  file of the module and `Billing::PaymentGateway` elsewhere; `is_a?` /
  `implements?` take the interface itself; `Billing::PaymentGateway.new`
  raises "cannot instantiate interface". Parameter types are still not
  checked at run time (only returns).
- Ports and adapters (since 3.2.0; before, wire the
  adapter by hand, e.g. a `static def gateway` that picks one). Bind each
  port in `config/adapters.sl`, override per environment in
  `config/adapters/<APP_ENV>.sl` (`test.sl`, `development.sl`; `edge.sl`
  on a Worker):
  `adapt(Billing::PaymentGateway) do Billing::StripeGateway.new(getenv("STRIPE_SECRET_KEY")) end`.
  The code asks `adapter(Billing::PaymentGateway)` (bare inside the
  module), never `StripeGateway.new`: the block runs once per worker and
  must return an implementer. Specs: `with_adapter(Port, Fake.new) do … end`
  (only in `soli test`; raises elsewhere). `soli serve` refuses to boot
  when an `adapter(X)` call has no `adapt(X)` for that environment — with
  no `APP_ENV`, only `config/adapters.sl` is read, so bind the real adapter
  there and fakes in `test.sl` / `development.sl`. No port for the
  database (no repository layer) or the clock (pass the time in).
- After 2.39.5, the checker holds overrides to the parent's signature
  (Liskov): `def area(x: String)` over a parent `area(x: Int)` is an error
  naming `A#area` — unannotated params match, framework parents
  (`Model`, `Controller`) are not judged. And a `def f -> Int` whose last
  line is a String is a static error (it always raised when called).
- Abstract classes (after 2.39.5 only):

```soli
abstract class Shape
  abstract def area -> Float      # no body

  def describe -> String
    "area #{@area}"
  end
end

class Square < Shape
  def area -> Float
    4.0
  end
end
```

  A base class whose method calls one the subclasses provide (declared by
  its interface) needs `abstract def` for it — otherwise "Cannot access
  member 'x' on type 'Base'" (after 2.40.0 the message says so).
  `Shape.new` raises "cannot instantiate abstract class Shape"; a concrete
  subclass missing an `abstract def` is a type error and refuses to boot an
  app; `abstract def` outside an `abstract class` is a parse error.
  `abstract` is not reserved (a variable may be called that). No default
  methods in interfaces — share code via an abstract class or a module.

### Mixins

```soli
module Greetable
  def greet
    "hi #{@name}"
  end
end

class P
  include Greetable
  name: String
  new(name: String)
    @name = name
  end
end
```

Concern hooks (`included do … end`, `class_methods do … end`) exist for models
(see models-orm.md) — unverified here.

### Enums

```soli
enum Color
  Red
  Green
end
c = Color::Red
```

### Structs: typed value objects (since 3.7.0; checked on 3.12.0)

A `struct` is a frozen value object with typed fields, meant for service
contracts (request bodies, API responses, messages between slices). It is not a
model: nothing is stored.

```soli
struct OrderLine
  quantity: Int
  tags: String[] = []                  # default → optional in from_json
end

struct CreateOrder
  customer_id: String
  amount: Float                        # Float also accepts an Int
  paid: Bool = false
  notes: String?                       # `?` = may be null or omitted
  primary: OrderLine                   # nested struct (a hash is converted)
  lines: Array<OrderLine>              # or OrderLine[]
  extras: Hash<String, OrderLine>?     # string-keyed map
  meta: Hash                           # bare Array / Hash = any JSON value
end

order = CreateOrder.from_json(request_body)   # validates, fills defaults
line = OrderLine.new(2)                        # positional, in field order
line = OrderLine.new(quantity: 2)              # named
line = OrderLine.new({"quantity": 2})          # a hash
bigger = line.with(quantity: 3)                # changed copy, re-validated
line == OrderLine.new(2)                       # true: compared by value
line.to_h()                                    # {quantity => 2, tags => []}
JSON.stringify(line)                           # {"quantity":2,"tags":[]}
line.class == OrderLine                        # true
OrderLine.schema()                             # OpenAPI 3.1 object schema
```

- Field types: `String`, `Bool`, `Int`, `Float`, another struct (also
  recursive through `?`: `child: TreeNode?`), `Array<T>` / `T[]`,
  `Hash<String, T>`, bare `Array` / `Hash`, and composites
  (`Hash<String, Array<OrderLine>>`, `Array<String?>`).
- **Limits** (3.11.0+), in a `struct` only, with literal values:

  ```soli
  struct Booking
    month: Int(1..12)
    seats: Int(min: 1) = 1
    share: Float(0...1)?                                # `?` comes last
    currency: String(one_of: ["EUR", "USD"]) = "EUR"
    reference: String(format: r"^[A-Z]{3}-\d+$")?
    tags: Array<String(min_length: 2)>(max_length: 5) = []
  end
  ```

  Numbers take a range, `min`, `max`, `one_of`; strings `min_length`,
  `max_length`, `one_of`, `format`; lists `min_length`, `max_length`. The error
  names the field (`Booking.month must be between 1 and 12`), and `schema()`
  carries the limits. A
  rule over two fields goes in a `ValueObject` `invariant`.
- `new`, `from_json` and `with` reject a missing, mistyped, unknown (`no field`)
  or `null` non-`?` field with an `InvariantViolation` (a `DomainError`, so a
  422 when uncaught in a request) naming the path:
  `"Shipment.lines[1].quantity must be Int"`; `e.details` holds
  `{class, invariant, field}`. `from_json` also refuses anything but a JSON
  object (`"[]"`); a text that is not JSON raises `MalformedJson`, a 400
  (3.11.0+; before, it threw plain strings for an unknown field or bad JSON: a
  500, and `catch DomainError` missed them). Read `e.message`, not `e`.
- Assigning a field raises a type error: `cannot set P.y: value objects are
  immutable — build a changed copy with with(y: …)`. Nested structs are frozen
  too (`shipment.primary.quantity = 0` raises).
- Collections are copied on input, on read and by `to_h()`: mutating the hash
  you passed in, or the array a field returned, does not change the struct.
- Validation stops at 32 levels of nesting (`nesting exceeds`) so a cyclic hash
  cannot overflow the stack.
- `schema()` gives `required` (fields without default or `?`),
  `additionalProperties: false`, `["string", "null"]` for `String?`, and
  `$ref: "#/components/schemas/OrderLine"` for nested structs; register each
  referenced struct under `components.schemas`.

What a struct does **not** do: no methods in the body (`def` is a parse
error — put behaviour in a module function or a class), no inheritance
(`struct S < Base` is a parse error), no two-field rule, no `from_hash` (pass
the hash to `new`), and a default does not convert: `y: Float = 0` stays the Int `0`
(`V.new.y.class` is `int`; write `0.0`).

In a web app put structs in `app/models/` so `@body` / `@response` can name
them (controllers-routing.md, "OpenAPI contracts from structs"), and freeze them
with `soli quality --baseline` (cli.md, "Project quality").

## Pattern matching

```soli
result = match value {
  42 => "the answer",
  "a" => "letter a",
  [first, ...rest] => "#{first} + #{rest.length} more",
  {name: n, age: a} => "#{n} is #{a}",
  n if n > 0 => "positive: #{n}",
  _ => "wildcard"
}
```

Arms are tried in order. A guarded binding (`n if n > 0`) binds anything, so
if it comes before the array/hash arms, an array input reaches `n > 0` and
raises `Cannot compare array and int`. Put structural patterns first.

Under the static checker (`soli script.sl`), matching a value whose type is
known (e.g. `value = [1, 2]` literal) against a hash pattern is a type error
(`expected Hash, found Int[]`); values from parameters/params are untyped and
fine.

## Errors

```soli
try
  risky()
catch e
  print("Error: #{e}")
finally
  cleanup()
end

throw "Division by zero"                   # any value can be thrown
throw {"code": 404, "message": "nope"}     # caught intact: e["code"]
data = fetch() rescue nil                  # postfix rescue
```

There is no `raise` function (`Undefined variable 'raise'`).

A `try` is worth the value of the branch that ran (try body or the catch
clause that took the error; `finally` adds none), since 2.35.0: a method may end in `try … catch … end`, and `port = try … catch e
8080 end` parses. Since 3.7.2 an explicit `return` inside an assigned `try` or
`catch` leaves the **enclosing function** (after `finally`/`defer` cleanup):
`x = try … catch e return "early" end` returns `"early"` from the method.
From 2.35.0 to 3.7.1 it left only the `try` and assigned the value. A `next` or
`break` there acts on the loop since 3.11.5. To assign a fallback and continue,
make it the catch's last expression, without `return`. Up to 2.34.0 a tail `try` returned nil and
`x = try` was a parse error; use postfix `rescue` there.

`x = if c … elsif … else … end` (and `unless`) is a value the same way
(nil when no branch ran), since 2.36.0; before, only `match`
and the ternary `c ? a : b` were. `return`, `next` and `break` inside one leave
the method or the loop since 3.11.5; before, `x = if … return 0 … end` gave `0`
to `x` and went on.

A postfix `if`/`unless` ends with its line. Through 3.11.4 a next line starting
with `-` joined the condition (`print(n) if n < 10`, then `-1`).

An unknown name gets a suggestion when a known one is close (since
2.34.0): `Undefined variable 'countr' (did you mean 'counter'?) at 8:9`,
`Cannot access property 'upcse' on String (did you mean 'upcase'?)`. It also
applies to methods and fields of instances and classes, named arguments,
`soli check` and the `smell/undefined-local` lint rule. The `(did you mean …)`
suffix goes before `at L:C`, so `assert_raises("Undefined variable 'x'")`
fragments still match. Nearer names win a tie (a local before a global), on
both engines (since 2.36.0; before, `--vm` gave a misspelt local nothing).
Errors also carry a stable code (`E0301` undefined variable, `E0304` unknown
member, `E0403` wrong arity, `E0501` division by zero, `E07xx` imports),
shown in the CLI's code frame, not in the message `catch` sees; `soli explain
<code>` describes it.

Typed catch matches class instances (and subclasses), tried in order:

```soli
class InsufficientFunds < DomainError
end

try
  throw InsufficientFunds.new("balance too low", {"needed": 30})
catch DomainError e
  e.message          # "balance too low"
  e.details["needed"] # 30
  e.to_s             # "InsufficientFunds: balance too low"
end
```

A class of a module is caught as `catch Billing::Refused e`, or `catch Refused e`
inside `module Billing` (since 3.9.2).

Errors raised by Soli itself (index out of bounds, failed `find`, a missing
method) arrive in `catch` as **strings** (`e.class == "string"`), so typed
catches don't match them. Built-in classes: `Error` (with `ValueError`,
`TypeError`, `KeyError`, `IndexError`, `RuntimeError`), `DomainError`.
Uncaught `DomainError` in a request → 422 (verified).
With OpenTelemetry on, any other uncaught error in a request marks the trace's
root span ERROR with an `exception` event (since 2.32.0):
`exception.type` is the thrown instance's class (`PaymentError`), `Error` for
a thrown string or hash, a descriptive name (`TypeError`, `NameError`, …) for
Soli's own errors. Throw an `Error` subclass to get its own group in Datadog
Error Tracking. A `find` miss's 404, `forbidden()`, `halt` and `DomainError`
are not exceptions.

## Modules and imports

```soli
# math.sl
export def add(a, b)
  a + b
end

def _helper            # private to the module, still reachable by add_one
  1
end

export def add_one(a)
  a + _helper()
end

# main.sl
import "./math.sl"
import { add as plus } from "./math.sl"
add(1, 2)
plus(2, 2)
```

All modules share one global namespace: a same-named top-level `def` elsewhere
replaces yours. Inside an app, models/controllers/helpers are auto-loaded —
don't import them.

## Fast code: typed functions, `@zeus`, `Floats`

**Try a typed function first.** A top-level `def`, a `static def` or a method of
a plain class (no superclass, no `include`) is compiled to machine code when it
is loaded if every parameter and the return value are annotated `Int`, `Float`,
`Bool` or an array of one, and the body only computes, branches, loops and reads
or writes such arrays. Nothing to turn on. In scripts since 2.11.1, methods and
arrays since 3.11.4, `static def` and `soli serve` since 3.11.6.

**Ask which functions are worth it (3.13.0+)**: `soli zeus suggest` reads the app
and lists two kinds: **types** (annotate it, Soli compiles it) and **zeus** (move the
loop to a block), each with its place and the signature to write. Under
`serve --dev`, `/__soli/zeus` and the `zeus_suggest` tool of `soli agent` add the
time of the last requests: use the app first, then ask. It reads code, so it can
propose a loop that hardly runs: measure before and after.

```soli
class Checksum
  static def adler(bytes: Int[]) -> Int
    low = 1
    high = 0
    for byte in bytes
      low = (low + byte) % 65521
      high = (high + low) % 65521
    end
    high * 65536 + low
  end
end
```

- Put the whole loop inside the typed function; each call from other code costs.
- One string, hash, `print`, array literal, `push`, `map`, `try`, default value or
  global in the body leaves the function on the VM: no error, just slower.
  `SOLI_NATIVE_LOG=1` says which functions were refused and why.
- Not compiled under `soli test`, in the REPL or with `--inspect`: time it with
  `soli script.sl` or `soli serve`.

**`@zeus{ … }` (3.12.0+)** for what that leaves out: text, bytes, structs,
arrays built inside. [Zeus](https://github.com/solisoft/zeus) is a compiled
language with Soli's syntax.

```soli
# app/services/text_tools.sl — a class for the whole app
TextTools = @zeus{
  def count_lines(text: String) -> Int
    lines = 0
    for b in text.bytes
      lines += 1 if b == 10
    end
    lines
  end
}
TextTools.count_lines("a\nb\n")   # 2
```

- Needs `clang` 16+ where it is compiled: scripts, `soli test` and `serve --dev`
  compile on the spot. Soli downloads the Zeus compiler itself since 3.13.0
  (`soli zeus install` gets it ahead, for an image or CI; `SOLI_ZEUS_DOWNLOAD=0`
  refuses); before, or on an Intel Mac, `zeus` must be on the `PATH`.
- **Production does not compile**: run
  `soli zeus build` on the server's system and processor family and deploy
  `native/zeus`, or the server refuses to start. `soli build` does it itself.
- Not in a view (put it in a service). `_name` functions are private to the block.
  `#{…}` puts no Soli value into a block: pass arguments.
- What crosses: Int, Float, Bool, String, arrays of numbers or Bools, `Byte[]`
  (a string or `Bytes` in, `Bytes` out). No hash, no instance.
- `Zeus.load("stats")` opens a library built apart (`native/libstats.so`). It runs
  native code: never build the name from a request.
- Linux and macOS only, tried so far on Linux x86-64.

**`Floats` (3.12.0+)**: `Floats.new(n)` (zeros) or `Floats.from_array(xs)`, given to
a `Float[]` parameter of a Zeus function without a copy. `[i]`, `[i] =`, `length`,
`fill`, `to_array` and `for x in f`; no `map` (`f.to_array.map { … }`), fixed
length. Loops written in Soli are not faster with it.

## Dependency files

Restore a malformed `soli.lock` from version control before changing
dependencies. `soli add`, `soli remove`, `soli install` and `soli update NAME`
stop on a lock file read or parse error. Each file is replaced separately.
Check both `soli.toml` and `soli.lock` if a subsequent save fails.

## Saving formatted files

`soli fmt` writes beside the target and replaces it on success. Keep the
parent directory writable. On Unix, use `soli fmt --stdin` for a file with
multiple hard links or when replacement would change its owner or group.

## Comments

`#` only. `//` still parses but `soli fmt` rewrites it and the docs standard is `#`.

### Nil comparison (since 3.4.0)

`soli fmt` preserves `h == nil` and `h != nil`. A hash can contain a
`nil?` key, so calling `h.nil?` can give a different result.
