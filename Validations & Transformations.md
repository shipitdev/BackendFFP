# Validations and Transformations: Keeping Bad Data Out of Your Business Logic

This post is smaller in scope than most of the series so far — it's not a protocol or a security model, just a set of rules worth keeping in mind while designing APIs. But it's a set of rules that, when skipped, produces some of the ugliest bugs and worst error messages in any backend system. This post is about exactly where and why validation and transformation belong in a request's lifecycle.

## Where This Fits in a Layered Architecture

A typical backend splits into three layers, and it's worth being precise about each one's job:

- **Repository layer** — the bottom layer, dealing directly with database connections, queries, and persistent storage (a relational database, Redis, or anything else durable)
- **Service layer** — sits above that, and holds your actual business logic: calling one or more repository methods, sending notifications, making webhook calls, whatever a given feature actually needs to do
- **Controller layer** — the top layer, the one that actually talks to the client. It handles HTTP-specific concerns (what status code to return, what format the response should be) and calls into the service layer to get real work done

A request flows: **controller → service → repository**, and the response flows back the same path in reverse. The reason controller and service stay separate is worth internalizing on its own — the controller owns _HTTP_ concerns (status codes, response shape), while the service owns _business logic_, deliberately kept ignorant of HTTP entirely. This separation is exactly why a service method can be reused by multiple controllers, or tested without spinning up a web server at all.

Validation and transformation happen at a specific, deliberate point in this flow: **right after the controller receives the request, before it calls into the service layer** — before any significant business logic runs. This is often implemented as a reusable middleware or utility function, checked against a defined schema, rather than scattered validation logic copy-pasted into every handler.

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class CreateBookRequest(BaseModel):
    name: str = Field(min_length=5, max_length=100)

@app.post("/api/books")
def create_book(request: CreateBookRequest):
    # by the time this line runs, validation has already happened —
    # request.name is guaranteed to be a string between 5 and 100 characters
    return save_book(request.name)
```

Notice this connects directly to the [serialization post](https://claude.ai/chat/serialization-and-deserialization.md): deserialization turns raw JSON into a Python object, and validation is the check that confirms the _content_ of that object, not just its format, is actually usable.

## Why the Entry Point, Specifically

It's worth being concrete about what goes wrong if this check is skipped, since the reasoning is more persuasive than the rule itself. Imagine a `books` table where the `name` column is defined at the database level as `TEXT NOT NULL`. If a client sends `{"name": 0}` — a number instead of a string — and there's no validation at the controller, that value travels untouched through the service layer, reaches the repository layer, and gets handed straight to an `INSERT` query. The database itself will reject it, since `0` doesn't satisfy a `TEXT` column's type constraint — but by that point, the failure surfaces as a raw database error, which typically becomes a generic `500 Internal Server Error` handed back to the client. That's a poor experience for two reasons: the client has no idea _what_ was wrong with their request, and your server is leaking an implementation detail (a database constraint failure) instead of a clean, intentional response.

Catching the same problem at the entry point instead produces a deliberate, informative `400 Bad Request` — "the data you sent doesn't satisfy our constraints" — before any database call, notification, or business-logic side effect ever runs. This is the actual payoff of validating early: **your system never reaches an unexpected state**, because bad data is rejected before it can trigger any real operation.

```python
class CreateBookRequest(BaseModel):
    name: str = Field(min_length=5, max_length=100)

# Client sends: {"name": 0}
# Without validation: reaches the repository, fails at the DB level, client gets a vague 500
# With validation: FastAPI/Pydantic reject it immediately, client gets a clear 422
#   with a message like: "name: Input should be a valid string"
```

## Three Kinds of Validation

These aren't rigid categories you need to memorize and recite — they're just useful vocabulary for thinking about how strict and how specific your validation needs to be for a given field.

**Syntactic validation** — checking whether a value's _structure_ matches an expected pattern, independent of whether the value is meaningful. An email needs a name, an `@`, and a domain with a valid top-level domain; a phone number needs a country code followed by the right number of digits for that country; a date needs to match a specific format (year-month-day, say). The validator doesn't know or care whether the email actually belongs to anyone — only whether the string is _shaped_ correctly.

```python
from pydantic import BaseModel, EmailStr, field_validator
import re

class ContactRequest(BaseModel):
    email: EmailStr  # Pydantic's built-in syntactic email check
    phone: str

    @field_validator("phone")
    @classmethod
    def validate_phone(cls, value: str) -> str:
        if not re.match(r"^\+\d{1,3}\d{9,10}$", value):
            raise ValueError("phone must be a valid country code + number")
        return value
```

**Semantic validation** — checking whether a syntactically valid value actually _makes sense_ given real-world constraints. A date of birth can be perfectly well-formatted and still be invalid if it's in the future. An age of `365` is a syntactically fine integer but semantically nonsensical for a person. This category is where business rules about the _meaning_ of data live, as opposed to its shape.

```python
from datetime import date
from pydantic import BaseModel, field_validator

class ProfileRequest(BaseModel):
    date_of_birth: date
    age: int

    @field_validator("date_of_birth")
    @classmethod
    def not_in_future(cls, value: date) -> date:
        if value > date.today():
            raise ValueError("date of birth cannot be in the future")
        return value

    @field_validator("age")
    @classmethod
    def reasonable_age(cls, value: int) -> int:
        if not (1 <= value <= 120):
            raise ValueError("age must be between 1 and 120")
        return value
```

**Type validation** — the most basic check: does a field's value match the expected primitive type at all — string, number, boolean, array, or a custom nested object. This is often handled almost entirely for you by a good schema/validation library rather than written by hand.

```python
class TypeExampleRequest(BaseModel):
    string_field: str
    number_field: int
    array_field: list[str]  # note: enforces the *element* type too
    boolean_field: bool
```

Which combination of these a given field needs — and how strict to be — is a judgment call specific to what that field actually represents, not a fixed checklist to apply uniformly everywhere.

## Validation Pipelines Can Get Genuinely Complex

Real-world constraints often aren't about a single field in isolation — they involve relationships _between_ fields, and validation logic needs to express that too:

```python
from pydantic import BaseModel, model_validator

class SignupRequest(BaseModel):
    password: str = Field(min_length=8)
    password_confirmation: str
    married: bool
    partner_name: str | None = None

    @model_validator(mode="after")
    def check_cross_field_rules(self) -> "SignupRequest":
        if self.password != self.password_confirmation:
            raise ValueError("passwords don't match")
        if self.married and not self.partner_name:
            raise ValueError("partner_name is required when married is true")
        return self
```

Two genuinely different rules are captured here: a straightforward "these two fields must match," and a conditional requirement — `partner_name` is only mandatory _if_ `married` is `True`, otherwise it's optional. Bundling these rules into one pipeline, alongside the simpler per-field checks, keeps every requirement for a given endpoint's input in one place, instead of scattered across the codebase wherever someone happened to think of a new edge case.

## Transformation: Making the Data Usable, Not Just Valid

Transformation is the closely related idea of converting incoming data into the _shape_ your business logic actually needs — sometimes before validation runs, sometimes after.

**The most common case: query parameters arrive as strings, always.** Every query parameter, regardless of what it semantically represents, reaches your server as a plain string — there's no such thing as a "numeric query parameter" at the HTTP level. If your API expects `page` and `limit` as numbers, the server is responsible for **casting** — converting the string into the appropriate type — before validation constraints like "must be greater than zero" can even be checked.

```python
from fastapi import Query

@app.get("/bookmarks")
def get_bookmarks(
    page: int = Query(gt=0, lt=500),     # FastAPI casts the string "2" -> int 2 automatically,
    limit: int = Query(gt=0, lt=10_000),  # then applies the numeric constraints
):
    return fetch_bookmarks(page, limit)
```

Here FastAPI is doing the casting _and_ the validation together — but it's worth recognizing these as two conceptually distinct steps happening in sequence: cast the string to a number, _then_ check the number satisfies your constraints.

**Transformation also normalizes data for consistency**, independent of correctness. An email might be syntactically valid whether typed in uppercase, lowercase, or mixed case, but storing and comparing emails consistently usually calls for normalizing to lowercase before anything downstream touches it. Similarly, a phone number might arrive without a leading `+`, and the server can add it as part of a standard internal format.

```python
from pydantic import BaseModel, field_validator

class SignupRequest(BaseModel):
    email: str
    phone: str

    @field_validator("email")
    @classmethod
    def normalize_email(cls, value: str) -> str:
        return value.lower()

    @field_validator("phone")
    @classmethod
    def normalize_phone(cls, value: str) -> str:
        return value if value.startswith("+") else f"+{value}"
```

The reason validation and transformation are usually paired in a single pipeline, rather than treated as separate stages scattered through a codebase, is the same reasoning as before: every rule and every operation applied to incoming data lives in one predictable place, so understanding what happens to a request's input doesn't require hunting through multiple files.

## Frontend Validation Is Not a Substitute for Backend Validation

This is worth stating plainly, since it's a genuinely common and consequential mistake: **frontend validation exists for user experience, not security.** Client-side checks give a user immediate feedback — a red border, an inline error — without waiting for a round trip to the server. That's valuable, but it's not a security boundary, because a server can be reached by clients other than the specific frontend you built.

A REST API is not only ever called by your polished web form — it's just as reachable directly through a tool like Postman or Insomnia, or by a completely different frontend, or by a malicious script. None of those callers run your frontend's JavaScript, so none of them are bound by whatever validation you wrote there. **If your backend's data integrity depends on the frontend having validated first, your server is not actually protected — it's just protected against well-behaved clients.**

```python
# WRONG mental model: "the frontend already checks this, so the backend can trust it"
# RIGHT mental model: the backend validates as if every request came from Postman,
# because plenty of real requests effectively will
```

The correct relationship: **both layers do validation, for different reasons.** Frontend validation is about immediate feedback and a smooth interface — catching an obviously malformed email before the user even submits the form. Backend validation is the actual, mandatory gate for security and data integrity, run identically regardless of who or what is calling the API. A well-built system has both, and neither is optional, because they're solving different problems, not the same problem twice.

## Closing Thought

None of this is complicated in isolation — it's a habit, not a technique. Every field your API accepts from the outside world deserves an explicit answer to three questions: is it the right type, is it structurally well-formed, and does its actual value make sense? Answering all three at the entry point, before any business logic runs, is what keeps a server from ever having to handle data it was never designed to handle.

---

_Part of a series of notes while working through backend fundamentals from first principles._