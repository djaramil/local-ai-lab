# Lab Step 08 — Structured Extraction (@Generable)

**Goal:** paste a review → get *typed data* back, not prose — the
guided-generation lesson. Shows why `@Generable` beats "ask for JSON
and pray."

**You'll need:** an Apple Intelligence-capable device/sim. Older
hardware gets the unavailable screen (acceptable — it's the lesson).

## Prompt

```text
Add the Structured Extraction demo to LocalAI
(Demos/StructuredExtraction/ExtractionView.swift):

1. @Generable struct ReviewAnalysis:
     @Guide(description:"overall sentiment")
       var sentiment: Sentiment        // enum: positive|mixed|negative
     @Guide(description:"names of actors, directors, or characters mentioned")
       var mentionedPeople: [String]
     @Guide(description:"true if the review reveals plot details")
       var containsSpoilers: Bool
     @Guide(description:"the reviewer's implied score on a 1-10 scale",
            .range(1...10))
       var ratingGuess: Int

2. UI: TextEditor (cap its height ~220pt and give it placeholder text —
   empty TextEditor has none and looks broken), Extract button
   (disabled while empty/busy), result card rendering the four fields
   as labeled rows. ScrollViewReader: when the analysis lands,
   auto-scroll to the card.

3. ViewModel: session.respond(to: "Analyze this review: …",
   generating: ReviewAnalysis.self) — guided decoding returns a real
   struct; no JSON parsing at all.

4. Availability gate like the other Apple-Intelligence demos.
```

## What you should get

- Paste a review → Extract → card shows e.g.
  `sentiment: mixed · people: <real names> · spoilers: yes ⚠️ · 6/10`

## Verify

Feed it a review that names actors, hints at plot, and implies a
score — all four fields should come back sensible *as typed values*.

## If it breaks

- `exceededContextWindowSize` → the review is huge; cap input length.
- Result card stays off-screen → the auto-scroll/height fix above.

## Commit point

`git commit -am "Step 08: @Generable structured extraction"`
