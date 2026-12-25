# aiconnect.blood

A GoAI-inspired multi-provider AI SDK written in **Blood** (`anomalyco/blood` v0.0.22), built over Blood's first-party `pkg/http` and `std.json`.

## Providers

| Provider | Enum | Wire format | Default env var |
| --- | --- | --- | --- |
| OpenAI | `ProviderKind.OpenAI` | `/v1/chat/completions` (SSE) | `OPENAI_API_KEY` |
| Anthropic | `ProviderKind.Anthropic` | `/v1/messages` (SSE) | `ANTHROPIC_API_KEY` |
| Google Gemini | `ProviderKind.Google` | `generateContent` / `streamGenerateContent?alt=sse` | `GEMINI_API_KEY` |
| OpenRouter | `ProviderKind.OpenRouter` | OpenAI-compatible `/api/v1/chat/completions` | `OPENROUTER_API_KEY` |
| Ollama | `ProviderKind.Ollama` | Native `/api/chat` (NDJSON) | `OLLAMA_HOST` |
| Compat / Gateway | `ProviderKind.Compat` | Generic OpenAI-compatible (e.g. `new-api`, vLLM, llama.cpp, LM Studio) | `COMPAT_API_KEY` |

## Features

- **`generate_text`** — unified chat completion across all 6 providers with system prompts, temperature, max tokens, tools, reasoning effort, and retry/backoff.
- **`stream_text`** — SSE and NDJSON streaming parsed into typed `StreamEvent` deltas (`TextDelta`, `ReasoningDelta`, `ToolCallDelta`, `Usage`, `Done`, `Error`).
- **`generate_object<T: std.Json>`** — structured JSON output with markdown code-fence stripping, balanced object extraction, and automatic 1-shot repair retry.
- **`decide`** — multi-protocol semantic decision triage (`gemini-decisions`, `openai-json`, `systemone`, `openai-decisions`, `simple-jev`) returning normalized probabilities in `[0.0, 1.0]`, 6 s fail-fast timeout, bounded single retry (`<= 1.2 s`), and fallback provider support.
- **Retry / Backoff** — classifies `429`, `502`, `503`, `504`, and capacity error messages with bounded `Retry-After` parsing and exponential backoff.
- **Offline Testing** — all calls use Blood's `http.Client` service, so every test runs cleanly against `http.Client.Stub` without network access.

## Usage

```blood
Dep {
    name: "aiconnect"
    source: .Git { url: "https://github.com/calionauta/aiconnect.blood.git", tag: "v0.1.0" }
}
```

```blood
let cfg = aiconnect.ClientConfig.openai(api_key, "gpt-4o-mini")
let req = aiconnect.GenerateRequest.user("Hello from Blood!")
    .with_system("Respond concisely.")
let resp = aiconnect.generate_text(cfg, req)?
```

## Check & test

```sh
blood check && blood test
```

## License

MIT
