<p align="center">
  <h1 align="center">7lm Anime API</h1>
  <p align="center">
    <strong>One API for Anime — ad‑free streams (SUB &amp; DUB) + rich AniList metadata as clean JSON</strong>
  </p>
  <p align="center">
    <a href="https://developers.7lm.app">Portal</a> &middot;
    <a href="https://developers.7lm.app/docs/anime">Documentation</a> &middot;
    <a href="https://developers.7lm.app/pricing">Pricing</a> &middot;
    <a href="https://developers.7lm.app/status">Status</a> &middot;
    <a href="https://t.me/bughunter31">Telegram</a>
  </p>
</p>

---

[![API Status](https://img.shields.io/badge/API-Online-brightgreen)](https://developers.7lm.app/status)
[![Streams](https://img.shields.io/badge/Streams-Ad--free%20HLS-blue)](https://developers.7lm.app/docs/anime)
[![Audio](https://img.shields.io/badge/Audio-SUB%20%C2%B7%20DUB-orange)](https://developers.7lm.app/docs/anime)
[![One key](https://img.shields.io/badge/One%20key-Movies%20%2B%20Anime%20%2B%20Manga%20%2B%20Music-8a5cf6)](https://developers.7lm.app)

> **Moving from the EmnexAnime API?** This is its new home. Free keys for `api.emnexanime.site` stop working on
> **6 January 2027 at 00:00 UTC**. See [how to move](#moving-from-the-emnexanime-api).

## Overview

**7lm Anime API** is a hosted REST API that gives your app everything it needs to build an anime
streaming or discovery product — **AniList metadata** plus **resolved, ad‑free HLS streams** with
subtitles, in **SUB and DUB** — without running any scrapers, proxies or stream resolvers of your
own. You call clean JSON endpoints; we handle the hard parts behind them.

### What you get

| | |
|---|---|
| **Catalog** | Anime series, movies, OVAs and specials |
| **Metadata** | AniList‑based: trending, popular, seasonal, genres, characters, relations, airing schedule |
| **Streams** | Resolved **ad‑free HLS**, up to 1080p, proxied — no iframes, no ads, no referer headaches |
| **Audio** | **SUB** and **DUB** where available |
| **Extras** | VTT subtitles, intro / outro times for skip buttons, preview thumbnails |
| **IDs** | AniList ids; streams also accept MyAnimeList ids |
| **One key** | The same key also unlocks the **Movies & TV**, **Manga** and **Music** APIs |
| **Format** | One predictable, CORS‑enabled JSON shape for web and mobile |

## Quick Start

### 1. Get your API key

Register at **[developers.7lm.app](https://developers.7lm.app)** — pick a username, free, no credit card.
The same key works for Movies, Anime, Manga and Music.

### 2. Make your first request

```bash
curl "https://api.7lm.app/anime/trending" \
  -H "x-api-key: YOUR_API_KEY"
```

### 3. Response

```json
{
  "pageInfo": { "currentPage": 1, "hasNextPage": true, "perPage": 30 },
  "items": [
    { "id": 113415, "idMal": 40748, "title": "JUJUTSU KAISEN",
      "format": "TV", "status": "FINISHED", "episodes": 24,
      "year": 2020, "rating": 8.3, "genres": ["Action"],
      "poster": "https://s4.anilist.co/..." }
  ]
}
```

- **Base URL** — `https://api.7lm.app/anime`
- **Auth** — `x-api-key: YOUR_KEY` header (or `?api_key=` query param)

## API Endpoints

List endpoints return `{ pageInfo, items }` and take `?page=`; a card is
`{ id, idMal, title, titles, format, status, episodes, year, rating, genres, poster, banner }`.

### Search & Discovery
Search and browse the anime catalog.

```bash
GET /anime/home                                # spotlight + ready-made sections
GET /anime/search/{query}
GET /anime/trending
GET /anime/popular
GET /anime/recent
GET /anime/seasonal?season=WINTER|SPRING|SUMMER|FALL&year=
GET /anime/genres
GET /anime/genre/{genre}
GET /anime/schedule                            # upcoming episodes
```

[Full docs →](https://developers.7lm.app/docs/anime)

### Titles, Seasons & Episodes
Full detail by AniList id.

```bash
GET /anime/anime/{id}                          # description, studios, trailer, relations
GET /anime/anime/{id}/seasons
GET /anime/anime/{id}/episodes                 # number, title, thumbnail, overview, air date
GET /anime/anime/{id}/characters               # characters + voice actors
GET /anime/avail?ids=21,113415                 # how many SUB / DUB episodes each title has
```

[Full docs →](https://developers.7lm.app/docs/anime)

### Ad‑free Sources
One call resolves an episode to a ready‑to‑play, **ad‑free HLS** stream with subtitles.
Point hls.js, Vidstack, a native `<video>`, ExoPlayer or AVPlayer at `hls`.

```bash
GET /anime/sources/{id}/{episode}?type=sub|dub
GET /anime/sources/mal/{malId}/{episode}?type=sub|dub
GET /anime/servers/{id}/{episode}              # which servers have the episode
```

Stream links stop working after 6 to 12 hours, so request a new one each time someone presses play.

[Full docs →](https://developers.7lm.app/docs/anime)

## Authentication

Every request needs an API key in the `x-api-key` header (or an `api_key` query param):

```bash
x-api-key: YOUR_API_KEY
```

Register at **[developers.7lm.app](https://developers.7lm.app)** for a free key. The same key
works across Movies, Anime, Manga and Music. You never need your own AniList key.

## Pricing

One plan covers movies, TV, anime, manga and music. Movies and anime share the video hours.

| Plan | Price | Video hours / month | Manga and music requests / day | Support |
|------|-------|---------------------|--------------------------------|---------|
| Free | $0 | 10 | 1,000 each | Community |
| Starter | $3/mo | 500 | 10,000 each | Standard |
| Pro | $8/mo | 1,500 | 10,000 each | Priority |
| Max | $199/yr | 4,000 | 10,000 each | Priority |

Free keys can make 1,000 anime requests a day. Paid plans have no daily anime request limit and can
add 500 more hours for $3.

[View pricing →](https://developers.7lm.app/pricing)

## Sample Responses

### Episodes

```json
{
  "episodes": [
    { "number": 1, "title": "Ryoumen Sukuna", "airDate": "2020-09-19",
      "runtime": 25, "thumbnail": "https://...", "overview": "..." }
  ]
}
```

### Ad‑free sources

```json
{
  "provider": "HD-1",
  "type": "sub",
  "hls": "https://.../hls?u=...",
  "subtitles": [
    { "lang": "English", "url": "https://.../sub?u=...", "default": true }
  ],
  "intro": { "start": 55, "end": 143 },
  "outro": { "start": 0, "end": 0 }
}
```

### SUB / DUB availability

```json
{ "counts": { "113415": { "sub": 24, "dub": 24 } }, "complete": true }
```

## Errors

Standard HTTP status codes with a JSON `{ "error": "..." }` body.

| Code | Meaning |
|------|---------|
| `401` | Missing or invalid API key |
| `403` | Key disabled or expired, or the video link has expired |
| `404` | Unknown endpoint |
| `429` | Too many requests, or video hours used up |
| `502` | Upstream busy — retry |

## FAQ

**Q: What is the 7lm Anime API?**
A: A REST API that gives developers ad‑free, resolved anime streams plus AniList metadata through one
consistent JSON interface.

**Q: Do I need an API key?**
A: Yes — get one free at [developers.7lm.app](https://developers.7lm.app). The same key also works for the
Movies & TV, Manga and Music APIs.

**Q: What format are the streams?**
A: Ad‑free **HLS** (`.m3u8`) that plays natively on mobile/Safari and via hls.js on desktop, proxied
through us.

**Q: What IDs does it use?**
A: **AniList ids** everywhere. For streams you can also use a MyAnimeList id with
`/anime/sources/mal/{malId}/{episode}`.

**Q: Does it have dubbed anime?**
A: Yes, where a dub exists. Add `?type=dub` to the sources request, and use `/anime/avail` to see how many
dubbed episodes a title has.

## Moving from the EmnexAnime API

1. Get a free key at [developers.7lm.app](https://developers.7lm.app). If you already have a 7lm key, use that one.
2. Change `https://api.emnexanime.site/api` to `https://api.7lm.app/anime`. The rest of each address stays the same.
3. Send your new key in the same `x-api-key` header.

## Links

- **Portal & dashboard**: [developers.7lm.app](https://developers.7lm.app)
- **Docs**: [developers.7lm.app/docs/anime](https://developers.7lm.app/docs/anime)
- **Pricing**: [developers.7lm.app/pricing](https://developers.7lm.app/pricing)
- **Status**: [developers.7lm.app/status](https://developers.7lm.app/status)
- **Movies & TV API**: [emnextech/movie-rest-api](https://github.com/emnextech/movie-rest-api)
- **Telegram**: [@bughunter31](https://t.me/bughunter31)
- **Email**: support@7lm.app

---

<p align="center">
  <strong>7lm Anime API</strong> &mdash; ad‑free anime streams and metadata, for developers<br/>
  <a href="https://developers.7lm.app">developers.7lm.app</a> &middot; support@7lm.app
</p>
