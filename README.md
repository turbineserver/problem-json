# problem-json

Errors as `application/problem+json` ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) for
[turbine](https://github.com/turbineserver/turbine). `problemErrors` is an `ErrorFormat`: a router
given it renders every error of its subtree as a problem details object. A handler that has more to
say than a status and a detail attaches a `Problem` to its error.

```hocon
dependencies {
  turbine { git = "github.com/turbineserver/turbine", version = "0.0.27" }
  problem-json { git = "github.com/turbineserver/problem-json", version = "0.0.5" }
}
```

A program that gives a problem members of its own types lists `json { git = "github.com/avin-lang/json",
version = "0.0.13" }` too, for their `derives JsonEncoder`.

## Using it

```avin
import dev.turbineserver.problem_json.problemErrors
import dev.turbineserver.turbine.{errorFormat, get, router, StatusError}

// The name of user `id`, or a `404` saying which user there is none of.
userName(id: long) -> Result[string, StatusError] =
  if id == 1 then Ok("ada") else Err(StatusError(404, s"there is no user $id"))

val api = router
  errorFormat(problemErrors)
  get("/users/:id", (id: long) -> userName(id))
```

`GET /users/7` is answered `404`, of the type `application/problem+json`, with

```json
{"title":"Not Found","status":404,"detail":"there is no user 7"}
```

The errors turbine makes itself come out the same way: a `404` or `405` of the table, a parameter that
does not read as its type, a body over the server's limit, and the `500` of a handler that traps, which
never shows the trap's message. So does the `415` or `400` of a body that the
[json-body](https://github.com/turbineserver/json-body) add-on refuses, which is a plain `StatusError`.

The server's own answers, made before a route has the request, are problems too, and the server's
reason is their `detail`. A body over a limit of 4 bytes is answered `413` with

```json
{"title":"Content Too Large","status":413,"detail":"the body is over the limit of 4 bytes"}
```

The reason may hold text the client sent. Like every string in the document, it is escaped as JSON, so
quotes, backslashes and control characters can never end the string or break the document. The `500`
of a trap has no detail.

## Problems with a type

A `Problem` is a type URI, which identifies the kind of problem, and a title summarizing that kind.
`error(status, detail)` makes the `StatusError` carrying it:

```avin
import dev.turbineserver.problem_json.{Problem, problemErrors}
import dev.turbineserver.turbine.{errorFormat, post, router}

val outOfCredit = Problem("https://example.com/probs/out-of-credit", "You do not have enough credit.")

val shop = router
  errorFormat(problemErrors)
  post("/purchases", () -> outOfCredit.with("balance", 30).error(403, "Your balance is 30, but that costs 50."))
```

`POST /purchases` is answered `403` with

```json
{"type":"https://example.com/probs/out-of-credit","title":"You do not have enough credit.","status":403,"detail":"Your balance is 30, but that costs 50.","balance":30}
```

- **`with(name, value)`** adds an extension member: any value with a `JsonEncoder`, the
  [json](https://github.com/avin-lang/json) package's `Json` included. A member named `type`, `title`,
  `status`, `detail` or `instance`, or as one the problem already has, traps where it is added. Names
  are the program's to choose, never a client's input.
- **`withInstance(uri)`** sets `instance`, the URI of this occurrence. It is never filled in from the
  request.
- A `Problem` is immutable, so a kind of problem is a constant that each occurrence adds to.
- The error is a `StatusError` like any other: `withHeader` adds a header to its response, and a
  middleware answers it with `errorResponse(request, error)`.

## Fields that are not valid

`invalidFields` is the `422` of a request whose fields do not validate. Each `InvalidField` is a JSON
Pointer to the field, written as a URI fragment, and what is wrong with it:

```avin
import dev.turbineserver.problem_json.{InvalidField, invalidFields, problemErrors}
import dev.turbineserver.turbine.{errorFormat, post, router}

val profiles = router
  errorFormat(problemErrors)
  post("/profiles", () -> invalidFields([InvalidField("#/age", "must be a positive integer")]))
```

```json
{"title":"Unprocessable Content","status":422,"errors":[{"pointer":"#/age","detail":"must be a positive integer"}]}
```

A second argument is the error's detail. A problem with a type of its own lists fields the same way:

```avin
import dev.turbineserver.problem_json.{InvalidField, Problem}

val notValid = Problem("https://example.net/validation-error", "Your request is not valid.")

val refused = notValid.with("errors", [InvalidField("#/age", "must be a positive integer")]).error(422)
```

## The document

| Member | Is |
| --- | --- |
| `type` | the problem's type URI; left out where there is none, which the RFC reads as `about:blank` |
| `title` | the problem's title; without one, the status's reason phrase where the type is absent or `about:blank`, and left out where there is another type or the status has no reason phrase |
| `status` | the response's status, always |
| `detail` | the error's detail, which for an answer the server makes itself is the server's reason; left out where it is empty |
| `instance` | the problem's instance, left out where there is none |
| others | the extension members, in the order they were added |

**`Accept` is not consulted.** The format answers `application/problem+json` whatever the request
accepts, as the RFC allows. Formats are scoped by router, so an application serving pages beside an API
sets `problemErrors` on the API's router and leaves the rest its own format.

## Tests

`avin test` runs `tests/document.avin` (the document of an error on its own, the RFC's examples among
them), `tests/turbine.avin` (the format in route tables and through a server) and `tests/readme.avin`
(this file's examples).
