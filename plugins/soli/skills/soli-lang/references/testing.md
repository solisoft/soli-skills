# Testing

Specs are `tests/**/*_spec.sl`, run with `soli test`. The runner needs a
**`.env.test`** in the app root (it exits with ".env.test file not found"
otherwise). With SQLite:

```bash
# .env.test
SOLI_DB_ADAPTER=sqlite
DATABASE_URL=sqlite://db/test.sqlite3
```

It creates the test database (or empties the one a previous run kept),
applies the pending `db/migrations` — all of them the first time, only new
ones after — starts real test server(s), runs specs, and keeps the database
for the next run (`SOLI_TEST_DROP_DB=1` drops it instead;
`SOLI_TEST_FRESH_DB=1` rebuilds it at start-up). Models, helpers, middleware,
services, policies, mailers, jobs and subscribers are preloaded so specs call
them directly (mailers and subscribers since 2.33.0, #676 —
before it a service using a mailer raised "Undefined variable"). Since
2.35.0, controllers too: an EUI handler/view or a function-style
action is callable from a spec — except a controller file whose top-level
`def` is named like a spec-client function (`get`, `post`, `delete`…), which
is skipped so it cannot replace it.

**Rows outlive their spec file.** Within a run, each worker's database is
emptied at the start and the end, not between files: a spec sees every row the
files run before it on its worker left. A spec that asserts a page lists "only
X", or counts rows, can pass alone and fail in the suite, and a page that
renders every row (once per row of another list) grows with the suite — one
app's directory page reached 1.2 GB of HTML mid-suite, 47 KB alone. Create the
records a spec needs and scope assertions to them. After 2.45.1,
`SOLI_TEST_TRUNCATE_EACH_FILE=1` empties the worker's database after each file
(slower: one 447-file suite 117 s → 147 s), the summary prints the runner's
peak memory and the spec files that held 256 MB or more, and a response of
10 MB or more is listed under its file (`⚠ GET /owners answered 388.2 MB`).

## Isolation in request specs

Checked with `soli test --jobs 2` on Soli 3.7.3 and SoliDB 3.8.2.

- **Raw database client.** Prefer models or `db_query_raw`. For a raw client
  use `db = Solidb(getenv("SOLIDB_HOST"), db_name())` with the configured test
  host and authenticate as usual. In a parallel run `db_name()` returned
  `probe_w1_test` while `getenv("SOLIDB_DATABASE")` still returned `probe_test`.
  Compare the two when a spec passes alone but fails in the suite.
- **Fixture overwritten after a second setup call.** Check outer bindings.
  A helper assigning `customer = …` can overwrite a top-level `customer`
  declared before the helper. Use `let customer = …` inside the helper and
  return it. Keep separate locals in the test and compare the first record's
  key before and after the second call. If the binding is unchanged, inspect
  writes to the record and shared objects separately.
- **Jobs.** A test server with job classes can consume `perform_later` before
  the first assertion. To inspect the queue, set `SOLI_JOB_WORKERS=0` in
  `.env.test` before starting the suite, keep other consumers off the test
  database and check the specific job in `Job.list()`. To exercise the handler
  directly use `MyJob.perform_now(args)`. With workers running, assert the
  final effect with a bounded wait. A transient `pending` state can be missed.
- **Mail.** The test delivery buffer is thread-local. In a mailer spec set
  `Mailer.configure({"delivery_method": "test"})`, call `Mailer.clear_deliveries()`,
  deliver with `deliver_now()` and inspect `Mailer.deliveries()` on that thread.
  An HTTP request runs on the test server, which has its own buffer. Verify a
  shared observable effect or use a test mailbox for an end-to-end assertion.

## Running the suite

A fresh app (since 2.35.0) ships specs for what `soli new` wrote — home
controller, application helper, `authenticate` middleware, the `--eui` counter
— and scaffolds bring a passing controller spec: `soli test` starts at 100%.
`# coverage: off` in a file's leading comment block drops it from the report
(the EUI catalogue carries it). Without `--coverage-min`, a report below 80%
prints ❌ but exits 0.
Since 3.3.0, when the specs call the app, the report adds
`Route coverage: N% (hit/total routes reached by e2e specs)` and lists the
routes no request matched (all of them with `--show-uncovered`): the quickest
way to find the e2e specs an app still lacks.

```bash
soli test                              # all of tests/, coverage on (threshold 80%)
soli test tests/models/post_spec.sl    # one file (or a directory)
soli test --no-coverage                # fast loop
soli test --filter "json"              # describe+test name contains text
soli test --coverage-min 90.0 --show-uncovered
soli test --fail-fast --require-assertions --jobs 4
soli test --affected --explain         # 3.8.0+: the specs that reach the changed files, and why
soli ci --base main                    # 3.8.0+: fmt --check, lint, check, then the affected specs
soli ci --plan --base main             # what that would run, without running it
```

`soli ci` runs the specs in a temporary copy with a SoliDB of its own (`solidb` on
PATH, or `SOLI_TEST_SOLIDB`). Exit 1 = a check failed, 2 = it could not check
everything (no tests, pending ones, no database). When it cannot tell what a
change reaches, it runs the whole suite. Through 3.8.2 the selection missed specs
that call a service or a job directly: upgrade before trusting it.

A failing test is listed with its error text (unchanged, so specs matching
messages keep working) and, when the error points into the spec, a code frame
of the failing line with "did you mean" and the error code (since 2.36.0).

`print` / `println` / `puts` output from a spec is listed under that file's
row in the report, `│ `-prefixed, once the suite ends (since 2.43.1; before,
it was dropped).

A typed function runs on the VM here, never as machine code: do not measure speed
in a spec. A `@zeus{ … }` block is compiled (needs `clang` in CI, and `zeus` before 3.13.0); a
library opened by `Zeus.load` is not: build it first.

## DSL

```soli
post_record = nil            # shared state lives at the top level

describe("Post model") do
  before_each() do           # hooks need the ()
    Post.all.each do |p|     # records persist between tests in a worker: reset here
      p.delete
    end
    post_record = Post.create({"title": "Hello", "body": "x"})
  end

  test("is persisted") do
    assert_not_null(post_record._key)
  end

  test("refuses a missing title, and stores nothing") do
    bad = Post.create({"body": "x"})
    assert_eq(bad._errors[0]["field"], "title")
    assert_null(bad._key)
  end

  test("find raises on an unknown key") do
    message = assert_raises() do
      Post.find("no-such-key")
    end
    assert_contains(message, "no-such-key")
  end

  test("later") do
    pending("not yet")         # counted as pending, not failed
  end
end
```

Rules the runner enforces (from the docs; it reads declarations without
running `describe` bodies): a variable assigned in a `describe` body never
reaches its tests; `test` outside `describe`, non-literal names, two hooks of
the same kind in one `describe`, or `describe` inside an `if` fail the file.
Aliases: `context`, `it`, `specify`; hooks `after_each`, `before_all`,
`after_all`.

## Assertions (verified subset)

```soli
assert(cond)                     # must be the Bool true
assert_eq(actual, expected)      # "expected 200, got 404"
assert_ne(a, b)
assert_null(v) / assert_not_null(v)
assert_contains(string_or_array, item)
assert_hash_has_key(hash, key)
message = assert_raises("boom") do   # fragment optional; returns the message
  throw "boom here"
end
expect(1 + 1).to_equal(2)
expect("hello world").to_match("world")   # substring, not regex
expect([1, 2]).to_contain(2)
```

Also verified: `assert_not(false)`, `assert_gt(3, 2)`, `assert_lt(1, 2)`,
`assert_match("abc123", "\\d+")` (regex), `assert_json("{\"a\": 1}")`, and a
trailing message argument (`assert_eq(count, 3, "the cart size")`).
Documented: `assert_query_count(response, n)`, `assert_max_queries(response, n)`.

`assert_openapi_response(spec, "GET", "/customers/{id}", response)` (3.7.2+):
the status and JSON body of an E2E response against a saved OpenAPI document
(`spec = JSON.parse(File.read("current.json"))`); see controllers-routing.md.

## E2E controller specs

```soli
describe("PostsController") do
  before_each() do
    as_guest()
  end

  test("lists posts") do
    Post.create({"title": "First", "body": "x"})
    response = get("/posts")
    assert_eq(res_status(response), 200)
    assert_eq(view_path(), "posts/index.html")
    assert_hash_has_key(assigns(), "posts")
    assert_contains(res_body(response), "First")
    assert_no_n_plus_one(response)
  end

  test("creates and redirects") do
    response = post("/posts", {"title": "Hello", "body": "World"})
    assert_eq(res_status(response), 302)
    assert(res_redirect?(response))
    assert_eq(Post.where({"title": "Hello"}).count, 1)
  end

  test("refuses invalid data, writes nothing") do
    count_before = Post.count
    response = post("/posts", {"body": "World"})
    assert_eq(res_status(response), 422)
    assert_contains(res_body(response), "field-error")
    assert_eq(Post.count, count_before)
  end

  test("404 for an unknown id") do
    assert_eq(res_status(get("/posts/no-such-key")), 404)
  end

  test("JSON API") do
    set_header("Content-Type", "application/json")
    response = post("/api/posts", {"title": "Api", "body": "b"}.to_json)
    clear_headers()
    assert_eq(res_status(response), 201)
    assert_not_null(res_json(response)["key"])
  end

  test("header-gated route") do
    assert_eq(res_status(get("/admin")), 401)
    set_header("x-api-key", "k")
    assert_eq(res_status(get("/admin")), 200)
    clear_headers()
  end
end
```

Verified helpers: `get`, `post(path, hash_or_string)` (a hash body also
arrives as `req["json"]`), `put`, `delete`, `res_status`, `res_body`,
`res_json`, `res_header(r, "Location")`, `res_location`, `res_redirect?`,
`res_not_found?`, `assigns()`, `assign("posts")`, `view_path()`,
`render_template()`, `set_header`, `clear_headers`, `as_guest()`,
`response["query_count"]`.

- CSRF: the request helpers act as a same-origin browser (since 2.33.0, #676).
  `post`/`put`/`patch`/`delete` send `Origin: http://127.0.0.1:<port>`, and a
  form post (`Content-Type: application/x-www-form-urlencoded`/multipart)
  carries the session's token as `X-CSRF-Token`, so specs pass under
  `SOLI_CSRF_TOKENS=require` — no `SOLI_DISABLE_CSRF`. Test refusals by passing
  the header: `{"headers": {"Origin": "https://evil.test"}}` → 403, `"Origin":
  ""` sends none (→ 403 once a cookie is set), `"X-CSRF-Token": ""` on a form
  post → 403 under `require`. On 2.32.0 and older, every unsafe request after
  `login()` (or after any response that set a cookie) was 403 "missing both
  Origin and Referer on cookie-bearing request".
- Signing in (since 2.33.0, #676; verified against SoliDB + `soli generate
  auth`): `login(email, password)`; `as_user(user)` with an Int id, a String
  `_key` or the record (`_key`, then `id`); `as_user(user, {"role": "admin"})`;
  `with_session({"user_id": key})`. All write the test server's session, so
  the next request is signed in under any session driver. On 2.32.0 and older
  `as_user` took an Int only and only set a runner-side marker, and
  `with_session` did not reach the server under the in-memory driver.
- Assert the status of a `post("/login", …)`: a refused sign-in leaves the
  test a guest, and it surfaces later as a 500 from a layout's
  `current_user().email` on `nil`.
- `assigns()` serializes models like `render_json`: `_errors` is not in it.
  Check errors in the HTML (`field-error`) or in a model spec.
- **Don't name a local after a request helper** (`post`, `get`, `delete`…):
  `post = Post.create(...)` replaces `post()`, and the next `post("/posts", …)`
  fails with `Cannot call non-function value`. Use `post_record`.
- **Passkeys in a browser spec** (`soli test --browser`, verified with
  Chromium): `id = virtual_authenticator()` (opts `transport`,
  `user_verification`, `resident_key`) answers the page's
  `navigator.credentials` calls; `virtual_credentials(id)` lists what it holds
  (`credential_id` base64url, `rp_id`, `user_handle`, `sign_count`,
  `resident`); removed before each test. WebAuthn refuses an IP as RP ID:
  `visit(page_url().replace("127.0.0.1", "localhost"))`. The first sign-in
  reports `sign_count` 2 (registration counts), and Chrome refuses a
  discoverable credential on `"usb"` with `user_verification: false`.
- Documented but not verified here: `as_role`, `sign_in`,
  `set_request_cookie`, `requires_solidb()` /
  `requires_solikv()` in `before_each`, `--fail-on-n1`.

## Acceptance specs and reports (after 3.0.0)

```soli
feature("Inviting a member", ref: "PROJ-42") do      # = describe
  scenario("An admin invites a member by email") do   # = test
    step("Given an admin on the members page") do
      as_admin()
    end
    step("Then an invitation is waiting for her") do
      assert_eq(Invitation.count, 1)
    end
  end
end
```

- `step(sentence) do … end` runs the block, returns its value; a failure inside
  fails the test as usual; the console names the step first,
  `in step "<sentence>": <error>`. Works in
  any test; steps nest. No `given`/`when`/`then` functions: `when`, `then`,
  `and` are reserved words — put the words in the sentence.
- `ref:` (string literal or array of them) on any suite or test; a suite's refs
  cover its tests. `[test] ref_url = "https://…/{ref}"` makes them links.
- `soli test --reporter=html,markdown,junit,json [--report-dir=DIR]` writes
  `tmp/test-report/{index.html,report.md,junit.xml,report.json}`: every test,
  its steps (passed / failed / not reached), refs, a PNG of the browser at a
  failed step. Without `--reporter` nothing is written.
- A local or a `def` named `step` hides the function, as with any builtin.
- Edge cases, per `feature` (report only): deduced from what *passing*
  scenarios observed through the request helpers — 422/400 invalid input,
  401/403 or a redirect to a sign-in page not allowed, 404 not found,
  `assert_raises` raises, an `assert_eq` of two equal Ints after a refused
  request (not a status it received) what a refusal leaves; boundaries always
  "to check". `report.json` → `features[].edge_cases[]` `{case, state:
  covered|missing|to_check, by, clues, hint}`: write a scenario per `missing`.
  A browser spec's page visits are not observed. Plain `describe`: no matrix.
- `soli test --only "Feature › Scenario"` (repeatable): exactly that test, or
  every test of that suite; `--filter` is a substring ("Paying" runs "Paying
  twice" too).
- `/__soli/tests` (`soli serve --dev`, local only, 404 otherwise): features and
  scenarios of `tests/` read without running, last result (report.json or a
  replay), Replay = `soli test <file> --only …` on `.env.test` (the server's
  `.env` keys are dropped from the child), steps live; per feature an SVG
  diagram, the edge-case matrix and the Mermaid to copy. Replays write
  `tmp/test-report/runs/<id>/`. `SOLI_TEST_STEP_LOG=<file>` makes any run
  append its tests and steps as JSON lines.

## What a spec must prove

Test the refusals next to the success: invalid input (assert 422, which field,
and that nothing was written), a user who may not do it, an unknown id (404,
not 500), the error raised on purpose. Assert the outcome (record, count),
not only the status. Break the code once and watch the spec fail.

## Generated scaffold specs

`soli generate scaffold` writes `tests/controllers/<plural>_controller_spec.sl`,
Up to 2.34.0 it was a placeholder (posted a `name` field, requested
`/posts/1`; 4 of 12 tests failed). Since 2.35.0 it builds records from a
sample value per field and passes on a fresh app (checked on 2.36.3, SQLite:
100% coverage). Still add the refusals your real validations need.
