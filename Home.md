## 📄 Page 1: Home (主页)

# Welcome to BrainBridge Wiki

> **⚠️ Version Notice**: This documentation applies to **v0.0.1-alpha**.
> APIs and directory structures are subject to change in future atomic updates.

**BrainBridge** is a self-contained, high-precision LLM runtime environment. It is designed to be dropped into any project folder and run immediately without complex installation procedures.

### 🌟 Core Identity
* **Portable**: Runs on relative paths. No global `pip` dependencies required for core logic.
* **Atomic**: Modules are strictly scoped and lightweight (<2kb logic preference).
* **Linear**: Uses Threading/Blocking I/O to avoid Asyncio contamination.
