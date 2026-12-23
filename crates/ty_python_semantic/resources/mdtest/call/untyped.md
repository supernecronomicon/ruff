# Calls to untyped functions

## Disabled by default

```py
def log(message): ...

def run() -> None:
    log("ready")  # ok
```

## With the rule enabled

```toml
[rules]
untyped-call = "error"
```

### Discarded results

The caller can depend on an imported function solely for its side effects.

`events.py`:

```py
def log(message):
    print(message)
```

`main.py`:

```py
from events import log as emit

def run() -> None:
    # snapshot: untyped-call
    emit("ready")
```

```snapshot
error[untyped-call]: Call to an untyped function from a typed function
 --> src/main.py:5:5
  |
5 |     emit("ready")
  |     ^^^^
```

### Wrappers and bound methods

The nearest enclosing function determines whether the caller is typed.

```py
class Writer:
    def flush(self): ...

def save():
    Writer().flush()  # ok

def wrapper(writer: Writer):
    save()  # error: [untyped-call]
    writer.flush()  # error: [untyped-call]
    flush = writer.flush
    flush()  # error: [untyped-call]

    def inner():
        save()  # ok

def run() -> None:
    wrapper(Writer())  # ok

save()  # ok
```

### Gradual types

An explicit annotation counts even when it allows any value. A dynamic call alone gives us
no evidence about the declaration.

```py
from typing import Any, Callable

def accept(value: Any): ...
def read() -> Any: ...
def write(*, value: int): ...

def run(dynamic: Any, callback: Callable[..., Any]) -> None:
    accept(dynamic)  # ok
    read()  # ok
    write(value=1)  # ok
    dynamic()  # ok
    callback()  # ok
```

### Overloads

The implementation can omit annotations when the overloads describe the public interface.

```py
from typing import overload

@overload
def echo(value: int) -> int: ...
@overload
def echo(value: str) -> str: ...
def echo(value):
    return value

def run() -> None:
    echo(1)  # ok
    echo("ready")  # ok
```

### Stub declarations

`events.pyi`:

```pyi
def log(message: str) -> None: ...
```

`main.py`:

```py
from events import log

def run() -> None:
    log("ready")  # ok
```

### A choice between functions

A typed alternative cannot guarantee that the untyped function won't run.

```py
def typed() -> None: ...
def untyped(): ...

def run(flag: bool) -> None:
    action = typed if flag else untyped
    action()  # error: [untyped-call]
```

### A decorator with a typed wrapper

The wrapper supplies the signature exposed to callers.

```py
from typing import Callable

def wrap(func: Callable[[], None]) -> Callable[[], None]:
    def wrapped() -> None:
        func()
    return wrapped

@wrap
def save(): ...

def run() -> None:
    save()  # ok
```
