# Exception_handling
This repository contains the  codes and core concept how to deal with exception handling in different ways...!
# Python Exception Handling: Examples

A single runnable Python file that demonstrates the main exception handling patterns in Python, with a short demo for each.

## File

| File | Purpose |
|------|---------|
| `python_exception_handling.py` | 18 runnable examples of exception handling |

## Requirements

- Python 3.11 or newer. Sections 13 (exception groups and `except*`) and 14 (`add_note`) use features introduced in 3.11, and the script exits early on older versions.
- No third-party packages. Only the standard library is used.

## Running

```bash
python python_exception_handling.py
```

Each section prints a header and then its output. The script creates no permanent files. Section 16 writes a temporary JSON file and deletes it, and section 11 attempts to remove a file that doesn't exist.

## Contents

1. **Basic try/except**: catching a single exception type.
2. **Multiple except clauses**: ordering handlers from specific to general.
3. **else and finally**: running code only on success, and cleanup that always runs.
4. **Catching broadly**: `except Exception` with `log.exception()` to record the full traceback.
5. **Re-raising**: logging partway through handling, then using bare `raise` to keep the original traceback.
6. **Custom exceptions**: an `AppError` base class with error codes, and subclasses for validation, not-found, and config errors.
7. **Exception chaining**: `raise ... from e` to preserve the original cause.
8. **Exception attributes**: inspecting fields such as `msg`, `lineno`, `colno`, and `pos` on `JSONDecodeError`.
9. **Retry with backoff**: a decorator that retries on specific exceptions with exponential delays.
10. **Context managers**: a generator-based context manager that cleans up and re-raises, and a class-based one that suppresses a specific exception.
11. **contextlib.suppress**: ignoring an expected, harmless exception.
12. **EAFP vs LBYL**: "ask forgiveness" versus "look before you leap" styles of checking.
13. **Exception groups**: handling several errors raised together with `except*` (3.11+).
14. **add_note**: attaching extra context to an exception (3.11+).
15. **finally and generators**: `finally` running before a return completes, and generator cleanup on `close()`.
16. **Safe file and JSON handling**: ordered handlers for missing files, permissions, bad JSON, encoding errors, and other OS errors.
17. **Validation**: converting low-level errors into domain-specific errors.
18. **traceback and assert**: formatting a traceback as a string, and using `assert` for internal checks.

## Expected behavior

- Sections 4 and 16 log errors through the `logging` module, so their messages appear on stderr with a `LEVEL | message` prefix.
- Section 9 waits briefly between retries (0.1s, then 0.2s), so it finishes in well under a second.
- Section 5 re-raises an `OSError` on purpose. `main()` catches it and prints a message, so the script keeps running.
- The script exits with code `130` on Ctrl+C and `1` on an unhandled error.

## Usage notes

- Each section is a self-contained function, so you can copy one into your own project or call it on its own.
- The `retry` decorator and the `AppError` hierarchy are the most reusable pieces.
- Asserts are removed when Python runs with `-O`, so don't use them for input validation.
