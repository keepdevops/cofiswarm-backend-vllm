# cofiswarm-backend-vllm

Go library that implements Cofiswarm’s `InferenceBackend` contract against a vLLM OpenAI-compatible HTTP endpoint.

## What it does

`pkg/vllm` provides a `Backend` type that talks to one shared vLLM (or Docker Model Runner) server over HTTP:

- **`GenerateStream`** — `POST /v1/chat/completions` with `stream: true`, emits content deltas then a final `Done` chunk
- **`Embed`** — `POST /v1/embeddings`, one `[]float32` vector per input text
- **`Health`** — `GET /health` at the server root (not under `/v1`)
- **`Close`** — no-op (`http.Client` needs no teardown)

vLLM-specific behavior vs the llama/MLX peers:

- Every request **requires a `model` field**; `GenerateStream` / `Embed` return an error if `Model` is empty
- Requests send `Authorization: Bearer <APIKey>` (default key is the stack placeholder `"EMPTY"`)
- One shared server is assumed (default `127.0.0.1:12434`)

This repo is a **library only** — there is no `main` package or CLI. A larger Cofiswarm Go app imports the module and constructs a `Backend`.

## Part of Cofiswarm

Self-supporting Go module used by the larger Cofiswarm application. Peer of [`cofiswarm-backend-mlx`](https://github.com/keepdevops/cofiswarm-backend-mlx) and [`cofiswarm-backend-llama`](https://github.com/keepdevops/cofiswarm-backend-llama); contract types come from [`cofiswarm-backend-sdk`](https://github.com/keepdevops/cofiswarm-backend-sdk).

**Part of Cofiswarm:** https://keepdevops.github.io/cofiswarm-desktop/

Author: Bret Kuhne, Coficube LLC.

## Requirements

- Go **1.25.0** or newer (see `go.mod`)
- Network access to fetch `github.com/keepdevops/cofiswarm-backend-sdk`
- A running OpenAI-compatible vLLM endpoint only if you call it for real; unit tests use `httptest` and do not need vLLM

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-backend-vllm.git
cd cofiswarm-backend-vllm
go build ./...
```

As a dependency of another module:

```bash
go get github.com/keepdevops/cofiswarm-backend-vllm@latest
```

## Usage

Construct a backend and call the contract methods:

```go
package main

import (
	"context"
	"fmt"

	"github.com/keepdevops/cofiswarm-backend-sdk/pkg/backend"
	"github.com/keepdevops/cofiswarm-backend-vllm/pkg/vllm"
)

func main() {
	b := vllm.NewBackend(
		"127.0.0.1",
		vllm.DefaultPort, // 12434
		"Qwen2.5-7B",     // required by vLLM
		"scout",
		"You are Scout.",
		64,
		0.2,
	)
	defer b.Close()

	// Optional: override the default API key ("EMPTY")
	// b.APIKey = "your-key"

	h := b.Health(context.Background())
	fmt.Printf("health: ok=%v detail=%s\n", h.OK, h.Detail)

	_ = b.GenerateStream(context.Background(),
		backend.GenerateRequest{Prompt: "rate this change"},
		func(c backend.TokenChunk) error {
			if c.Done {
				return nil
			}
			fmt.Print(c.Text)
			return nil
		})
}
```

### Tests and layout check (verified)

```bash
go test ./...
make test
./test/scripts/assert-layout.sh backend-vllm
```

`make test` runs the XDG-shaped sandbox layout assert and `go test ./...`. All five package tests (`GenerateStream`, no-model guard, emit abort, `Embed`, `Health`) pass against an `httptest` mock; they do not start vLLM.

## Configuration

There is **no config file loader** in this repo. Behavior is set on the `Backend` struct / `NewBackend` arguments:

| Field / constant | Default | Notes |
| --- | --- | --- |
| `Host` | `127.0.0.1` | empty string → default |
| `Port` | `12434` (`DefaultPort`) | `0` → default |
| `Model` | _(required)_ | empty → error from `GenerateStream` / `Embed` |
| `APIKey` | `"EMPTY"` (`DefaultAPIKey`) | set via field after `NewBackend`; not a constructor arg |
| `MaxTokens` | `512` (`backend.DefaultMaxTokens`) | `<= 0` in `NewBackend` → default |
| `Temperature` | `0.2` | `0` in `NewBackend` → `0.2` |
| HTTP client timeout | 300s | stream requests |
| Health timeout | 5s | separate short-lived client |

The library reads **no** config, state, or log paths of its own. `test/standalone/` holds an XDG-shaped sandbox (`config/`, `share/`, `state/`, plus `opt/` and `run/`) for layout checks; `test/scripts/env.sh` exports `XDG_*` and `COFISWARM_*` roots for potential integration tests.

## Status / limitations

- **Library, not a service.** It does not start, stop, or configure vLLM; the endpoint must already be up.
- **No live vLLM integration tests** in-repo — coverage is mock HTTP only.
- **`NewBackend` always assigns `APIKey: DefaultAPIKey`**; change `b.APIKey` afterward for a real key.
- **`temperature == 0` / `maxTokens <= 0` in `NewBackend` are treated as “use defaults”**, so you cannot pass a true zero temperature through the constructor alone.
- Request JSON marshal errors are ignored (`body, _ := json.Marshal(...)`).
- Malformed SSE frames in a stream are skipped silently.
- `test/scripts/env.sh` is present but unused by any test in this tree.
- No GitHub Actions workflow ships with the repo (previously removed).

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
