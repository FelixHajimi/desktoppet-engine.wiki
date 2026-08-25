## Console

---

### Overview

The desktop pet engine includes a built-in **developer console** that allows users to execute Python code at runtime to interact with the pet. The console provides a secure execution environment, suitable for debugging, status inspection, and functional extensions by advanced users.

Right-click on the pet and select `Console` from the menu to open it.

---

### Usage

The console appears as a Qt native dialog with a multi-line text input field:

```
┌─────────────────────────────────────────┐
│  Console                                │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ # Print Hello World             │    │
│  │ print("Hello World")            │    │
│  └─────────────────────────────────┘    │
│                                         │
│     [ OK ]              [ Cancel ]      │
└─────────────────────────────────────────┘
```

Enter your code and click `OK` to execute. Results or error messages will be displayed in a message dialog.

---

### Security Mechanisms

The console execution environment is isolated from the main program with built-in security protections:

#### Independent Namespace

The console has its own isolated namespace that does not pollute the main program's global variables. The namespace provides the `print()` function for output.

More APIs will be added in future versions.

#### Whitelist Restriction

The console only allows code that starts with specific prefixes. The current whitelist includes:

```
print(
#
```

- `print(` — Allows calling the `print()` function
- `#` — Comment lines, skipped from checking

Lines starting with `#` are treated as comments, useful for adding notes in multi-line code:

```python
> # Output debug message     ✅ Allowed (comment)
> print("Hello World")       ✅ Allowed
```

#### Multi-line Support

The console supports multi-line code input. Empty lines and comment lines are automatically skipped.

---

### Examples

```python
> # Print text
> print("Hello World")

> # Print number
> print(114514)

> # Multi-line output
> print("Line 1")
> print("Line 2")
```

---

### Notes

1. The console currently only supports `print()` and comment lines. More features will be added in future versions
2. Long-running operations (e.g., infinite loops) will freeze the pet — use with caution
3. The console is primarily for debugging; complex features should be implemented as plugins
