# Lab Step 10 — Wrap-up + stretch ideas

**Goal:** consolidate what the app proves, then pick a stretch target.

## Recap — what you built

- A gallery app where every screen is a different local-AI capability
- **Two inference stacks**: Apple's `FoundationModels` (built-in ~3B)
  and `mlx-swift-lm` running Hugging Face weights on Metal
- Real API data in (TMDB) → private on-device reasoning out
- The hardware matrix, lived: Apple Intelligence needs A17 Pro+/M1+,
  MLX needs only a Metal GPU — an iPhone too old for Apple's AI still
  runs a local LLM

## Stretch prompts (pick one)

```text
Benchmark demo: run one fixed prompt through every downloaded model,
record size / load time / tok/s / peak memory (Memory.snapshot),
render a comparison table. (Only meaningful with 2+ models cached.)
```

```text
Streaming UI polish: typewriter cursor on the last bubble while
generating, elapsed-time readout, and a per-message "regenerate with
other backend" button.
```

```text
Vision stretch: use MLXVLM + a Qwen-VL or SmolVLM model to caption a
movie poster — same ModelManager, different task type.
```

```text
Search stretch: embeddings (MLXEmbeddings) over movie overviews —
"movies like Arrival" as on-device semantic search.
```

## Discussion questions for class

- When would you *ship* the Apple Intelligence path vs MLX vs a
  server call? (privacy · cost · capability · download size)
- The concierge prompt caps reviews at ~8×800 chars — what breaks if
  you don't? How would you handle 200 reviews?
- ChatSession is documented as single-task — where in this app could
  a race still hide? How would you test for it?

## Final commit

`git commit -am "Step 10: wrap"` — and tag it: `git tag lab-done`
