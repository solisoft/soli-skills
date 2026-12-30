# Controllers and routing (verified on soli 2.28.2 with a throwaway app; spot-checked on 2.36.3, changes up to 3.12.0 on 3.12.0)

## Routes — `config/routes.sl`

```soli
get("/", "home#index")
get("/health", "home#health")
get("/about", "pages#about", name: "about")   # → about_path() / about_url()
post("/api/posts", "posts#api_create")
resources("posts")

middleware("authenticate", -> {               # opt-in scoped middleware
  get("/admin", "home#admin")
  namespace("admin", -> {                     # admin/users#index, admin_users_path (unverified)
    resources("users")
  })
})
```

`resources("posts")` expands to (check with `soli routes`):

| Verb | Path | Action | Helper |
|---|---|---|---|
| GET | /posts | posts#index | `posts_path()` |
| POST | /posts | posts#create | |
| GET | /posts/new | posts#new | `new_post_path()` |
| GET | /posts/:id | posts#show | `post_path(post)` |
| PUT/PATCH | /posts/:id | posts#update | |
| POST | /posts/:id/update | posts#update | |
| DELETE | /posts/:id | posts#**destroy** | |
| POST | /posts/:id/delete | posts#destroy | |
| GET | /posts/:id/edit | posts#edit | `edit_post_path(post)` |

The delete action is **`destroy`** under `resources`. (`soli generate scaffold`
writes explicit routes and a `delete` action instead — keep them consistent.)
`post_path(record)` takes the record (uses `id`, else `_key`). Route helpers
are bare functions: call them with `()` (`posts_path()`).

## Controller anatomy

```soli
class PostsController < Controller
  static {                       # braces REQUIRED; `static … end` does not parse
    this.layout = "application"

    # hooks are wired by a startup scan of this exact syntax; restart after editing
    this.before_action(:show, :edit, :update, :destroy) = fn(req) {
      @post = Post.find(req["params"]["id"])    # a miss raises → 404
      req                                # return req to continue
    }
  }

  # GET /posts
  def index
    @posts = Post.order("title").all
    @title = "Posts"
  end

  # GET /posts/:id
  def show
    @title = @post.title
  end

  # GET /posts/new
  def new
    @post = Post.new
  end

  # POST /posts
  def create
    @post = Post.create(@_permit_params(params))
    return render("posts/new", {}, {"status": 422}) if @post._errors

    redirect(post_path(@post))
  end

  # GET /posts/:id/edit
  def edit
  end

  # PATCH /posts/:id
  def update
    @post.update(@_permit_params(params))
    return render("posts/edit", {}, {"status": 422}) if @post._errors

    redirect(post_path(@post))
  end

  # DELETE /posts/:id
  def destroy
    @post.delete
    redirect(posts_path())
  end

  private

  def _permit_params(params)
    permit(params, {"title": true, "body": true})
  end
end
```

- Actions may omit `(req)`; `req` and `params` are available as globals.
  `def index(req)` also works.
- Every public action gets a `# VERB /path` comment. Helpers start with `_`
  and sit under `private`.
- Models are auto-loaded: no `import` (lint: `style/redundant-model-import`).
- **`_errors` is nil after a successful `create`, `save` or `update`**: test
  `if @post._errors`. Never `@post._errors.length > 0`: a 500 on success since
  3.0. (On 2.x `save`/`update` left `[]`; `@post.errors.empty?` reads the same on
  every version.)

## Reading the request

| Read | Gives |
|---|---|
| `req["params"]["id"]` | path capture for `:id`, including in a `before_action` |
| `params["id"]` | merged input. A query value overrides the path value and a form field overrides both (3.7.3) |
| `req["query"]` / `req["form"]` | the separate query string and form fields. `req["query"]` is always a hash since 3.9.2 (nil without a query string before): test `.any?`; `req["form"]` is nil without a form |
| `raw_query()` | the query string as sent, for a signature made over it (3.11.0+); nil without one |
| `raw_body()` | the body as sent, in a `Bytes` (3.9.0+); `req["body"]` is text and spoils a binary body. nil for a multipart form |
| `req["json"]` | parsed JSON body (`?? {}` when absent) |
| `req["headers"]["x-api-key"]` | lowercase header names |
| `req["method"]`, `req["path"]` | |
| `cookies["theme"]` / `cookies.theme` | global, parsed request cookies |
| `find_uploaded_file(req, "photo")` | upload hash or nil — pass `req`, not `params` (unverified here) |

## Response shapes

| Return | Result |
|---|---|
| sets `@fields` and returns no explicit response | implicit render if `views/<controller>/<action>.html.slv` exists |
| `render("posts/new")` | another view, same `@fields` |
| `render("posts/new", {}, {"status": 422})` | with status |
| `render("feed", {}, {"headers": {"Cache-Control": "public, max-age=60"}})` | extra headers, replacing a default of the same name (any case); options are `layout`/`status`/`headers` only — another key, a CR/LF in a value or a non-token name raises (since 2.33.0; up to 2.32.0 `headers` was silently dropped) |
| `render("misc/bare", {"layout": false})` | no layout |
| `redirect(post_path(@post))` | 302; **local paths only** — a full URL raises (500) |
| `render_json(data)` / `render_json(data, 201)` | JSON, `Content-Type: application/json` |
| `render_text("OK")` | text/plain |
| `{"status": 200, "headers": {...}, "body": "..."}` | raw response (any hash with `"status"`) |
| `halt(403, "Forbidden here")` | raises → 403 text/plain, no `return` needed |
| `throw SomeDomainError.new("msg")` | 422 (class `< DomainError`) |
| `CreateOrder.from_json(req["body"])` refused | 422 for a wrong, missing or unknown field, 400 for a text that is not JSON (3.11.0+; a 500 before) |
| `Post.find(missing)` | 404 |

**Empty 200 after building a hash (3.7.3).** A last expression such as
`@info = {"status": "draft"}` returns the hash. The `status` key selects a raw
HTTP response even when it is a business field. Without `body` this can skip
an existing view and send an empty 200. A plain `{"x": "value"}` allowed
implicit rendering with a matching view and gave an empty 200 without one.
Finish with `render("posts/show")` for HTML or `render_json(@info)` for JSON.
In a request spec, check a marker in `res_body(response)` or a key in
`res_json(response)` in addition to the status.

`render("v", data)` never modifies `data`: `req`, `params`, `cookies` and the
`@fields` go into a copy, so a `const` of defaults is safe to pass.

Response cache (since 3.8.0): a page whose view reads the database, a file, `KV`
or the time is rendered every time. Before, production could keep its first
render. Image variants (`?w=…`) are sent
`Cache-Control: private`; `SOLI_ATTACHMENTS_PUBLIC_CACHE=1` lets a CDN keep them
when every attachment is public.

`halt`, `forbidden()` and a `find` miss are exceptions: a `rescue`/`try`
around them swallows them and the request carries on.

Content negotiation (verified):

```soli
# GET /misc/neg
def neg
  respond_to(req, {
    "html": fn() { render_text("html version") },
    "json": fn() { render_json({"v": "json"}) }
  })
end
```

## View data

Every `@field` reaches the view and the layout as `@field` and as bare
`field`. Don't pass a data hash to `render` for view data. Specs see them via
`assigns()`.

## JSON API example (verified)

```soli
# POST /api/posts
def api_create
  data = req["json"] ?? {}
  post_record = Post.create(permit(data, {"title": true, "body": true, "meta": {"tag": true}}))
  return render_json({"errors": post_record._errors}, 422) if post_record._errors

  render_json({"key": post_record._key}, 201)
end
```

`permit` drops unlisted keys, including unlisted keys inside nested hashes
(`{"meta": {"tag": true}}` keeps `meta.tag`, drops `meta.bad`). Describe nested
shapes fully: a container declared as `true` is dropped (per framework docs).

JSON requests are not CSRF-token-gated; browser form posts are (see
middleware-sessions-security.md).

## Grouping reads

```soli
# GET /
def index
  grouped(fn() {
    @posts = Post.all
    @total = Post.count
  })
  # read @posts / @total only AFTER the block
end
```

## Function-style controllers and other files

Top-level `def` actions in `app/controllers/*.sl` also work (per docs,
unverified here). Shared logic belongs on a base controller/model/service —
two files declaring the same top-level name make `soli serve` refuse to boot.
`app/helpers/*.sl` functions are visible in views only. Query in the controller,
not in the view.

## Feature slices (`app/features/`, since 3.2.0)

One folder per use case, files loaded by their name: `*_controller.sl` with the
controllers, `*_job.sl` with the jobs, a file calling `subscribe(…)` with the
subscribers, `*_spec.sl` never (run by `soli test`), the rest with the models.

```
app/features/billing/pay_invoice/
├── pay_invoice.sl              # module Billing / class PayInvoice — static def call(...)
├── pay_invoice_controller.sl   # module Billing / class PayInvoiceController < Controller
├── show.html.slv               # its views (since 3.2.2)
└── pay_invoice_spec.sl
```

- The controller's route key comes from its **class**, not its folder:
  `Billing::PayInvoiceController` → `"billing/pay_invoice#create"` in
  `config/routes.sl`. A `*_controller.sl` without a `…Controller` class stops the boot.
- Views (since 3.2.2): `billing/pay_invoice/show` is looked up in the
  folder of the controller keyed `billing/pay_invoice` (or
  `app/features/billing/pay_invoice/`) before `app/views/`; implicit views,
  `render("x")` and `partial("billing/pay_invoice/line")` (`_line.html.slv`) included.
  Layouts stay in `app/views/layouts/`. Through 3.2.1 a slice's views live in
  `app/views/billing/pay_invoice/`.
- `soli generate feature billing/pay_invoice` writes the use case, controller,
  spec and route (since 3.2.1).
- **`Action`** (since 3.2.2): one endpoint that declares its own route.

  ```soli
  module Billing
    class PayInvoice < Action
      post "/invoices/:id/pay"        # get / put / patch / delete, one line each

      # POST /invoices/:id/pay
      def call(req)
        render_json({"paid": params["id"]}, 201)
      end
    end
  end
  ```

  Keyed by its class (`billing/pay_invoice#call`), a full `Controller` (hooks,
  CSRF, `render`), helper `billing_pay_invoice_path(...)`. Do not also route it
  in `config/routes.sl`: the same verb + path declared twice stops the boot. A
  route line in a class that is not `< Action` is an error. An app class of
  its own named `Action` (a model, say) replaces the builtin: rename it before
  using `< Action` in a slice.
- **Keeping slices apart** (since 3.2.2): with `[slices]` in
  `soli.toml`, `soli lint` reports a slice naming a class another slice
  declares (`smell/slice-coupling`); shared code goes in the context
  (`app/features/billing/rules.sl`, `app/models`) or travels as an event.
  Exceptions: `"billing/refund" = ["billing/pay_invoice"]`. No table, no check.
- **Pure domain** (since 3.2.2): `smell/impure-domain` flags a
  `ValueObject` / `DomainEvent` / `DomainError` subclass or an `invariant`
  that reaches I/O (`db`, `@sdbql`, `Model.find/where/…`, `HTTP`, mail,
  `getenv`, `File`, `DateTime.now`, `uuid_v4`, `Crypto.random_*`, jobs,
  `broadcast`, `adapter`). Pass the value in, or go through a port. On by
  default (a warning).
- Site docs: `/docs/core-concepts/vertical-slices`,
  `/docs/core-concepts/ports-and-adapters` (app copies: `docs/vertical-slices.md`,
  `docs/ports-and-adapters.md`, after `soli update docs`).

## OpenAPI contracts from structs (since 3.7.2)

`soli serve . --dev` serves `/openapi` (built-in reference UI, without a CDN
since 3.7.5) and `/openapi.json`. An action is documented when the comment block
right above it has at least one `@tag` line (`@param`, `@query`, `@header`,
`@body`, `@response`); plain comments stay out of the spec.

Name a top-level struct from `app/models/` (language.md, "Structs") in `@body`
or `@response`; `Array<Customer>` or `Customer[]` for lists. The document then
carries only the referenced schemas (and their dependencies) under
`components.schemas`; a nullable struct becomes `anyOf`.

```soli
# app/models/customer.sl
struct Address
  # @description City of residence
  # @example "Lyon"
  city: String
end

struct Customer
  name: String
  address: Address?
  contacts: Array<Address> = []
end

# app/controllers/customers_controller.sl
class CustomersController < Controller
  # POST /customers
  # @body Customer
  # @response 201 Customer
  # @response 422 Validation failed
  def create
    customer = Customer.new(req["json"] ?? {})   # the tag documents; this validates
    render_json(customer.to_h(), 201)
  end
end
```

- `@description` / `@example` sit directly above a field; examples must be
  JSON. Protected model bundles keep field types but lose these comments.
- `@body` does not validate anything: build the struct in the action
  (`Customer.new(req["json"] ?? {})`, or `Customer.from_json(text)` on a raw
  JSON string). `InvariantViolation` is a `DomainError` subclass, so left
  uncaught in a request it becomes a 422; catch it to shape the error body.
- `soli lint .` (at the project root) reports an unknown contract name. Write
  multiword prose for a response description so it is not read as a type
  (`Validation failed`); standard status texts (`Created`) are fine.
- `soli quality --baseline` also records each action's documented contracts in
  `soli-contracts.json` (cli.md, "Project quality").

Snapshot, client and CI (dev server running):

```bash
curl -fsS localhost:5099/openapi.json > current.json
soli openapi --typescript current.json > client.ts   # exports Schemas + SoliClient
soli openapi --check baseline.json current.json      # non-zero on a breaking change
```

`SoliClient` methods are named after operation IDs
(`new SoliClient(baseUrl).get_customers_index()`), take
`{path, query, header, body}`, and throw the `Response` on non-2xx. `--check`
fails on removed operations or responses, changed operation IDs, parameters,
request/response shapes and **any** change to an existing component schema,
even an added optional field; new operations and doc-text edits pass.

In a request spec (testing.md):

```soli
spec = JSON.parse(File.read("current.json"))
assert_openapi_response(spec, "GET", "/customers", get("/customers"))   # path = OpenAPI template, e.g. /customers/{id}
```

It checks the status and the JSON body against the generated schema subset and
fails when that response has no JSON schema.
