# Soli troubleshooting

## Silent failures in Soli 3.7.3

The checks below used Soli 3.7.3 and SoliDB 3.8.2. For older projects check
the version notes below, especially the range change in 3.0.

| Symptom | First check |
|---|---|
| An action ends with a hash and sends an empty 200 | Check for a `status` key without `body` or a missing implicit view. Use [explicit rendering](controllers-routing.md#response-shapes) and assert on the body. |
| A form submission finds the wrong record or returns 404 | Read the path ID from `req["params"]["id"]`. In `params`, form fields override query values which override path values. |
| `models.sort_by("rank")` keeps the input order | String keys read hashes. Use `models.sort_by { \|row\| row.rank }` or `Item.order("rank").all`. |
| `where` misses a nested array match | Inspect [`.to_query`](models-orm.md#querying). `@k IN doc.list[*].field` worked here. `ANY … SATISFIES` acquired invalid `doc.` prefixes. |
| A purge returns `[]` | Check `deleted` or `RETURN OLD._key`. `REMOVE` with `ignoreErrors` deleted matching rows here and hid a missing key. |
| `return` inside `each do … end` leaves the method running | It exits the block only. Use `for x in xs` with `return` for a method exit (lint `smell/return-in-block`). |
| A missing index selects the last level | `levels[index ?? -1]` reads `levels[-1]`. Check for nil and invalid bounds first. |
| `{key => value}` always creates `"key"` | For a variable key, initialize `h = {}` then assign `h[key] = value`. |
| `substring(3, 5)` yields two characters | The end index is exclusive. For a count use `substring(start, start + count)`. |
| A loop runs once too often | In Soli 3 `0..n` includes `n`. Use `0...n` for `n` iterations (lint `smell/range-end`). |
| A raw database query passes alone and fails in parallel | Supply `db_name()` to `Solidb` for the [worker database](testing.md#isolation-in-request-specs). |
| Creating a second fixture changes the first | Check for reassignment of an outer variable. Use `let` for a helper-local binding and compare record keys. |
| A job has already left `pending` | For enqueue checks, isolate the test queue and set `SOLI_JOB_WORKERS=0` in `.env.test`. Use `perform_now` for handler tests. |
| `Mailer.deliveries()` is empty after an HTTP request | The test server has a separate buffer. [Test delivery on the same thread](testing.md#isolation-in-request-specs). |

## Ruby / JS habits that fail

| You'd write | Soli | What happens otherwise |
|---|---|---|
| `raise "x"` / `raise("x")` | `throw "x"` | `Undefined variable 'raise'` |
| `10 / 3 # => 3.33` | `10.to_f / 3` | Int / Int is integer division (`3`) |
| `xs.reduce(0) { \|a, x\| a + x }` | `xs.reduce(fn(acc, x) acc + x, 0)` | "reduce expects a function argument" |
| `xs.reduce(fn(acc) …, 0)` expecting `acc` | `fn(acc, x)` | a one-parameter reduce callback gets the `[acc, x]` pair |
| `rows.group_by { \|r\| r.k }` | `rows.group_by("k")` | group_by/sum_by/max_by/min_by take a field name string |
| `for k, v in hash` | `hash.each do \|k, v\| … end` | `v` is an index (0, 1, …), silently |
| `hash.map { \|k, v\| v * 2 }` on Soli ≤ 3.11.3 | `hash.values.map { \|v\| v * 2 }` | `{}`: results that were not `[k, v]` pairs were dropped. Since 3.11.4 it gives an array, as in Ruby; a block that gives pairs builds a hash |
| `h["a"]["b"] ?? d` | `h.dig("a", "b") ?? d` or `h["a"]&.b` | raises `Cannot access property 'get' on null` |
| `h.has_key?("a")` / `key?` | `h.has_key("a")` | no such method |
| `s.upper` / `s.lower` | `s.upcase` / `s.downcase` | static type error, or `Cannot access property 'upper' on String` at runtime |
| `s[1..3]` / `s.slice(0, 3)` | `s.substring(0, 3)` | type error |
| `"%.2f" % x`, `format(...)` | `x.round(2)` / `I18n.format_number` | not supported |
| `case x when …` on Soli ≤ 3.3.0 | `match x { … }`, or an `if`/`elsif` chain (`case`/`when` parses since 3.3.1) | parse error |
| `loop do … end` | `while true … end` | parse error |
| `"\(name)"`, `"${name}"` | `"#{name}"` | lexer error / literal text |
| `@"raw"`, `[[raw]]` | `"""raw"""`, `r"raw"` | parse error / nested array |
| `def *args` | pass an array | parse error |
| `super()` in a normal method | `super.method_name()` | `super()` does not call the parent method |
| `interface X … end` (2.39.5 and earlier) | `interface X { def m() -> T; }` | parse error — accepted after 2.39.5 |
| `(-3).abs` written `-3.abs` | `(-3).abs` | `-3.abs` is `-(3.abs)` = -3 |

## Soli-specific traps

| Trap | Do this |
|---|---|
| In an `if`/`unless`/`elsif`/`while`/`for`/`match` head a `{` with no `\|` after it is the statement's brace body, so `if xs.map { 5 }.length > 0` is a parse error (a `{ \|x\| … }` block works there since card #657) | give the block a parameter: `{ \|x\| … }` |
| A zero-arg method that is not auto-called prints `<method array.tally>` | add `()`: `xs.tally()` |
| Brace-less `fn(x) x * 2` / `\|x\| x * 2` on its own line swallows the next statements | always `fn(x) { x * 2 }` |
| Last line of a method starting with `fn(` is read as a named declaration (parse error), through 3.7.5 | `return fn(x) { … }`; later versions take it bare, with braces |
| `def name` without parens whose first body line starts with `(` | `def name()` |
| Pattern arm `n if n > 0` before `[a, ...rest]` raises on array input | structural arms first |
| `"#{"a #{x}"}"` (interpolation inside a string inside interpolation) | build the inner string first |
| Assigning an outer variable's name inside a block mutates the outer one | rename, or `let` |
| In a `def` (or a block inside it), a bare assignment rebinds a top-level variable only if it was bound before the `def` was defined; one bound later — further down, in another file, by a spec run earlier — leaves the `def`'s locals alone (since 2.45.1). Before, the tree-walker (`soli test`, `--dev`) let any top-level binding win: two methods assigning `current` shared it once some code had left a top-level `current` (a spec passing alone, failing in the suite) | keep state across calls in a field, a static field or `Cache`; don't rely on a method rebinding a top-level variable |
| A local named after a builtin (`options = …`, `stream = …` in a method, lambda or block) is a plain local on both engines — the builtin is fine outside the body — but calling `options(…)` in that same scope reaches the local; `soli lint` flags it as `smell/shadowed-builtin`. At the file's top level the assignment rebinds the builtin for the whole program, and `soli check` refuses it ("assigns a String to the builtin page_url()") | rename the local (`route_options`, `items`), or `let options = …` to shadow on purpose |
| A local named after a `def` of the same file (`helper = 5` inside another def or a method): both engines rebind the global function, so a later `helper()` is "Cannot call non-function value"; `soli check` refuses it ("assigns a Int to the function helper() this file defines") | rename the local, or `let helper = …` to shadow |
| Since 3.0 only `nil` and `false` are falsy: `if xs.length`, `if name`, `unless count` no longer fail on `0` or `""` (2.x made `0`, `""`, `[]`, `{}` falsy) | `xs.any?`, `name.present?`, `count > 0`; `x.blank? ? d : x` for a blank default |
| `HTTP.get` / `get_json` raise on non-2xx | `HTTP.request(...)["status"]` to branch |
| `params.keys` / `body.length` on a hash you did not build (params, JSON) | `params.keys()` / `body.length()`, or brackets — a bare read answers a key of that name first |
| `super.m()` inside a block of a method (`xs.map { … super.m(x) … }`) raises `'super' outside of class` | call super before the block (`doubled = super.m(x)`) and use the local in the block |
| An enum rebuilt from storage (`enum_field` read, `Status.parse`) is a new instance: `==`/`!=` compare it by value, but `[Status.Paid].includes?(stored)` is false (`includes?`, `index_of`, `uniq`, array/hash `==` compare enum elements by identity) | `xs.any? { \|s\| s == stored }` |
| Closures made in an `each`/`map` block over its parameter, called later: all the last element under `--dev` and `soli test` through 3.1 (one per element since 3.2) | build them through a function, or keep the block's result instead |
| A subclass reads a constant of its parent by its bare name (`MAX`): "Undefined variable" | `@MAX` or `Parent::MAX` |
| `total = 0` inside a function of a file that has a top-level `total` above it: the global changes, and a typed function stays off machine code | rename the local, or `let total = 0` |
| `x = try … catch e return fallback end` in a method: since 3.7.2 the `return` leaves the **method** (it only left the `try` from 2.35.0 to 3.7.1) | to assign a fallback and go on, end the catch with the value, no `return` |
| Struct: `def` in the body, `struct S < Base`, `S.from_hash(h)`: refused | methods in a module/class; no inheritance; `S.new(h)` takes a hash |
| Struct `y: Float = 0` keeps the Int `0` (defaults are not converted) | write `0.0` |
| Struct field assignment (`order.paid = true`) raises "value objects are immutable" | `order.with(paid: true)` |
| Adding an optional field to an existing struct fails `soli quality` and `soli openapi --check` | intended: review, rerun `soli quality --baseline`, commit `soli-contracts.json` / the new OpenAPI snapshot |

## Framework traps

| Trap | Do this |
|---|---|
| `soli generate migration x` doesn't exist | `soli db:migrate generate x` |
| A LiveView template raises `Undefined variable 'x'` for a state key the state lacks (a view would read nil) — the first render runs on `connect`'s state, often `{}` (seen on 3.1.0) | have the handler give every key the template reads a value: `{"handle": nil, "items": []}.merge(event_data["state"] ?? {})` |
| A LiveView handler cannot tell which record its mount is about: `connect` had empty `params` up to 3.3.0, so pages shipped a `SoliLiveView.hooks` hook doing `pushEvent("mount", …)` | since 3.3.1: put it in the mount URL, `data-liveview-url="/live/socket/stock?handle=x"`, and read `event_data["params"]["handle"]` on `connect`; in a room, `params["room"]` is the accepted room: check it matches before trusting the handle |
| `Model.find(id)` raises → 404 | never nil-check after it; `find_by`/`first_by` for nil |
| `before_*` callback whose value is `false` aborts the save (`@flag \|\|= false` as last line!) | end callbacks with `true` |
| `record.update(attrs)` skips callbacks | assign fields, then `record.save` |
| `_errors` is `nil` after a good `create`, `save`, `update` or `valid?` (3.0; 2.x left `[]` after `save`/`update`, falsy there, truthy now) | `if record._errors` works on 3.0; `record.errors.empty?` on any version |
| `.exists`, `.pluck`, `.sum(...)` return a QueryBuilder (always truthy) | `.exists.first`, `.pluck("f").all`, `.sum("f").first` |
| A misspelled validation option (`"presense"`) stops the app/test server from booting | read the boot error |
| `resources("posts")` routes DELETE to `destroy`; scaffold writes `delete` | keep action names in sync with `soli routes` |
| `record.destroy` (a Rails habit) | a model has no `destroy`: it **raises** (after 2.40.0; it used to return nil and leave the row). Write `record.delete` |
| `record.save` / `update` on a row deleted meanwhile | writes nothing and answers `false` (after 2.40.0, every adapter; the SQL adapters used to re-insert the row). `touch` raises; `Model.update(id, …)` returns the `"Error: … not found"` string. Create-if-missing is `Model.upsert(key, data)` |
| `redirect("https://…")` raises (500) | local paths only (`redirect_external` per docs) |
| `halt` / `forbidden()` / `find` miss inside `rescue`/`try` get swallowed | keep them outside |
| `<%= h(x) %>` escapes twice (`<%= attr(x) %>` too through 3.5.0) | plain `<%= x %>` |
| `<% for k, v in hash %>` in a view: `k` is the pair, `v` an index | `<% hash.each do \|k, v\| %>` (3.11.4+; before, it gave the pair and an index too: loop over `hash.keys`) |
| `<% xs.map do \|x\| %>…<% end %>`: a 500, only `.each`, `.each_with_index` and `.times` hold markup | prepare the list first, then `.each` |
| `<%= partial(...) %>` shows markup as text | `<%- partial(...) %>` |
| Model classes in `.slv` answered a 500 on older versions; they are read by name now (checked on 3.12.0) | still compute in the controller (house style) |
| Two files with the same top-level `def`/`class` → `soli serve` refuses to boot | put shared logic on a class |
| `soli test` without `.env.test` exits immediately — apps made by `soli new` up to 2.34.0 have none | create it (SQLite works); later `soli new` writes one |
| Form POST from a browser without CSRF token → 403 (`SOLI_CSRF_TOKENS=require` in new apps) | `form_with` / `csrf_field()` |
| `post = …` in a spec replaces the `post()` helper | `post_record = …` |
| `set_request_cookie("locale", "fr")` then `set_request_cookie("locale", "en")` in one spec on soli 2.39.1–2.40.1: the request carries both cookies and the server keeps the first, so the second value never arrives | soli 2.40.2+ replaces the cookie; on older, switch back through a real request that sets it |
| Records persist between tests in a worker | reset state in `before_each` |
| `@_private` controller fields are still readable as `@_private` in the view | don't rely on the underscore to hide data from templates |
| On soli 3.1.0 and earlier, an action, hook or middleware that prints, mails, calls an API or writes the cache, then raises: in production the request is re-run on the interpreter (unless it wrote to the database first), so the effect happens twice (later releases answer the error and run nothing twice). Since 2.29.4 a request that ran out of `SOLI_HANDLER_TIMEOUT_SECS` is not re-run: it answers 500 at the budget, and a `rescue` cannot keep it looping | raise before the side effect, or catch the error in the action (`try`/`rescue`) |
| A helper that reads `req`, `params`, `session`, `cookies` or `headers`, called from a custom `errors/404.html.slv` for a path no route matches: they are nil there (no request exists yet) | guard it: `return "guest" if req.nil?` |
| Through 3.7.5, production keeps rendered pages per worker (since 3.8.0 a view that reads the database, a file, `KV` or the time is rendered every time), keyed on the view, layout, locale and render data: a view that reads the database, a file or the time itself (`<%= DateTime.now.year %>`) shows its first value | compute it in the action and pass it as an `@field`; not cached at all: requests with a session, renders that set a cookie/session/flash or embed a CSRF token, data holding a record or other object |
| A helper in `app/helpers` calls a function only views have: `substring(...)`, `t(...)`, `l(...)`, `datetime_format(...)`, `public_path(...)`, `number_with_delimiter(...)`, `paginate(...)`, `component(...)`, `form_with`/`csrf_field`/`button_to`, a route helper (`posts_path()`) — "Cannot call non-function value", 500 | string methods (`text.substring(0, 3)`, `text.upcase`), or compute the value in the view and pass it in |
| In an app made by `soli new` up to 2.29.3, the starter `truncate_text(...)` (when it cuts) and `capitalize(...)` answer 500 | replace their bodies: `return text if len(text) <= length` then `text.substring(0, length - len(suffix)) + suffix`; `text.substring(0, 1).upcase + text.substring(1, len(text))` |
| `RateLimiter` or `rate_limiter_from_ip` with cookie, memory or disk sessions and two processes: each counts alone, a client gets the limit twice, and again after a restart | `SOLI_RATE_LIMIT_STORE=solidb` or `solikv` (3.11.6+); with `solidb`/`solikv` sessions it is shared already. Before 3.11.6, always per process |
| `if req["query"]` is always true (an empty hash, 3.9.2+; before, `req["query"]["page"]` raised on a URL without a query string) | `if req["query"].any?` |

## Changed from 3.8 to 3.12

Same major, no pin to change, but an app that worked around the old answer must
drop the workaround. Read `soli --version` first.

| Since | Before | Now |
|---|---|---|
| 3.8.0 | `h.fetch(k) { … }` returned the block | it calls it |
| 3.8.0 | `KV.set(k, v, "3600")` stored the key for ever | a ttl that is not a positive Int raises |
| 3.8.0 | `owner.posts.create(params)` wrote every key | `attr_accessible` applies |
| 3.8.0 | an applied migration could be edited | `db:migrate` stops until it is restored |
| 3.8.1 | `gsub`/`replace` could build any size | past 64 MiB they raise (`SOLI_MAX_STRING_ALLOC_BYTES`) |
| 3.9.0 | `JSON.parse` took a raw line break or tab inside a string | it raises: write `\n`, `\t` |
| 3.9.0 | `find_by_sql` gave nil for numbers, dates, JSON… on Postgres and MySQL | the values |
| 3.9.0 | a binary WebSocket message was dropped, or came as text | a `Bytes`: `message.to_string` |
| 3.9.2 | `req["query"]` was nil without a query string | `{}`, always a hash |
| 3.10.1 | `.order("id")` on a `table "…"` model sorted numbers as text | as numbers |
| 3.11.0 | `Struct.from_json` threw strings | `InvariantViolation` (422), `MalformedJson` (400): `e.message` |
| 3.11.0 | `find` gave a date column as text on a `table "…"` model | a `DateTime`, as lists did |
| 3.11.4 | `hash.map` dropped what was not a pair | an array |
| 3.11.4 | `{x: … for x in xs}` had one key, `"x"` | the value of `x` |
| 3.11.4 | a block used as a value gave its first variable | its last expression |
| 3.11.4 | `<% hash.each do \|a, b\| %>` gave the pair and an index | the key and the value |
| 3.11.5 | `return` in `x = if …` assigned the value and went on | it leaves the method |
| 3.11.5 | `next v`, `static LIST = KINDS`, `<%= case … end %>` were refused | accepted |
| 3.11.6 | migrations and seeds loaded models and services only | what the server loads |
| 3.11.6 | the last process to save a session won | both writes are kept, a sign-out holds |

## Changed in 3.0 (breaking; `www/docs/upgrading.md` in the soli repo has the how-to)

An app pinned to `soli_version = "=2.x"` keeps the 2.x behaviour: read the
pin before applying these.

| 2.x | 3.0 |
|---|---|
| `0`, `""`, `[]`, `{}` falsy | only `nil` and `false` falsy (`smell/always-true` in `soli lint`) |
| `a..b` excluded `b`, `...` did not parse | `a..b` includes `b`, `a...b` excludes it (`smell/range-end`); `range(a, b)` unchanged |
| `soli_version = "2.26.0"` a minimum 3.0 met | an earlier major is refused by `serve`, `test`, scripts, `db:migrate`, `jobs work`, `build`: declare `"3.0.0"` or pin `"=2.46.0"` |
| a missing translation went on to `en` | it stops at the default locale; `I18n.set_fallbacks({"fr": ["en"]})` for the old chain |
| an unknown option, an argument too many or a constructor argument with no constructor was ignored (`HTTP.get(url, {"timeuot": 5})`, `has_many "x", dependant: …`, `Model.delete_all({"stale": true})` deleted every row) | they raise, with the name the option resembles |
| `create` / `save` / `update` put a connection error in `_errors`; `Model.all` could answer an `"Error: …"` string | a database that fails raises; `_errors` keeps only what the database refused of the data |
| a session store that did not answer served the visitor as signed out | a request that uses its session is a 500 |
| `"#{obj}"` printed the inspect form | it uses the class's `to_s` |
| `g = fn() { 42 }; x = g` called `g` under `soli test` / `--dev` | it hands over the lambda; write `g()` |
| a `private static` field was readable outside its class | refused, on both engines |
| `Model.transaction()` answered a class | it answers the transaction's handle (`create`, `get`, `commit`, `rollback`) |
| SoliDB with one database per tenant and no tenant: a database literally named `…{tenant}…` | the query raises, as on SQL; `with_tenant` works in specs, on per-worker test databases |

## Doc drift (bundled docs vs the 2.36.3 binary)

The app's `CLAUDE.md`/`docs/` are mostly right, but these statements were
still wrong when tested on 2.36.3 (`soli new` output, SQLite):

- `docs/soli-language.md`: "`/` always returns a float" (`10 / 3` is `3`), and
  `.upper()` / `.snake_case()` examples (no such methods: `upcase`/`downcase`).
- `CLAUDE.md`: "run `soli generate` with no argument to see the list" — it
  prints the general help.
- `docs/models.md`: "has_many returns a plain array" (a QueryBuilder).
- On 3.0 `0`, `""` and `[]` are truthy and `_errors` is `nil` after any
  successful save: an app's notes written for 2.x about truthiness are out of
  date either way.
- `app/controllers/CLAUDE.md`, `app/views/CLAUDE.md`: "`@_internal` fields are
  not exposed to the view" — `<%= @_secret %>` renders.
- Apps whose docs predate 2.35/2.36 also say "Always use `h()`" (double
  escapes), "`[[` opens a raw string" (nested array), and
  show `raise(...)` (use `throw`).
