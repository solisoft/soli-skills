# Views and forms (verified on soli 2.28.2; rechecked on 2.36.3, changes up to 3.12.0 on 3.12.0)

Templates are ERB-style `.html.slv` files in `app/views/<controller>/<action>.html.slv`.
Layout: `app/views/layouts/application.html.slv`, which outputs the page with
`<%= yield %>`.

## Tags

A quoted `%>` stays inside its string, including a string nested in interpolation.

| Tag | Behaviour |
|---|---|
| `<%= expr %>` | evaluate and HTML-escape |
| `<%- expr %>` | evaluate, output raw (framework-built HTML: partials, form builder, `csrf_field()`) |
| `<% stmt %>` | code, no output |
| `<%# comment %>` | dropped |
| `-%>` | swallows the following newline |

**Never wrap in `h()` inside `<%= %>`** — it escapes twice (`<%= h("<i>") %>` →
`&amp;lt;i&amp;gt;`). `soli lint` flags it (`idiom/redundant-template-escape`).
`<%= attr(x) %>` escapes once since 3.5.1, twice before; keep the whole
value inside the call. Plain `<%= x %>` is right on every version, in a quoted
attribute too. A stored result of `attr(x)`, or a concatenation, is escaped
again; `html_escape(x)` is `h(x)`.
Untrusted HTML through `<%-` must go through `sanitize_html(...)` first
(documented, not verified here).

## Data

Controller `@fields` are readable as `@title` or bare `title` (verified both).
Partials and layouts see them too. `@x ?? "fallback"` works for missing ones.

Views, layouts and helpers run on the VM, in production and under `--dev`, since
3.2.0 (before, small templates and the ones the VM refused ran on a second
interpreter).

A top-level `const PAGE_SIZE = 20` of a model or a service is read by its name in
a view, a component and a LiveView template since 3.11.5 (before, nil).

## Control flow

```erb
<% for post in @posts %>
  <article><a href="<%= post_path(post) %>"><%= post.title %></a></article>
<% end %>

<% for item, i in @items %><li><%= i %>: <%= item %></li><% end %>

<% @items.each do |item| %><li><%= item %></li><% end %>   <%# also works %>
<% @totals.each do |name, sum| %><li><%= name %>: <%= sum %></li><% end %>   <%# a hash: 3.11.4+ %>
<% @items.each_with_index do |item, i| %>…<% end %>  <% 3.times do |i| %>…<% end %>   <%# 3.11.5+ %>

<% if @posts.length > 0 %>
  ...
<% else %>
  <p>No posts yet.</p>
<% end %>

<% unless @missing %>...<% end %>
```

- `<% for k, v in hash %>` is still a trap: `k` is the pair and `v` an index.
- No other method opens a block of markup (`map`, `select`…: a 500 that says
  so). Prepare the list first.
- A whole `case`, `if`, `unless` or `try` in an output tag prints its value
  (3.11.5+; before, "Expected expression"):
  `<%= case @status when "paid" then "Paid" else "Pending" end %>`. An `if`
  needs its own lines there; on one line, write a ternary.
- A hash in `<%= %>` prints its text, escaped (3.11.4+; before, `[Hash]`).

## Partials

File name starts with `_`: `app/views/home/_card.html.slv`.

```erb
<%- partial("home/card", {"label": "L1"}) %>
```

```erb
<%# _card.html.slv — locals are bare names; controller @fields are visible %>
<span class="card"><%= label %>/<%= @title %></span>
```

Use `<%-`: `<%= partial(...) %>` escapes the partial's markup into visible
text. Pass the form builder to a form partial: `partial("posts/form", {"f": f})`.

`partial()` / `render_partial()` / `component()` never modify the hash you
pass, from a view, a helper, a service or an action. Inside the partial the
passed locals win, then the controller's `@fields`, then helpers; `locals`
holds the passed keys plus the inherited `@fields` (not the helpers).

## Helpers available in views

`posts_path()`, `post_path(post)`, `new_post_path()`, `edit_post_path(post)`,
named routes (`about_path()`), `csrf_field()`, `csrf_meta_tag()`,
`json_script(value)`, `button_to(...)`, `form_with(...)`, `time_ago(unix)`,
anything defined in `app/helpers/*.sl`. There is no builtin `link_to` (an app
made by `soli new` has `link_to(text, url)` in its starter helpers) — else
write `<a>`. A helper of yours wins over a framework name (`button_to`,
`csrf_field`, `posts_path`) in every view and partial, `<%= render %>`
included; `form_with`/`button_to` still embed the framework's CSRF field.

A top-level `const` in a helper file is visible to the helpers
(`const STATUSES = ["up", "down"]` + `def status_name(i) STATUSES[i] end`),
evaluated once at load after every helper is defined (since 2.33.0;
up to 2.32.0 it read as nil — "cannot index null with int").

`<% h = "x" %>` in a view, or a bare `h = …` in a helper body, is a local of
that render or call even when the name is a builtin's or a helper's: the next
render's `h("<b>")` still escapes (verified on 2.29.4; up to 2.29.3 it
replaced `h` for every later render on the worker).

Compute in the controller and pass a value. A model class is readable from a
template (`<%= Post.count %>`, checked on 3.12.0; a 500 on older versions), but a
query there is out of place.

JSON for client JS:

```erb
<script>window.data = <%- json_script(@data) %>;</script>
<%# {"a":"</script>"} renders as {"a":"</script>"} %>
```

## Forms — `form_with`

```erb
<%- form_with(@post) do |f| -%>
  <%- f.error_summary() %>
  <%- f.label("title") %>
  <%- f.text_field("title", {"placeholder": "Title"}) %>
  <%- f.errors_for("title") %>
  <%- f.text_area("body") %>
  <%- f.submit("Save") %>
<%- end -%>
```

Verified output:

- New record (`Post.new()`) → `<form action="/posts" method="POST">`.
- Persisted record → `action="/posts/<key>"` plus a hidden `_method=PATCH`.
- Every form embeds `_csrf_token`, a honeypot field and a signed `_soli_ts`.
- Values prefill from the record and are escaped.
- After a failed create, errored fields get `class="field-error"
  aria-invalid="true"`, `errors_for` emits `<span class="field-error-message">`
  (the bare message), `error_summary` a `<div class="form-errors"><ul>…</ul></div>`
  of full sentences naming the field ("Title can't be blank"; `_base` alone).
  Since 2.43.0 — before, `error_summary` listed bare messages.
- `f.label("title")` reads `models.<model>.attributes.title` from the locale
  files when the record is a model (verified served: `<label for="title">Titre</label>`).
- `f.text_field("title", {"locale": "fr"})` on a translated field →
  `id="title_fr" name="translated_fields[title][fr]"`, prefilled with that
  translation (any field helper, and `label(…, {"locale": "fr"})` for `for=`).

Other field helpers (from the docs): `email_field`, `password_field`,
`number_field`, `date_field`, `datetime_field`, `hidden_field`, `file_field`
(+ `{"multipart": true}` on the form), `check_box`, `radio_button`, `select`,
`f.fields_for("author") do |author| … end` (bracket names nest:
`author[name]` → `params["author"]["name"]`). An unchecked `check_box`
submits nothing. Repeated fields need `name="field[]"`.
Without a record, `form_with({"url": "/search", "method": "get"}) do |f| … end`
takes the hash as options (since 2.36.0; before, it was read as a record).

Delete buttons (never a bare `<a>`):

```erb
<%- button_to("Delete", post_path(@post), {"method": "delete", "confirm": "Sure?"}) %>
<%# → <form action="/posts/<key>" method="POST"><input type="hidden" name="_method" value="DELETE">
      … CSRF … <button type="submit" data-confirm="Sure?">Delete</button></form> %>
```

Hand-written form: put `<%- csrf_field() %>` inside it. Layouts:
`<%- csrf_meta_tag() %>` → `<meta name="csrf-token" content="…">` for
fetch/htmx (`X-CSRF-Token` header).

## Layouts

- Per controller: `static { this.layout = "admin" }` → `layouts/admin.html.slv`.
- Per render: `render("misc/bare", {"layout": false})` (verified).
- Generated layouts carry Open Graph/Twitter share tags using `title` and
  `description` — set `@title` and `@description` in each page action.
- `soli serve` injects `/__soli/nav.js` (instant navigation: link clicks swap
  `<body>`). External `<script src>` runs once per tab — re-initialise widgets
  on `document.addEventListener("soli:load", init)`. Opt out per page with
  `<meta name="soli-nav" content="off">` (documented).

## Components

`soli generate component post_card` writes
`app/views/components/post_card.html.slv`; render with
`<%- component("post_card", {"title": "x"}) %>` (generator output; rendering
not verified here). `soli generate component post_card --class` also writes
`class PostCardComponent < Component`. `Component` is an empty builtin.
Its props become the instance's fields, `before_render` runs first, and the
view reaches the instance as `this`: `<%= this.heading %>`, `this.tag("x")`.
Through 3.2.1 a component view did not reach the instance's methods:
`this.css()` / `this.tag("x")` raised "Cannot call non-function value" (500)
and a bare `this.css` read the prop `css`, nil when there is none. Fixed after
3.2.1; on 3.2.1 pass the value as a prop or use a helper (a field set in
`before_render` is not seen either).
A hand-written component class does not have to extend it. `component()`
stays the render helper. `component("card", {"post": post, "cache": true})`
memoizes the HTML in the KV cache under a key derived from the data (a record
by its class and fields; its relations are not part of the key, so bound it
with `"cache_ttl"`); `"cache": "name"` sets the key. Every key includes the
active locale. Since 3.8.0 it includes the tenant too, and a derived key follows
the controller `@ivars` the component reads; a component that reads the request
(session, cookie, `params`) is not kept. A named key says the HTML is the same
for everybody: `"cart-#{current_user.id}"` when it is not. **Through 3.7.5 a
cached component could show one visitor's HTML to another.**

Component blocks since 3.8.0: `<%= yield %>` without a block writes only the
`"content"` it was passed, escaped (before, it wrote the controller's `@content`
as raw markup: an XSS). A named slot belongs to its own component and is empty
when not filled (before, a 500); `content_for?("header")` tells. Blocks nest in
`form_with`, `content_for` and slots. Through 3.7.5 a component block in a
layout printed the whole page in production only.
A component file needs no leading `_`, and may have one: `component("x")` and
`partial("components/x")` both find `components/x.html.slv`, else
`components/_x.html.slv` (the `_` fallback since 2.33.0). Only a
call opens a component block (`component(…) do`, `component "card", … do`);
a block variable named `component` (`<% component["list"].each do |x| %>`) is
an ordinary variable (up to 2.32.0 that line failed with "component name must
evaluate to string").

## Formatting

`soli fmt` does not touch `.html.slv`; indent templates by hand (2 spaces).
`soli lint` does check them.
