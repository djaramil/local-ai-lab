# Lab Step 07 — The dual-backend concierge

**Goal:** the movie detail sheet gets a backend **picker** — students
summarize the *same reviews* with Apple Intelligence, then with the
loaded MLX model, and compare. This is the pedagogical payoff.

**You'll need:** Step 05 + Step 06 both working, and an MLX model
loaded (Chat Playground → load it once; it stays warm).

## Prompt

```text
Make the concierge backend-switchable in LocalAI:

1. MLXSummarizer (Services/LLM/MLXSummarizer.swift): conforms to
   Summarizer; holds a ChatSession from ModelManager.loadSession();
   isReady = (models.phase == .ready); same prompt contract as
   FoundationSummarizer so outputs are comparable.

2. Summarizers.available(models:) -> [Summarizer] — every backend that
   can generate NOW (filter by isReady). preferred() = last of that
   list so MLX wins when loaded, Apple Intelligence otherwise.

3. ConciergeViewModel:
   - cache fetched reviews on the movie, expose resummarize(using:)
   - generate tasks must be CANCELLABLE — rapid picker switching
     should abort the in-flight summary, not queue them
   - if available() is empty, tapping a movie shows "no on-device
     backend — load a model in Chat Playground first"

4. Detail sheet: a segmented Picker listing displayNames appears ONLY
   when backends.count > 1; switching it re-summarizes the same reviews.
   The "Summarized on-device by …" caption stays honest per selection.
```

## What you should get

- With a model loaded: `[ Apple Intelligence | Llama 3.2 · 1B ]`
  (or just the MLX option on older iPhones)
- Switching regenerates the summary from identical input — students
  literally watch two different brains write

## Verify

Same movie → pick Apple Intelligence → summary; pick Llama → a
*different* summary. The captions prove which engine ran. On an
ineligible iPhone the picker shows MLX alone.

## If it breaks

- Picker never appears → `available()` returned 1 — either no model
  loaded or `isReady` isn't checking real capability.
- Two summaries interleave/garble → tasks aren't cancelled on switch.
- MLX backend missing on a ready model → the summarizer can't create
  its session — same `loadSession()` path as the playground.

## Commit point

`git commit -am "Step 07: dual-backend concierge picker"`
