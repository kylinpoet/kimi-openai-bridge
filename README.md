# SSE Chat Repro (Safe Version)

This project provides a minimal, legal replay client for:
- chat request initiation
- stream response parsing (SSE or Connect stream)

It does not include key-generation reverse engineering, encryption bypass, or anti-abuse bypass logic.

## Playwright Catch Package

Use Playwright to send one message and capture the real chat request package:

```bash
uv run python scripts/catch_package.py \
  --prompt "请只回复：收到（抓包测试）"
```

If cookies are not enough, use interactive login once and persist storage state:

```bash
uv run python scripts/catch_package.py \
  --interactive-login \
  --prompt "请只回复：收到（抓包测试）"
```

This stores login state at `capture/storage_state.json` for later runs.

Output files:
- `capture/chat_capture.json`: request/response capture timeline
- `capture/last_chat_request.json`: last chat request with `url`, `headers`, `post_data`

Then replay captured request with Python:

```bash
uv run python scripts/replay_chat.py --backend httpx
```

or

```bash
uv run python scripts/replay_chat.py --backend curl_cffi
```

## Install

```bash
uv sync
```

## Run with `httpx`

```bash
uv run python main.py \
  --backend httpx \
  --endpoint "https://your-authorized-target.example/api/chat" \
  --prompt "hello" \
  --model "your-model"
```

## Run with `curl_cffi`

```bash
uv run python main.py \
  --backend curl_cffi \
  --endpoint "https://your-authorized-target.example/api/chat" \
  --prompt "hello"
```

## Optional: API key from env

Default env var is `API_KEY`:

```bash
$env:API_KEY="your_token_here"
```

You can change the env var name:

```bash
uv run python main.py ... --api-key-env KIMI_API_KEY
```

## Optional: use `cookies.json`

If you have browser-exported cookies in JSON array format:

```bash
uv run python main.py ... --cookies-file cookies.json
```

The script auto-selects cookies by endpoint domain and adds them to `Cookie` header.

## Optional: custom payload

If your endpoint needs a different request body, create a JSON file and pass:

```bash
uv run python main.py ... --payload-file payload.json
```
