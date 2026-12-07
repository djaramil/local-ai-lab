# Lab Step 03 — Movie model + TMDB service

**Goal:** a `MovieService` protocol and a live `TMDBService` that fetches
trending movies, search results, details, and reviews — all decoded with
Codable DTOs. No UI yet.

**You'll need:** your TMDB token in `Config/Secrets.xcconfig` (Step 02).

## Prompt

```text
Add the movie data layer to LocalAI:

Models (Services/Models.swift):
  Movie  — id:Int, title:String, overview:String, year:String,
           rating:Double, posterPath:String?, reviews:[Review]
  Review — author:String, content:String, rating:Double?

Protocol (Services/MovieService.swift):
  MovieService — trending() async throws -> [Movie]
                 search(_ query:String) async throws -> [Movie]
                 detailsAndReviews(id:Int) async throws -> Movie

Implementation (Services/Movies/TMDBService.swift) hitting
https://api.themoviedb.org/3 with `Authorization: Bearer <token>`
(token from AppConfig.tmdbToken):
  GET /trending/movie/week        -> trending feed
  GET /search/movie?query=…       -> search
  GET /movie/{id}                 -> details (genres, tagline)
  GET /movie/{id}/reviews         -> reviews list

Use small private Codable DTOs for the wire format (snake_case JSON,
convertFromSnakeCase or CodingKeys) and map them to the clean Movie/
Review models — never leak DTOs upward. Poster paths come back relative
(/abc.jpg) — keep them; a helper should produce the full URL
https://image.tmdb.org/t/p/w154 + path.

Then prove it works WITHOUT the UI: write a tiny test harness (a
temporary button, a swift snippet, or a unit test) that calls
trending() and prints the first 3 titles. Hit the real API.
```

## What you should get

- `Movie`/`Review` models, `MovieService` protocol, `TMDBService`
- Console output showing real movie titles from your key

## Verify

Real titles print — if you get `[]` or a 401, the token isn't reaching
the request (check Info.plist injection and the `Bearer ` prefix).

## If it breaks

- **401** → wrong token type (need the v4 "API Read Access Token",
  not the v3 key) or unverified TMDB email.
- **Decoding errors** → print the raw JSON; reviews' score lives under
  `author_details.rating`, not `rating`.
- No network at all → `NSAppTransportSecurity` is fine by default for
  https; check you're actually on wifi.

## Commit point

`git commit -am "Step 03: TMDB service"`
