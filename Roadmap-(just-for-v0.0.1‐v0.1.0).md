## 📄 Page 10: Roadmap

# Project Roadmap

**BrainBridge** is dedicated to being a robust, high-precision **Framework & Toolkit**. Our mission is to provide the ultimate skeleton for LLM-based systems.

> **Note on Scope**: BrainBridge will **not** develop end-user applications (e.g., specific Chatbots or Agents) within this repository. Application development will be hosted in separate, dedicated repositories utilizing this framework.

---

### v0.1.0 (Current: Alpha)
* [x] **Atomic Infrastructure**: Micro-module architecture implementation.
* [x] **Threaded Engine**: Stable `RequestPool` and synchronous network core.
* [x] **Provider Normalization**: `Converter` engine with JSON-based adaptation.
* [x] **Fundamental TUI**: Interactive `DecisionPanel` and `LoadingBar`.
* [x] **Portable Snapshot**: `file_convg` protocol for directory-to-text serialization.

---

### v0.2.x (Framework Stability & Refinement)
* **Retry Intelligence**: Implementation of exponential backoff and jitter for API rate-limit resilience.
* **Proxy Orchestration**: Built-in support for proxy rotation within the `Request` lifecycle.
* **TUI Configuration Editor**: A terminal-based GUI to edit `sys_conf` and `user_conf` without manual JSON editing.
* **Enhanced Integrity Checker**: Adding dynamic file repair capabilities and environment dependency auto-validation.

---

### v0.5.x (Extensibility & Integration)
* **Plugin Architecture**: Designing a standard interface to allow users to drop custom `run_lib` modules into the runtime without modifying the framework core.
* **Stub Automation**: Tools to help maintain `.pyi` files during rapid framework development.
* **Standardized API Wrapper**: Pre-configured JSON mappings for all Top 10 LLM providers (Anthropic, DeepSeek, Mistral, etc.).
* **[Optional/Non-Essential] Async Adapter**: A secondary `AsyncRequest` class (based on `httpx` or `aiohttp`) for specific high-concurrency needs, kept strictly separate from the threaded core.

---

### v1.0.0 (The Mature SDK)
* **Framework Dashboard**: A localized GUI (using the `src/GUI` folder) purely for **monitoring framework health**, managing configs, and visual debugging—**not** for end-user chat.
* **Self-Contained Packaging**: Official scripts/templates to package the entire BrainBridge environment into a single, portable binary (`.exe` / `.elf`) for deployment as a backend service.
* **LTS Documentation**: Completion of the comprehensive Wiki and API reference for long-term framework stability.

---

### 🚀 Future Vision
Beyond v1.0, BrainBridge will remain in "Maintenance Mode," focusing on keeping up with new LLM API standards and maintaining the highest code quality, while the real innovation happens in the **Applications** built on top of this bridge.
