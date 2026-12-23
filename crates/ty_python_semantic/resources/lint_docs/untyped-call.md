## What it does

Detects calls from an annotated function to a function or method with no parameter or return
annotations. A single annotation, including an explicit `Any`, counts as typed. ty checks the
matching overloads and skips calls with no known declaration or with a stub declaration.

## Why is this bad?

Without annotations, ty may miss invalid arguments even when the caller discards the result.

## Example

```py
def log(message):
    print(message.upper())


def run() -> None:
    log(42)  # error: [untyped-call]
```

## Corrected example

Annotate the function and pass an argument of the expected type:

```py
def log(message: str) -> None:
    print(message.upper())


def run() -> None:
    log("ready")
```
