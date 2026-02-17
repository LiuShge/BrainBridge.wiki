## 📄 Page 7: Advanced Configuration

# Advanced Configuration

> **Path**: `src/public/static_lib/information/config/`

BrainBridge uses a **Data-Driven Architecture**. Adding support for a new LLM provider (e.g., a local Ollama instance or a new DeepSeek model) usually requires **zero code changes**—just JSON edits.

### 1. `base_arg_match.json` (The Rosetta Stone)
This file defines the **BrainBridge Dialect**. It tells the system which arguments are "Standard".

```json
{
"based_args": [
"messages",
"model",
"stream",
"temperature",
"max_tokens"
],
"openai": {
"input": {
"messages": "messages",
"max_tokens": "max_tokens"
},
"output": {
"response_text": "choices/0/message/content"
}
}
}
```
* **`input`**: Maps your internal key (left) to the provider's API key (right).
* **`output`**: Defines the JSON path to extract the answer from the response.

### 2. `escape_table.json` (The Type Guard)
This file defines **Validation Rules**.

```json
{
"openai": {
"input": {
"model": "str",
"messages": "list",
"temperature": "float|int",
"stream": "bool"
}
}
}
```
* **Rule**: If you try to pass `temperature="hot"` (string) to OpenAI, the `Converter` will check this table, see it requires `float|int`, and raise a `ValueError` **locally**. This saves API calls and network latency.

### 3. Adding a Custom Provider (e.g., Localhost)
To add a local model running on port 8000:

1. Open `base_arg_match.json`.
2. Add a generic entry:
```json
"local_llm": {
"input": { "messages": "prompt", "model": "model_name" }
}
```
3. Open `escape_table.json` and add type rules.
4. Usage: `Converter(provider="local_llm", ...)`
