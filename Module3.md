## 📄 Page 5: Module: Mini Tools

# Mini Tools (`mini_tools`)

> **Path**: `src/public/run_lib/mini_tools/`

Zero-dependency utilities for TUI and File Operations.

### 1. Terminal Decision Panel
A pure-Python interactive menu.

```python
from public.run_lib.mini_tools.decision_panel import DecisionPanelPage

# Create a menu page
page = DecisionPanelPage(
title="BrainBridge v0.0.1",
prompt_text="Select Operation Mode",
clear_mode="system" # Uses 'cls' or 'clear'
)

# Set options
page.set_options([
{"prompt": "Run Diagnostics", "output": "diag"},
{"prompt": "Start Server", "output": "start"},
{"prompt": "Exit", "output": "exit"}
])

# Run loop
selection = page.run_once()
if selection == "start":
print("Starting...")
```

### 2. File Convergence (`.bb` Protocol)
Back up directory trees into a single integrity-checked string.

```python
from public.run_lib.mini_tools.files_convg import aggregate_to_backup, unpack_from_backup

# Backup Source (Relative Path)
src_map = {
"./src/public/run_lib": [
"./src/public/run_lib/requests_core/request_core.py"
]
}

# Pack
aggregate_to_backup(src_map, "snapshot_v0.0.1.bb")

# Unpack
unpack_from_backup("snapshot_v0.0.1.bb", "./restored_dir")
```
