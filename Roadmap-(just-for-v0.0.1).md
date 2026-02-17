## 📄 Page 10: Roadmap

# Project Roadmap

BrainBridge is evolving. Here is the vision for v1.0.

### v0.1.0 (Current: Alpha)
* [x] Atomic Module Architecture (<2kb focus).
* [x] Basic Threaded Networking.
* [x] OpenAI/Universal Converter.
* [x] TUI & File Convergence.

### v0.2.0 (The Stability Update)
* [ ] **Retry Logic 2.0**: Exponential backoff for API rate limits.
* [ ] **Proxy Manager**: Auto-rotation of proxies for heavy scraping tasks.
* [ ] **Config GUI**: A simple TUI to edit JSON configs without opening files.

### v0.5.0 (The Bridge)
* [ ] **Async Adapter**: An optional `AsyncRequest` class (using `aiohttp`) for high-concurrency users, living alongside the threaded core.
* [ ] **Plugin System**: Allow dropping new `run_lib` modules without modifying core code.

### v1.0.0 (The Product)
* [ ] **Full GUI**: A Pyside/Tkinter dashboard (visualizing the `GUI` folder placeholder).
* [ ] **Binary Build**: A script to compile the self-contained environment into a single `.exe` / ELF binary.
