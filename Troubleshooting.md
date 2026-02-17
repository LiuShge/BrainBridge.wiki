## 📄 Page 9: Troubleshooting

# Troubleshooting

Common issues when running a Self-Contained Runtime.

### 1. `ModuleNotFoundError: No module named 'public'`
**Cause**: The runtime path injection failed.
**Fix**: Ensure your entry script includes the "Bootstrap Header":
```python
import sys, os
sys.path.append(os.path.join(os.path.dirname(__file__), "src"))
```
*Always check relative paths.*

### 2. `ValueError: Type of arg '...' mismatch`
**Cause**: The `Converter` caught an invalid type based on `escape_table.json`.
**Fix**: Check your input types. If you are passing a float where an int is expected, either cast it or update `escape_table.json`.

### 3. TUI Display Issues (Windows)
**Cause**: Legacy CMD does not support ANSI escape codes used by `decision_panel.py`.
**Fix**: Use **Windows Terminal** or PowerShell. Alternatively, set `clear_mode="system"` in the `DecisionPanelPage` constructor.

### 4. "Async Infection"
**Issue**: "Can I use `async def` with BrainBridge?"
**Answer**: You *can*, but BrainBridge's core `Request` object is synchronous (blocking). If you wrap it in an `async` function, it will block the event loop. Use `run_in_executor` if you must mix them.