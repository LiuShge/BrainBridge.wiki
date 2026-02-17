## 📄 Page 8: Developer Guide: Stubs & Tests

# Developer Guide

> **Philosophy**: "Dynamic Runtime, Static Safety."

BrainBridge employs a unique development workflow to maintain stability in a highly dynamic environment.

## The `.pyi` Stub Contract

Because we use `sys.path` injection and dynamic class loading, IDEs (VS Code, PyCharm) and linters (Mypy) cannot "see" our code structure by default.

**We solve this with Stubs.**

### The Workflow
1. **Write Logic**: Modify `src/public/run_lib/some_module.py`.
2. **Update Stub**: Immediately update `src/stubs/some_module.pyi`.

### Example Stub (`request_core.pyi`)
```python
# src/stubs/requests_core/request_core.pyi
from typing import Union, Dict, Any

class Request:
def __init__(self, enable_logging: bool = ..., timeout: Union[int, float] = ...) -> None: ...
def get(self, url: str, **kwargs) -> Any: ...
```

**Why do we do this?**
* **Zero Overhead**: Stubs are ignored at runtime (Python sees them as comments).
* **100% Autocomplete**: Users of BrainBridge get perfect Intellisense, making the library feel "Pro".

## Testing Strategy

Tests are sandboxed in `src/.test/`.

* **Doctests**: Every utility function in `mini_tools` must have a `>>> Example` in its docstring.
* **Integration Tests**: Use `test_main.py` to simulate a full API call cycle.

```bash
# Run integrity checks before committing
python src/public/static_lib/checker/checker.py
```