## 📄 Page 4: Module: Converter

# The Converter (`provider_converter`)

> **Path**: `src/public/run_lib/provider_converter/`
> **Config**: `src/public/static_lib/information/config/`

The Middleware that makes your code "Provider Agnostic".

### Understanding the Logic
1. **Input**: You provide standardized arguments (BrainBridge Dialect).
2. **Config**: `escape_table.json` defines how to map these to OpenAI/Claude/etc.
3. **Output**: A clean dictionary ready to be passed to `req.post(json=...)`.

### Usage Example

```python
from public.run_lib.provider_converter.converter import Converter

try:
# 1. Initialize Converter for a specific provider
# It validates types immediately!
conv = Converter(
provider="openai",
model="gpt-4",
messages=[{"role": "user", "content": "Hello World"}],
stream=True
)

# 2. Get the processed payload
payload = conv.information

# 3. (Optional) Check what happened
print(f"Target Provider: {conv.provider}")
print(f"Mapped Payload: {payload}")

except ValueError as e:
print(f"Validation Error: {e}")
# e.g., "Missing essential arg: 'messages'"
```