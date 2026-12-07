# Lab Step 04 — Concierge UI: list + detail sheet

**Goal:** the Movie Concierge demo shows the live trending feed with
posters, supports search, and opens a detail sheet. The summary area
can be a placeholder — Step 05 puts a brain behind it.

**You'll need:** Step 03 working (real data flowing).

## Prompt

```text
Build the Movie Concierge UI in LocalAI (Demos/Concierge/):

ConciergeView:
  - Search field at top bound to the view model's query; typing
    (debounced) searches TMDB, empty query shows trending
  - List rows: poster thumbnail (AsyncImage from the full poster URL),
    title, year, star rating
  - Loading / error / empty states — not just a blank list

Movie detail sheet (presented on tap):
  - Poster, title, year, rating, overview
  - A "Summarize" section placeholder with a button — wire the action
    to `viewModel.summarize()` even though it just sets a stub string
    for now

ConciergeViewModel (@Observable @MainActor):
  - trending load on appear, debounced search, selected movie,
    stub `summarize()` and a `summary` string the sheet displays

Keep the ViewModel free of URL/JSON code — it talks to MovieService only.
```

## What you should get

- Trending movies populate over the network with real posters
- Search filters to real results
- Tapping a row opens the detail sheet with a stub summary

## Verify

Run in the simulator: trending feed loads, search "interstellar" finds
the 2014 movie, detail sheet opens.

## If it breaks

- No posters → log the URL; `image.tmdb.org/t/p/w154` + the path.
- List is empty on a fresh query → check the debounce cancels properly.

## Commit point

`git commit -am "Step 04: concierge list + detail UI"`
