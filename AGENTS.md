# Agent Instructions

This is a Blood package (`package.blood` + `.blood` files) implementing a multi-provider AI SDK over Blood's `pkg/http` and `std.json`.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test`, and `bandage --fail-on warn` after edits (both `blood` commands auto-sync disk).
- Run `blood lint` on edited files and resolve warnings and applicable advice; keep touched functions within `bandage` complexity limits (`bandage complexity`). Never silence real findings with `blood-lint.json` allow lists or unjustified `bandage-ignore-next-line` comments.
- Keep tests offline using `http.Client.Stub` so no test requires network access.
- **Scope & stdlib first:** Check `blood guide packages`, `std.sig`, and `pkg.sig` before writing helpers — never duplicate official Blood primitives (`html`, `std.Redacted`, `std.enc`, `std.url`, `std.bytes` SIMD), and keep test-only or optional tooling in separate `pkg/*` workspace members (`test_deps`).
- **Orthogonal, immediate-mode APIs:** Keep one primary verb per operation — let Blood carry the semantics (`mut buf`, defaulted `options = ...` with struct labels, `Vec.push`, `linear` frame tokens) instead of adding single-field wrappers, preset variants, or intermediate trees/buffers that force double passes.

## Testing Policy (Behavior, Red-Proofing & Anti-Theater)

### What to Test (High Signal)

- **Public contracts & observable outcomes:** Assert parsed wire JSON payloads, auth/protocol headers, state transitions, resource invariants (e.g., `http.ClientStubCtrl.open_body_count() == 0`), and `std.sys.Clock.Test` timing.
- **Boundaries & failure modes first:** Pre-flight validation with zero downstream I/O, retry recovery and exhaustion, pre-header stream retry, mid-stream `BodyErr`, cancellation, context overflow, fallback eligibility, and malformed responses.
- **Invariants & round-trips:** Message normalization, probability clamping, schema stripping, and JSON extraction exercised through public APIs; use `blood test --fuzz` where applicable.

### Red-Proofing (Mandatory)

- **Bug fixes:** Write a failing test reproducing the exact bug (**RED**) before fixing the code (**GREEN**).
- **New behavior:** Red-proof every non-trivial test by verifying that a targeted fault or mutation in production code would cause the test to fail.
- Never weaken, loosen, or delete assertions to make a test pass.

### Forbidden (Test Theater / Low Signal)

- No cosmetic unit tests of trivial getters, struct defaults, constants, `@derive` macros, or compiler-enforced types.
- No mock-echo tests that only verify a mock returns what was injected into it.
- No implementation mirroring: call public APIs (`generate_text`, `stream_text`, `generate_object`, `run_tools`, `decide`, `Model.*`) instead of calling private/internal helpers (`retry.*`, `*.encode_request`, `*.decode_response`, `extract_json_payload`) directly.
- No shallow assertions (`is_ok`, `len > 0`, or loose `.contains(...)` on JSON bodies — parse JSON structurally via `std.json.Value.parse`).
- No bucket tests (`"misc"`, `"gap fixes: ..."`); name each test after the contract or failure mode it enforces.

### Offline Tooling

- Use `Ai.Stub` for high-level orchestration tests and `http.Client.Stub`, `std.sys.Clock.Test`, and `std.sys.Env.Fixed` for wire, streaming, retry, and env-resolution tests.

## Compatibility Workarounds

- Isolate temporary Blood-toolchain or `pkg/http` workarounds strictly in `src/compat_*.blood`; never leak them into `src/service.blood`, `src/client.blood`, or `src/transport.blood`.
- Annotate every workaround with a `BLOOD_COMPAT_WORKAROUND(<version>)` header stating the upstream blocker, a caller kill-switch (if applicable), and the sunset condition.
- On Blood toolchain upgrades, search for `BLOOD_COMPAT_WORKAROUND` and check whether `src/compat_stream_http.blood` (`HttpTransport`, Blood `0.0.28`) can collapse to a pass-through once upstream `anomalyco/blood` resolves the remaining `worker_violation` in `http:http.bound_server_turn` (`server/server.blood:620:38`, `Ticker.on_tick`) when `http.Client.Reactor` runs in threaded hosts and marks `http.Tls` (`tls_service.blood:95`) `shareable`.

## Language Convention

- All code, identifiers, filenames, comments, and documentation must be in **English**.

## Where Docs Live

- `README.md` = setup, providers, features, and usage (only existing doc page)

Use the repo's exact filename and only pages that exist. Update the page that already owns the fact; create a new page only when no existing page can own it.
