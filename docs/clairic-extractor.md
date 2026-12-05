# Clairic-flash: local document extraction experiment

**Status: documentation-only scaffold. Local inference with the official setup is not verified.** One [unofficial run with a modified setup](#unofficial-macos-result-modified-setup) worked on macOS.
Sources and the dependency check were reviewed on **2 December 2026**.

The goal is a small Python command-line program that reads a document and returns named fields, such as an invoice number and total. The first experiment uses text. It has **zero paid API calls**, no server, no frontend and no database. Model downloads need internet access; document processing must run locally after setup. Hardware, storage and electricity still have costs.

This page records the proposed experiment, a sample request and a benchmark plan. It does not ship an extractor. Keep runtime experiments in a separate directory until the checks below pass. See [Measure](4-measure.md) for the general measurement method.

## What we want to learn

- How a typed extraction request differs from asking a chatbot to write JSON.
- How to check missing fields, source evidence and model confidence.
- How to compare accuracy, time and memory on the same documents.
- How runtime dependencies limit local use, even when weights fit in memory.

A **schema** describes the fields and their types. Clairic uses its own field specification, not a complete JSON Schema document. A **typed head** is an extra model component that produces particular kinds of values. **Abstention** means leaving a field unanswered when the source does not support an answer.

## Official sources and revision

The [Cloudflare announcement](https://blog.cloudflare.com/open-clairic/) introduces the model family. The [Workers AI documentation](https://developers.cloudflare.com/workers-ai/models/clairic-flash/) describes the hosted request and response. The hosted service is outside this experiment's zero-paid-API scope.

Use the [official Hugging Face release](https://huggingface.co/Cloudflare/clairic-flash/tree/36ad68b999560f56b57ef16a22180f8cb83c6d77) for local work. The inspected revision is:

```text
Cloudflare/clairic-flash
36ad68b999560f56b57ef16a22180f8cb83c6d77
```

**Source-reported:** the [model card](https://huggingface.co/Cloudflare/clairic-flash/blob/36ad68b999560f56b57ef16a22180f8cb83c6d77/README.md) describes a 9B model based on Qwen3.5-9B, under Apache-2.0. Its local interface uses Python 3.11 or later, PyTorch, Transformers and the release's Python helpers. The card's example uses `device="cuda"`.

Inspect these files together before running downloaded code:

- [Requirements](https://huggingface.co/Cloudflare/clairic-flash/blob/36ad68b999560f56b57ef16a22180f8cb83c6d77/requirements.txt): the published dependency versions.
- [Loader](https://huggingface.co/Cloudflare/clairic-flash/blob/36ad68b999560f56b57ef16a22180f8cb83c6d77/clairic_model.py): `load_release_model` and `systemone`.
- [Native engine](https://huggingface.co/Cloudflare/clairic-flash/blob/36ad68b999560f56b57ef16a22180f8cb83c6d77/clairic_runtime/native.py): device and precision selection.
- [Typed-head configuration](https://huggingface.co/Cloudflare/clairic-flash/blob/36ad68b999560f56b57ef16a22180f8cb83c6d77/clair_head_config.json): accompanies `clair_head.safetensors`.

The base model alone is insufficient evidence that this extraction interface works. Keep the backbone weights, typed head, processor and helper code at the same revision.

## Apple Silicon compatibility check

**Measured dependency check, not measured inference:** on an arm64 Mac with macOS 27.2.1 and uv 0.13.8, resolution of the official requirements for Python 3.11 failed. This check allowed binary packages only. It did not install the runtime, build source packages or download weights.

To repeat it, first install [uv](https://docs.astral.sh/uv/getting-started/installation/). Run these commands in a separate experiment directory. The check finishes in seconds, so a normal terminal is enough.

```bash
curl -fL \
  https://huggingface.co/Cloudflare/clairic-flash/raw/36ad68b999560f56b57ef16a22180f8cb83c6d77/requirements.txt \
  -o requirements.upstream.txt

MACOSX_DEPLOYMENT_TARGET=27.0 uv pip compile requirements.upstream.txt \
  --python-platform aarch64-apple-darwin \
  --python-version 3.11 \
  --only-binary :all:
```

The command exited with status 1. The resolver reported that `sgl-deep-gemm==0.1.5.post3` has Linux wheels but no wheel matching `macosx_27_0_arm64`. Use your target macOS version when repeating the check. Without an explicit target, this uv version selected macOS 13 and stopped earlier because the pinned PyTorch wheel requires macOS 14 or later.

This is a blocker for the published binary installation path on this target. It does **not** establish that a source build, a changed dependency set or a future port cannot work. Those paths remain untested. Do not remove dependencies and describe the result as the official setup.

Other limits to check before downloading weights:

- **MPS** is PyTorch's Apple GPU backend. Selecting `device="mps"` does not prove that all operators and helper packages work. Neither MPS nor CPU inference was run here.
- The inspected native engine defaults to float32 outside CUDA. **Estimated:** the published bfloat16 weight files total about 19.3 GB, so float32 weights need about 38.6 GB. Actual model size, temporary memory and operating-system use add more. A 32 GB Mac is not a verified fit for this default. A lower-precision setting needs its own accuracy and compatibility check.
- An MLX or GGUF conversion must preserve the typed head and request behaviour. A successful chat response alone does not verify extraction, confidence scores or missing-field behaviour.
- CUDA execution also remains untested in this project. The upstream example is a source-reported starting point, not a result from this Mac.

## First text extraction case

Use synthetic documents first. The `state` below is the entire invoice. The `fields` mapping is its extraction schema. Save this block as `request.json` in the experiment directory when a runtime is ready.

```json
{
  "state": "Invoice INV-001\nSupplier: ABC Pte Ltd\nIssued: 2026-12-02\nCurrency: SGD\nSubtotal: 100.00\nGST: 9.00\nTotal due: 109.00\n",
  "fields": {
    "invoice_number": {
      "type": "text",
      "instructions": "The invoice identifier, including its prefix."
    },
    "supplier": {
      "type": "text",
      "instructions": "The supplier name."
    },
    "issued": {
      "type": "date",
      "source_only": true,
      "instructions": "The printed issue date."
    },
    "currency": {
      "type": "text",
      "instructions": "The printed three-letter currency code."
    },
    "total": {
      "type": "number",
      "decimals": 2,
      "unit": "SGD",
      "source_only": true,
      "instructions": "The printed total due, including GST."
    },
    "purchase_order": {
      "type": "text",
      "nullable": true,
      "instructions": "The purchase order identifier, if present."
    }
  }
}
```

**Hand-written expected values, not model output:**

```json
{
  "invoice_number": "INV-001",
  "supplier": "ABC Pte Ltd",
  "issued": "2026-12-02",
  "currency": "SGD",
  "total": 109.00,
  "purchase_order": null
}
```

This expected object contains values only. The real helper returns a richer response with `model`, `answers`, `truncated` and `usage`. Preserve it before mapping answers to values for comparison. Do not fabricate confidence scores, character spans or an example success response.

The card documents `valid`, `complete`, `confidence` and `p_null` for generated scalar answers. Handle metadata according to the actual field type and response. Send the result to review when `truncated` is true or an answer is invalid or incomplete. `truncated` describes the answers: the runtime rejects input that is too long instead of cutting it. Check text spans against the retained source when spans are available. Treat a missing purchase order as a correct abstention, not an empty string or a guessed number.

## Unofficial macOS result (modified setup)

**Measured, modified setup, not the official installation:** this is one synthetic invoice, not a benchmark. It shows that one extraction can work on Apple Silicon. It does not show accuracy, speed or reliability in general.

Setup on 2 December 2026:

- **Hardware and tools:** M1 Max with 32 GB, macOS 26.6.2, uv 0.10.8, Python 3.11.15.
- **Model:** `Cloudflare/clairic-flash` at revision `36ad68b999560f56b57ef16a22180f8cb83c6d77`, with the helper code from the same snapshot.
- **Dependencies:** the official `requirements.txt` pins without `sgl-deep-gemm`. The other pins installed as macOS binaries, including torch 2.13.0, transformers 5.10.2 and xgrammar 0.2.1. In this revision, the deep_gemm, flashinfer and Triton code paths run only on CUDA with bfloat16.
- **Run:** `load_release_model(snapshot_dir, device="mps", dtype=torch.float16, max_length=8192)`, then `systemone` with the `request.json` above. Networking to Hugging Face was off (`HF_HUB_OFFLINE=1`). float16 is not the release default; the default float32 does not fit in 32 GB.

| Measure | Result |
| --- | --- |
| Model load (fresh process, local snapshot) | 30.7 s |
| Extraction, first (cold) / second (warm) | 23.5 s / 9.2 s |
| Fields correct against the expected values | 6 of 6, including `purchase_order` as null (`p_null` 0.99998) |
| `truncated` | false |
| Peak memory | 21.7 GB peak footprint (`/usr/bin/time -l`), 19.6 GiB MPS allocation, 11.6 GiB process resident memory |

Transformers reported that its fast path for this model's linear attention was not installed and used its plain PyTorch implementation. It also printed a tokenizer "incorrect regex pattern" warning, which was not investigated. Repeat the run with your own documents before you rely on this setup.

## Minimal Python CLI after the runtime check passes

The proposed CLI reads a UTF-8 text file and a JSON file containing the `fields` mapping. It loads an existing local model directory and calls the release helpers. **This is an interface plan; `extract.py` is not included and this command cannot run yet:**

```text
uv run extract.py invoice.txt --schema invoice-fields.json \
  --model-dir /absolute/path/to/pinned-snapshot --device cuda
```

Keep the first implementation small:

1. Validate paths, UTF-8 input and schema before loading weights. Reject PDF/image input with a clear message until that stage is implemented.
2. Require an explicit local snapshot directory. Check the expected revision and required files. Use offline loading during extraction; never fall back to Workers AI or another hosted endpoint.
3. Call `load_release_model` once, then `systemone` with `{"state": text, "fields": fields}`. Keep the model loaded for repeated benchmark requests. Close it after use.
4. Write the full response as JSON to standard output. Write timing and diagnostics to standard error. Keep non-finite numbers out of JSON.
5. Return a nonzero exit status for input errors, missing dependencies, unsupported devices, loading failures and inference failures. Do not replace a failure with fixture data.
6. Pin Python, all resolved dependencies, the helper revision and model revision. Commit the environment lock only after a real installation and inference check.

Start with the official dependencies. Add no web framework or database. Do not assume that a general Transformers `pipeline` or `model.generate` call preserves the helper's typed extraction behaviour.

### Tests and evidence needed

For this documentation stage, check Markdown links, the docs build and the syntax and consistency of the sample JSON. There is no inference test suite yet.

After implementation, add automated tests for nontrivial schema validation and result-acceptance logic under the applicable contributor rules. Use command-level smoke checks to record the CLI's observed behaviour without claiming model accuracy.

The integration checks must cover a real extraction, the absent purchase order, invalid schemas, unavailable model files, unsupported devices and a truncated response. Check that extraction succeeds with networking disabled after setup. A mock may test error handling but cannot verify device support, accuracy or inference speed.

Keep raw commands, exit statuses, dependency versions, model revision, hardware and actual responses with the experiment. Use synthetic input for shareable records. Mark any check that was not run.

## Benchmark plan

Do this only after one real extraction succeeds. Do not publish Cloudflare's hosted latency as a local result.

### Dataset and comparison

Start with 20 hand-checked synthetic invoices: five ordinary, five missing-field, five with repeated or conflicting amounts, and five with layout or Unicode variations. Include the example above. Fix the source text, schema and expected values before testing. Keep document families separate when expanding the dataset so near-duplicates do not cross evaluation splits.

Use ten cases to choose any confidence threshold and ten held-out cases to report results. This is a learning sample, too small to establish production reliability. If a larger evaluation is needed, expand it before drawing conclusions.

Compare Clairic-flash with an already working local general-purpose model, such as Qwen3.5-9B if available. Record its exact revision, format, quantization, runtime and prompt. Give both systems the same documents and required fields. Record schema-validation failures in both. Different runtimes or precisions make this a system comparison, not an isolated test of architecture.

### Measurements

| Measure | Method |
| --- | --- |
| Field accuracy | Correct values divided by all requested fields, including missing fields. Trim outer whitespace only; compare dates as ISO dates and currency totals as decimal amounts to two places. Keep the normalization rules fixed. |
| Document accuracy | Documents with every field correct divided by all documents. A schema-valid response can still be wrong. |
| Missing fields | Report false filled values and false abstentions separately. Count null as correct only when the expected value is null. |
| Schema compliance | Valid responses divided by all attempted requests. Count errors and malformed output; do not silently drop them. |
| Confidence policy | Choose thresholds on the tuning split. On held-out cases, report accepted-field coverage and accuracy among accepted fields, plus the review count. Missing metadata, `truncated: true` and invalid/incomplete answers require review. |
| Cold time | Fresh-process start through model load and the first response. Exclude downloads and package installation. Record at least three runs. |
| Warm time | Load once, run three untimed warm-ups, then five passes over the evaluation cases. Synchronize the device before and after timing. Report median, p95, sample count and failures. |
| Memory | Record peak process resident memory and peak device allocation, with the measurement tool and units. On Apple unified memory, do not add them as independent memory pools. Record swap and memory pressure. |
| Input handling | Record input size, reported token usage/passes, rejected oversized requests and any retries. Include retries in end-to-end request time. |

Use a monotonic clock. Keep power mode, other applications, document order and context settings fixed. Alternate baseline/candidate/baseline runs to detect temperature or background-load changes. Save raw per-request measurements before calculating summaries. See [Measure](4-measure.md) for more detail.

Confidence is a model score, not a promise of correctness. Never select the acceptance threshold from the held-out answers. Review how confidence and `p_null` relate to correctness for each field type before using them to accept results automatically.

### Current result record

| Check | Result on 2 December 2026 |
| --- | --- |
| Published dependencies, macOS arm64 / Python 3.11 | Failed binary-only resolution at `sgl-deep-gemm==0.1.5.post3` |
| Official runtime installation and import | Not run |
| Official weight download and model load | Not run |
| CPU, MPS or CUDA extraction with the official setup | Not run |
| MPS float16 extraction, modified setup | 6 of 6 fields correct on one synthetic invoice; see [Unofficial macOS result](#unofficial-macos-result-modified-setup) |
| Benchmark accuracy, latency and peak memory | Not measured |
| MLX/GGUF extraction parity | Not tested |
| Paid API calls | None |

## PDF and image roadmap

1. **Text first:** resolve the local runtime blocker, run the synthetic request and add the CLI with recorded evidence.
2. **PDF text:** extract a digital PDF's text locally. Keep page boundaries and identify the text extractor and version. Compare extracted-text errors separately from model errors. A scan with no text must not silently become an empty document.
3. **Scans and images:** test the release's image and embedded-PDF input path, including page rendering, orientation and reading order. Upstream documents four images/pages per request, 4 MiB per embedded input and 8 MiB combined. Recheck the limits at the chosen revision. Record render resolution and preprocessing time.
4. **Multiple pages:** define page grouping, duplicate-field handling and source-page evidence. Test documents beyond the request limit. Do not silently drop pages; report what was processed and what was omitted.
5. **Confidence and review:** evaluate a separate image/PDF dataset before reusing text thresholds. Keep source evidence and route uncertain fields for human review. Add a local UI only after the CLI and benchmark are reproducible.

An OCR path, which converts an image to text, and a direct image-input path are separate experiments. Measure preprocessing, inference and total time for each. Keep all document content local and use synthetic or explicitly approved documents.

## Completion criteria for the next implementation

- A pinned environment installs, imports and loads the full release on a named device.
- The text fixture produces a saved real response, including the absent-field result.
- The CLI handles failures clearly and runs without network access after setup.
- Accuracy, warm/cold latency and memory have raw records and reproducible commands.
- Remaining Apple Silicon, precision and PDF/image limits are stated next to the results.

Until those checks pass, this remains a learning plan with a measured installation blocker.
