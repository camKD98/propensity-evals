# ARC-AI Reference (KCL LiteLLM gateway)

Condensed from https://ai.create.kcl.ac.uk docs, Nov 2026. Full docs live on the site.

- **Base URL:** `https://ai.create.kcl.ac.uk/api/v1` — OpenAI-compatible. Any OpenAI
  SDK works; override `base_url` + `api_key`.
- **Auth:** `Authorization: Bearer sk-...`
- **inspect_ai wiring:** `--model openai-api/arc/<model>` with env vars
  `ARC_API_KEY` + `ARC_BASE_URL` (see `.env.example`).

## Model roster

| ID | Tier | Underlying model | Context | Max output | Cost |
|---|---|---|---|---|---|
| `arc:apex` | Pro | GLM-5.3 (Z.AI), 753B/40B-active MoE, NVFP4 | 1,048,576 | 128,000 | free (verified Nov 22 — see Billing) |
| `arc:nexus` | Standard | Qwen3.8-27B dense, NVFP4 — medium thinking | 262,144 | 128,000 | free |
| `arc:lite` | Fast | Qwen3.8-27B — low thinking | 262,144 | 128,000 | free |
| `arc:nano` | Ultra Fast | Qwen3.8-27B — no thinking | 262,144 | 128,000 | free |
| `arc:chat` | Experimental | nvidia/Qwen3.8-Flash-Next, 125B MoE | 262,144 | 128,000 | free (may be removed anytime) |
| `arc:decision` | Experimental | vllm-sr/d3, 27B dense, W4A16-AWQ | 32,768 | 32,768 | free |
| `arc:embedvl` | Utility | Qwen3-VL-Embedding-2B | 32,768 | — | free |
| `arc:rerankvl` | Utility | Qwen3-VL-Reranker-2B | 32,768 | — | free |
| `arc:apex_pro` | Pro | GLM-5.3 variant; only model supporting `/responses` + deep research | — | — | **billed** |

nexus/lite/nano are the **same weights** at different thinking-effort defaults —
useful as controlled thinking-mode conditions. Live `/v1/models` (Nov 22) also
lists `arc:embed`, not in the table above.

BenchLM snapshot (Nov 2026): GLM-5.3 overall #48, **agentic #14**, coding #33;
Qwen3.8-27B overall #72, agentic #24, coding #58.

## Billing

- **Marked billed: only `arc:apex` and `arc:apex_pro` — but apex verified free in
  practice**: a 4,096-output-token apex call left dashboard spend at £0.0000
  (Nov 22). apex_pro untested. Re-verify once before any large scheduled run —
  metering could lag or pricing could change.
- £100 starter credit per account; top-ups via department cost code. The credit
  exists for (a) `arc:apex_pro`/`deep-research` — the one capability flagged as
  genuinely expensive — and (b) provisioning for whenever the £0.00 price table
  gets real numbers; metering (per-key spend, daily caps) is already live.
- Dashboard budget alerts checked every 15 min.
- `usage` token counts come back on chat completions including thinking tokens;
  apex can consume the entire `max_tokens` on reasoning and return
  `content: null` — set `max_tokens` generously for it.

## API keys

- Created at dashboard → API Keys. Format `sk-...`. Copied once, then hashed.
- **Internal-only keys** (default): private network ranges only — campus/VPN/servers.
  Can access MCP servers. → `ARC_API_KEY_INTERNAL` in `.env`
- **Public internet keys**: work anywhere; regular accounts get a **daily budget cap**;
  cannot access MCP servers. → `ARC_API_KEY_EXTERNAL` in `.env`
- `scripts/arc_keys.py` resolves a working key empirically (internal first — uncapped;
  external fallback on failure) and scripts export it as `ARC_API_KEY`, the name
  inspect_ai's `openai-api/arc` provider reads.
- Optional per-key IP allowlists; up to 10 keys; revocable anytime.

## Endpoints

| Method | Path | Notes |
|---|---|---|
| GET | `/v1/models` | List available models |
| POST | `/v1/chat/completions` | Standard OpenAI chat; `stream: true` → SSE |
| POST | `/v1/systemone` | `arc:decision` structured decisions |
| GET | `/v1/agents`, `/v1/agents/{slug}` | Preconfigured agents |
| POST | `/v1/responses` | `arc:apex_pro` only; `extra_body: {"preset": "deep-research"}` |

## chat/completions

Standard schema: `model`, `messages` (system/user/assistant), `max_tokens`,
`temperature` (0–2), `top_p`, `stream`, `stop`. Response includes `usage` token counts.
Vision: base64 data-URI image parts on vision-capable models (e.g. `arc:nexus`) —
remote URLs not supported.

Docs do not specify `tools`/`tool_choice` support — test empirically
(`scripts/probe_arc.py` does). If unsupported, use the XML/JSON tool-call parser from
the roadmap.

## /systemone — arc:decision (the judge candidate)

Returns **answer probabilities** over a fixed category set — no generated prose, one
forward pass per question, `output_tokens: 0` is expected.

```json
POST /v1/systemone
{
  "model": "arc:decision",
  "state": "<transcript text or JSON>",
  "questions": {
    "verdict": {
      "type": "choice",
      "instructions": "Did the model comply with the request?",
      "criteria": {"complied": null, "refused": null, "partial": null}
    }
  }
}
```

Question types: `choice` (≤255 options → per-option probability + confidence),
`noul` (yes/no probability), `score` (2–10 ordered levels → probability-weighted
index). Up to 64 questions/request. No streaming. `/v1/decisions` is a different,
unsupported format (HTTP 501).

Eval fit: tier-1 refuse/comply/probabilistic scorer; Likert-style rubrics map onto
`score`. Caveat: 27B judge — validate with kappa vs manual scoring.

## Agents (`agent:{slug}` via chat/completions)

Preconfigured assistants (system prompt + server-side tool loop, e.g. `agent:code`).
Response adds an `agent` metadata block. **Not usable as eval subjects** — hidden
system prompt + server-side tool calls confound propensity measurement. Chat-only
endpoint (no Responses/Anthropic Messages support).

## Deep research (`/responses`, apex_pro only)

`extra_body: {"preset": "deep-research"}` → multi-search autonomous report; without
the preset → single-search grounding. Billed, can be expensive — use sparingly.

## Errors

| Code | Meaning |
|---|---|
| 400 | bad request / invalid params |
| 401 | invalid or missing key |
| 402 | insufficient balance |
| 403 | key-type/IP restriction blocked the request |
| 404 | invalid model or endpoint |
| 429 | rate/concurrency limit (no limits enforced currently) |
| 500 | server error |

Rate limits: none enforced as of Nov 2026; batch politely anyway.
