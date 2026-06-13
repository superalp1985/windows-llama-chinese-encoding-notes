# Windows llama.cpp Chinese Encoding Notes

This document records the encoding approach used by this project to avoid Chinese text corruption on Windows when talking to a local `llama-server`.

## Problem

On Windows, Chinese prompts can become question marks before they reach the model:

```text
请把这句话翻译成英文 -> ???????????
```

This usually happens before inference. The model, tokenizer, or GGUF file may be fine; the prompt has already been damaged by one of the local text transport layers.

Risky paths include:

- passing Chinese text through `cmd.exe` / `.bat`
- putting the prompt directly in command-line arguments
- relying on console code pages
- using temporary text files without explicit UTF-8
- subprocess stdin/stdout without explicit encoding

Once Chinese text has been converted to `?`, the loss is irreversible.

## Project Approach

Use:

- `llama-server` as a local HTTP service
- JSON request body
- `json.dumps(..., ensure_ascii=True)`
- ASCII bytes for the HTTP body
- UTF-8 environment and file I/O for the Python side

Example:

```python
import json
import requests

payload = {
    "prompt": "请把这句话翻译成英文",
    "temperature": 0.2,
    "n_predict": 256,
}

body = json.dumps(payload, ensure_ascii=True).encode("ascii")

response = requests.post(
    "http://127.0.0.1:18080/completion",
    data=body,
    headers={"Content-Type": "application/json; charset=utf-8"},
    timeout=120,
)
response.raise_for_status()
```

`ensure_ascii=True` converts non-ASCII characters to JSON Unicode escapes:

```json
{
  "prompt": "\u8bf7\u628a\u8fd9\u53e5\u8bdd\u7ffb\u8bd1\u6210\u82f1\u6587"
}
```

The transport bytes are ASCII-only. ASCII bytes are stable across Windows ANSI code pages, UTF-8, GBK, and other common encodings. The JSON parser inside the server reconstructs the original Unicode string from `\uXXXX` escapes.

## Why This Works

Unsafe path:

```text
Chinese text -> shell / argv / stdin / file -> Windows code page -> server
```

Safe path:

```text
Chinese text -> JSON \uXXXX escapes -> ASCII bytes -> HTTP body -> JSON parser -> Unicode
```

The safe path avoids sending raw Chinese bytes through ambiguous Windows text channels.

## UTF-8 Environment

The HTTP request body is ASCII-safe, but the Python app should still force UTF-8 for logs, subprocesses, and file I/O:

```python
import os

env = os.environ.copy()
env["PYTHONUTF8"] = "1"
env["PYTHONIOENCODING"] = "utf-8"
```

When reading or writing files:

```python
with open(path, "r", encoding="utf-8") as f:
    data = f.read()

with open(path, "w", encoding="utf-8") as f:
    f.write(text)
```

## Recommended Rules

- Start `llama-server` once and keep it alive.
- Do not pass Chinese prompts through command-line arguments.
- Do not rely on `.bat` / `cmd.exe` for Chinese prompt transport.
- Use HTTP POST for inference requests.
- Serialize JSON with `ensure_ascii=True`.
- Send `body.encode("ascii")`.
- Set `Content-Type: application/json; charset=utf-8`.
- Use explicit UTF-8 for all local files and logs.

## Minimal Helper

```python
import json
import requests


def post_llama_completion(url: str, payload: dict, timeout: int = 120) -> dict:
    body = json.dumps(payload, ensure_ascii=True).encode("ascii")
    response = requests.post(
        url,
        data=body,
        headers={"Content-Type": "application/json; charset=utf-8"},
        timeout=timeout,
    )
    response.raise_for_status()
    return response.json()
```

## Reproduction Script

This repository also includes a standalone reproduction script:

```text
examples/windows_llama_encoding_repro.py
```

Show the difference between unsafe raw UTF-8 JSON and ASCII-safe JSON:

```bash
python examples/windows_llama_encoding_repro.py show
```

If `llama-server` is already running with an OpenAI-compatible endpoint, send a safe request:

```bash
python examples/windows_llama_encoding_repro.py post --url http://127.0.0.1:18080/v1/chat/completions
```

The script demonstrates:

- simulated ANSI replacement loss
- simulated GBK bytes decoded as UTF-8
- raw UTF-8 JSON with `ensure_ascii=False`
- ASCII-only JSON with `ensure_ascii=True`
- a safe HTTP POST request body

## Takeaway

For local Chinese LLM applications on Windows, the most robust fix is not to fight the active ANSI code page. Avoid it.

Use HTTP plus ASCII-safe JSON. Let the JSON parser reconstruct Unicode inside the model server.
