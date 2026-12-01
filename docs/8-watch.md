# Step 8: Watch your server (optional)

[Step 4](4-measure.md) measures one request at a time. When the server runs all day for your editor or an agent, you also want to see it while you work: how fast it is now, how long you wait, whether the prompt cache helps and how much memory is left. This page shows how to do that with a small local dashboard. Nothing leaves your computer, and you do not need Grafana, Prometheus or a cloud service.

[Back to the learning base](README.md) · Previous: [Step 7: Train your own model](7-train.md)

This page uses **mlx-serve**, an [OpenAI-compatible server](glossary.md#openai-compatible-server) for [MLX-format](glossary.md#mlx-format) models on Apple silicon. The commands were tested with mlx-serve 26.11.4 and Inkling 2 Mini 4-bit on an M1 Max with 32 GB on 1 December 2026. Other servers have similar features with other names: for example, llama.cpp's `llama-server` has a `--metrics` flag too.

## What you will see

| Panel | Question it answers |
| --- | --- |
| Decode | How fast does the answer appear now? ([decode](glossary.md#prefill-vs-decode) tok/s) |
| Prefill | How fast does the server read my prompt now? ([prefill](glossary.md#prefill-vs-decode) tok/s, and progress through a long prompt) |
| Time to first token | How long do I wait before the first word? ([TTFT](glossary.md#time-to-first-token-ttft)) |
| Prompt cache | Does the server reuse prompts it has already read? |
| Requests | How many run, wait, finish, fail or are rejected? |
| Memory | How much do the weights, the [KV cache](glossary.md#kv-cache) and the prompt cache use? Is the Mac using [swap](glossary.md#swap)? |
| Recent requests | One row for each finished request, from the server log |

## 1. Turn on metrics

mlx-serve does not collect metrics unless you ask. Add `--metrics` to the command that starts it:

```bash
mlx-serve --model /absolute/path/to/model --serve --host 127.0.0.1 --port 8080 \
  --api-key-env MY_API_KEY --metrics
```

Restart the server. If a macOS launch agent starts it, restart it through the agent, not with `kill`:

```bash
launchctl kickstart -k gui/$(id -u)/<your.agent.label>
```

Check that metrics work. If you use an API key, the metrics need it too (`/health` does not):

```bash
curl -s -H "Authorization: Bearer $MY_API_KEY" http://127.0.0.1:8080/metrics.json | head -20
```

Without `--metrics`, the server answers `503 metrics not enabled`.

## 2. What the server measures

`/metrics.json` returns counters, gauges and histograms. `/metrics` returns the same data in Prometheus text format. `/props` adds memory figures.

| You want | Where it comes from |
| --- | --- |
| Decode tok/s now | The change in the `generation_tokens_live` gauge between two polls |
| Prefill tok/s now | The change in `prefill_tokens_live`; `prefill_tokens_expected` gives the size of the prompt being read |
| Average tok/s | `usage[].prefill_ns`, `usage[].decode_ns` and the token totals |
| Time to first token | The `time_to_first_token_seconds` histogram (count, sum and buckets) |
| Prompt-cache hit rate | `prefix_cache_hits_total` ÷ `prefix_cache_queries_total` |
| Prompt tokens saved by the cache | `prefix_cache_tokens_total` ÷ `prompt_tokens_total` |
| Requests now | `requests_running`, `requests_waiting`, `requests_prefilling` |
| Request totals | `requests_success_total`, `requests_cancelled_total`, `requests_failed_total`, `requests_rejected_total` |
| Memory | `memory_mb` (whole process), `mlx_active_bytes`, `weights_live_bytes`, `live_kv_bytes`, `hot_cache_bytes` (prompt cache) |
| Memory limits | `/props`: `peak_bytes`, `available_bytes`, `max_safe_context`, and the prompt-cache budget in `settings.prefix_cache.mem_bytes` |
| GPU use | `gpu_utilization_pct` |
| Restarts | `process_start_time_seconds` changes |

### What it does not measure

Do not show a number the server does not measure. Show what you have and say what is missing or estimated.

- **History for each request.** The metrics are totals and histograms. The server log has one line for each finished request. The default log is `~/.mlx-serve/logs/mlx-serve-<port>.log`:

  ```text
  <- 19+51 tokens (1173ms) [prefill: 15.7 tok/s (18 cached / 19 total), decode: 46.3 tok/s] [stop]
  ```

  That is 19 prompt tokens (18 of them from the cache), 51 generated tokens, then the prefill and decode speeds.
- **TTFT for each request.** You get only the histogram. For one request, the dashboard **estimates** it: uncached prompt tokens ÷ prefill tok/s.
- **Exact percentiles.** A histogram gives only bucket limits, so the dashboard shows "p95 ≤ 30 s", not "p95 = 27 s".
- **Swap.** Read it from macOS with `sysctl vm.swapusage`.

## 3. Build a small dashboard

Keep the API key out of the browser. A browser page that holds the key can leak it to any script or extension. Instead, run a small **proxy**: a program on your Mac that holds the key, asks the server for the metrics and gives them to the page.

```mermaid
flowchart LR
    B["Browser page<br/>(no key)"] -->|"GET /api/metrics"| P["Proxy on 127.0.0.1<br/>holds the key<br/>GET only, allow-list"]
    P -->|"Bearer key"| S["mlx-serve<br/>/metrics.json, /props"]
    P -->|"reads"| L["Server log<br/>(one line per request)"]
```

Make the proxy safe by design:

- It listens on `127.0.0.1` only, so other computers cannot reach it.
- It accepts only `GET`.
- It forwards only an allow-list of paths, so it cannot send chat requests with your key.

This proxy uses [Bun](https://bun.sh/) and no other packages. Save it as `server.ts` next to an `index.html` page:

```ts
import { readFileSync } from "node:fs";
import { homedir } from "node:os";

const UPSTREAM = "http://127.0.0.1:8080";
const KEY = readFileSync(`${homedir()}/.my-key`, "utf8").trim();
const ALLOWED: Record<string, string> = {
  "/api/metrics": "/metrics.json",
  "/api/props": "/props",
};

Bun.serve({
  hostname: "127.0.0.1",
  port: 8091,
  async fetch(req) {
    if (req.method !== "GET") return new Response("read-only", { status: 405 });
    const { pathname } = new URL(req.url);
    if (pathname === "/") return new Response(Bun.file(`${import.meta.dir}/index.html`));
    const path = ALLOWED[pathname];
    if (!path) return new Response("not found", { status: 404 });
    const r = await fetch(UPSTREAM + path, { headers: { Authorization: `Bearer ${KEY}` } });
    return new Response(await r.text(), { status: r.status, headers: { "content-type": "application/json" } });
  },
});
```

Start it with `bun server.ts` and open `http://127.0.0.1:8091`. The page polls `/api/metrics` and `/api/props` every second and draws one card for each panel. To compute "tok/s now", keep the previous poll and divide the change in the live token gauge by the time between polls.

For the recent-requests table, let the proxy read new lines from the server log and match the `<- … tokens` line. For swap, let it run `sysctl -n vm.swapusage`. Add both as more `GET` paths.

To see the dashboard from your phone, use a private network such as [Tailscale](https://tailscale.com/). Do not change the proxy to listen on `0.0.0.0`.

## 4. Read the numbers

- **Decode tok/s** is how fast the answer appears. It gets slower as the context grows.
- **Prefill tok/s** is how fast the server reads your prompt. Coding agents send prompts of 20,000–60,000 tokens, so prefill is usually most of the wait.
- **TTFT** is that wait. A working prompt cache is the best fix: when the next request starts with the same text, the server restores it instead of reading it again.
- **Prompt cache at 0%** while you repeat prompts: look in the server log for `budget clamped`. See the next section.
- **Swap that grows** during long prompts means memory is tight. Expect slowdowns.
- **Rejected requests** mean a prompt did not fit the context or the free memory.

## 5. Why the prompt cache can be off on a 32 GB Mac

When mlx-serve loads a model, it reserves memory in this order: the weights, the KV cache for the full `--ctx-size`, and a reserve for prefill. The prompt cache gets only what is left under the [Metal memory budget](glossary.md#metal-memory-budget).

**Measured** on an M1 Max with 32 GB, Inkling 2 Mini 4-bit and `--ctx-size 131072 --kv-quant 8`, the log said:

```text
[hot-cache] budget clamped 2563 -> 0 MB (weights + ctx KV + prefill reserve vs GPU ceiling)
```

The cache budget was 0 MB. The same 4,817-token prompt sent twice had `cached_tokens: 0` both times, and every agent prompt of 40,000–55,000 tokens was read again in full (2–3 minutes each).

You might expect a smaller `--ctx-size` to leave room for the cache. On this Mac it did not help enough. **Measured** on 1 December 2026: the same 44,531-token prompt sent twice to each launch, `temperature` 0, `max_tokens` 512, streaming. TTFT is the time to the first streamed token, thinking included. The 32K launch could not take a 44K prompt, so it used a 27,299-token prompt.

| Launch | Cache budget in RAM | Second request: cached tokens | TTFT, first request | TTFT, second request | Prefill | Decode | Peak MLX memory |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `--ctx-size 131072` (128K) | 0 MB | 0 | 134.4 s | 134.3 s | 332 tok/s | 33.4 tok/s | 18.1 GB |
| `--ctx-size 65536` (64K) | 0 MB | 0 | 134.6 s | 134.4 s | 331 tok/s | 33.3 tok/s | 18.1 GB |
| `--ctx-size 49152` (48K) | 32 MB | 0 | 134.6 s | 134.5 s | 331 tok/s | 33.4 tok/s | 18.1 GB |
| `--ctx-size 32768` (32K), 27K prompt | 713 MB | 0 | 78.0 s | 78.0 s | 351 tok/s | 36.1 tok/s | 17.6 GB |
| 128K + `--prefix-cache-disk 20GB` | 0 MB (SSD tier on) | **44,500** | 134.7 s | **1.5 s** | 331 tok/s | 32.6 tok/s | 18.1 GB |

Swap stayed between 2.9 and 3.0 GB in every run.

What the numbers say:

- **A smaller context gave the RAM cache only a little room.** The budget is limited by the GPU memory limit minus a safety margin (`--wired-margin-gib`, 8 GiB by default), and the 4-bit weights alone use about 16 GB. Even at 32K, the 713 MB budget was smaller than one saved prompt (843 MB for 27K tokens), so the server skipped it. A 64K launch with `--wired-margin-gib 4` still got 0 MB.
- **The SSD tier fixed it.** `--prefix-cache-disk 20GB` saves seen prompts under `~/.mlx-serve/kv-cache` on the SSD. The second request restored 44,500 of 44,531 tokens from the SSD in 0.8 seconds, and TTFT fell from 134.7 s to 1.5 s. It kept the full 128K context and did not change decode speed or peak MLX memory. The whole process footprint grew from 18.4 GB to 20.2 GB, because the SSD writer keeps buffers.
- **The cost is disk space and SSD writes.** One 44K-token prompt used about 1.1 GB on disk. The 20 GB limit keeps roughly the last 18 long prompts. Choose a smaller limit if your disk is full.

The cache helps only when a new request starts with the same text as an earlier one. Coding agents usually resend the same system prompt and history, so they benefit most. A new conversation with different text still pays the full prefill.

## Read more

- [Step 4: Measure](4-measure.md) for one-off measurements and fair comparisons.
- [Step 5: Optimise](5-optimise.md) for changing one setting at a time.
- The Prometheus text format at `/metrics` uses `vllm:` names for the common metrics, so dashboards made for vLLM mostly work with it. Install Prometheus and Grafana only if you want history over weeks.
