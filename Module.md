## 📄 Page 3: Module: Network Layer

# Network Layer (`requests_core`)

> **Path**: `src/public/run_lib/requests_core/`
> **Status**: Stable (Threaded)

The network engine is built on `requests` but enhanced with a `RequestPool` for concurrency and a custom parser for Server-Sent Events (SSE).

### 1. Basic Request with Logging
BrainBridge automatically logs request lifecycle events if enabled.

```python
from public.run_lib.requests_core.request_core import Request

# Initialize with logging enabled
# logs will be stored in memory (req.logs)
req = Request(enable_logging=True, timeout=10)

try:
response = req.get("https://httpbin.org/get")
print(f"Status: {response.status_code}")
print(f"Logs: {req.logs}")
except Exception as e:
print(f"Request Failed: {e}")
```

### 2. Handling SSE Streams (LLM Typing Effect)
This is critical for AI responses. We use a generator to yield data chunks.

```python
# Assuming you have an OpenAI-compatible endpoint
url = "https://api.deepseek.com/v1/chat/completions"
headers = {"Authorization": "Bearer YOUR_KEY"}
payload = {
"model": "deepseek-chat",
"messages": [{"role": "user", "content": "Hello"}],
"stream": True
}

print("Stream started...")
# Method defaults to POST for most AI providers, but can be configured
for event in req.request_sse(method="POST", url=url, json=payload, headers=headers):
# event structure: {'id': '...', 'event': '...', 'data': '...'}
chunk = event.get('data', '')
if chunk != "[DONE]":
print(chunk, end="", flush=True)
```

### 3. Threaded Batch Requests
Execute multiple requests in parallel without `async/await`.

```python
from public.run_lib.requests_core.thread_requests.thread_requests import RequestPool, RequestTask

# Define tasks
tasks = [
RequestTask(task_id="1", method="get", urls=("https://httpbin.org/get",)),
RequestTask(task_id="2", method="get", urls=("https://www.google.com",))
]

# Execute
pool = RequestPool(req_instance=req)
results = pool.execute_all(tasks)

for res in results:
print(f"Task {res.task_id}: Success={res.success}")
```
