# Lab Step 05 — Apple Intelligence backend + Built-in Chat

**Goal:** two wins in one step: (a) the concierge's Summarize button
produces a real on-device summary via `FoundationModels`, and (b) the
Built-in Chat demo works end-to-end with `LanguageModelSession`.

**You'll need:** a device/sim where Apple Intelligence is available
(the simulator delegates to your Mac's Apple Intelligence — enable it
in System Settings first). An ineligible device is *also* a valid
outcome — the demo must show the unavailable screen gracefully.

## Prompt

```text
Add the FoundationModels layer to LocalAI:

1. Services/Summarizer.swift — a protocol:
     Summarizer — var displayName:String { get }
                  var isReady:Bool { get }
                  func summarize(reviews:[Review], about title:String)
                      async throws -> String
   plus a `Summarizers` enum with `preferred()` returning the best
   available backend (for now: FoundationSummarizer if ready, else nil).

2. FoundationSummarizer (Services/LLM/FoundationSummarizer.swift):
   wraps FoundationModels.LanguageModelSession. Prompt the model to
   summarize the consensus of the provided reviews for the movie title
   in ~4 sentences — name what's praised, what's criticized, and who
   should watch it. Pass actual review text (cap each review ~800 chars,
   cap ~8 reviews — don't blow the context window).
   isReady = (SystemLanguageModel.default.availability == .available)

3. ConciergeViewModel.summarize(): fetch details+reviews via
   MovieService, call the preferred summarizer, stream/set `summary`,
   and record `summarySource` (the displayName) — the detail sheet shows
   "Summarized on-device by <name>". Handle: no reviews ("no reviews
   to summarize"), backend unavailable (clear message, not a crash).

4. Built-in Chat demo (Demos/FoundationChat/FoundationChatView.swift):
   chat bubbles + input bar (TextField + send button that clears the
   draft), streaming via session.streamResponse — NOTE it yields
   CUMULATIVE snapshots, so replace the last message's text, don't
   append. When availability != .available, show ContentUnavailableView
   explaining which requirement failed (deviceNotEligible → "needs A17
   Pro or newer", appleIntelligenceNotEnabled → Settings hint, etc.).
```

## What you should get

- Detail sheet summarizes reviews with a "Summarized on-device by
  Apple Intelligence" caption
- Built-in Chat streams responses
- On ineligible hardware: a clear unavailable screen in both demos

## Verify

Summarize a real movie → a multi-sentence consensus appears. Chat a
few turns → responses stream in.

## If it breaks

- Context-window errors → cap review text harder (fewer/shorter reviews).
- Silent no-op in concierge → the summarizer task is being swallowed;
  surface errors to `errorMessage`.

## Commit point

`git commit -am "Step 05: Apple Intelligence backend + built-in chat"`
