## 📄 Page 2: Quick Start (快速上手)

# Quick Start Guide (v0.0.1-alpha)

Since BrainBridge is a **Portable Runtime**, usage depends on correctly setting up the `sys.path` to point to the `src` directory.

### 1. Directory Setup
Ensure your project looks like this:

```text
MyProject/
├── src/ <-- The BrainBridge Source Folder
│ ├── public/
│ ├── set_source_dir.py
│ └── ...
└── main_test.py <-- Your Entry Script
```

### 2. The "Bootstrap" Header
In any script (e.g., `main_test.py`), you **must** inject the runtime environment first. This is the magic that makes it portable.

```python
# main_test.py
import sys
import os

# --- RUNTIME INJECTION START ---
# Automatically add 'src' to python path relative to this script
current_dir = os.path.dirname(os.path.abspath(__file__))
src_path = os.path.join(current_dir, "src")
if src_path not in sys.path:
sys.path.append(src_path)
# --- RUNTIME INJECTION END ---

# Now you can import internal modules safely
from public.run_lib.requests_core.request_core import Request
print("BrainBridge Runtime Loaded.")
```
