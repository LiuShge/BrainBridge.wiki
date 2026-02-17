## 📄 Page 6: Module: Infrastructure

# Infrastructure (`static_lib`)

> **Path**: `src/public/static_lib/`

The foundation that ensures the environment is safe and consistent.

### 1. Integrity Checker
Before running logic, check if the runtime is intact.

```python
from public.static_lib.checker.checker import CheckTools

# Check Python Version (Strict Mode: Must be 3.12+)
CheckTools.check_py_version()

# Check File Integrity (Hash Check)
# Useful for preventing tampering in distributed tools
try:
CheckTools.check_file_hash(
file_path="src/simple_import.py",
expected_hash="e3b0c442..." # SHA256
)
print("Integrity Verified.")
except Exception as e:
print(f"Security Alert: {e}")
```

### 2. Structured Logger
A logger that doesn't rely on the complex standard `logging` config.

```python
from public.static_lib.logger.log_core import Logger, LogLevels

# Text Mode
logger = Logger(level=LogLevels.INFO, text="System Init")
logger.output_log(to_file=False, display=True)

# JSON Mode (for ELK/Splunk)
log_json = logger.json_log_builder()
print(log_json)
# Output: {"LEVEL": "INFO", "TEXT": "System Init", ...}
```