<div align="center">

# 7lm Anime API — Anime Streaming & Metadata API for Developers

*Formerly the EmnexAnime API*

**A fast, ad‑free anime API: rich AniList‑style metadata + fully‑resolved, multi‑server streaming (SUB & DUB) as clean, stable JSON.**

[![Status](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)](https://developers.7lm.app)
[![Developer Portal](https://img.shields.io/badge/developer%20portal-developers.7lm.app-39d353?style=flat-square)](https://developers.7lm.app)
[![Base](https://img.shields.io/badge/base-api.7lm.app%2Fanime-blue?style=flat-square)](https://developers.7lm.app/docs/anime)
[![Telegram](https://img.shields.io/badge/Telegram-@bughunter31-26A5E4?style=flat-square&logo=telegram)](https://t.me/bughunter31)

### → [**Developer portal & live docs**](https://developers.7lm.app) · [**Get a free key**](https://developers.7lm.app) · [**Telegram @bughunter31**](https://t.me/bughunter31)

</div>

> **This repository is an overview only** — no source code or endpoint reference
> lives here. The full documentation, an interactive dashboard and a **free API
> key** are on the **[developer portal → developers.7lm.app](https://developers.7lm.app)**.
> For source‑code access or anything custom, **DM [@bughunter31](https://t.me/bughunter31) on Telegram.**

---

## What it is

**7lm Anime** is a hosted HTTP **anime API** that gives your app everything it
needs to build an anime **streaming** or **discovery** product — without running
any scrapers, proxies, or stream resolvers of your own.

You call clean JSON endpoints; we handle the hard parts behind them:

- **Rich anime metadata** — trending, popular, seasonal and genre discovery, plus
  full detail (synopsis, studios, score, relations, recommendations, characters)
  and an airing schedule. AniList‑grade data, normalized into one consistent shape.
- **Ad‑free streaming** — resolved **HLS** streams with **multiple servers**,
  **SUB & DUB**, subtitle tracks, intro/outro skip timestamps and preview
  thumbnails — all served through our proxy so they play anywhere, no iframes,
  no ads, no extra headers.
- **Health‑ranked failover** — a dead source never stalls a request; providers are
  ranked by live health with an automatic circuit breaker.
- **Clean, stable JSON** — one predictable, CORS‑enabled shape for web and mobile.
  Documented fields are additive — we don't remove or rename them without notice.

**Base URL** — `https://api.7lm.app/anime` · send your key in the `x-api-key` header.

```bash
curl "https://api.7lm.app/anime/trending" -H "x-api-key: YOUR_API_KEY"
```

The same key also works for the 7lm Movies & TV, Manga and Music APIs.

### Moving from the old EmnexAnime API

Free keys for `api.emnexanime.site` stop working on **6 January 2027 at 00:00 UTC**.

1. Get a free key at [developers.7lm.app](https://developers.7lm.app).
2. Change `https://api.emnexanime.site/api` to `https://api.7lm.app/anime`. The rest of each address stays the same.
3. Send the new key in the same `x-api-key` header.

---

## Why use it instead of running your own scrapers

Building an anime streaming site means reverse‑engineering providers, resolving
obfuscated HLS, proxying hotlink‑locked segments, handling SUB/DUB, subtitles and
skip data — then maintaining all of it as sources break. 7lm Anime does that for
you behind a single stable endpoint, so you ship a product, not a scraper farm.

## Who it's for

- Developers building an **anime streaming site or app** who want a ready backend.
- Builders of **anime discovery / tracking** tools that need reliable metadata.
- Anyone who wants **ad‑free, resolved anime sources** behind one clean API.

---

## Get started

1. **Open the [developer portal](https://developers.7lm.app).**
2. **Create an account and get a free API key** — no credit card to start.
3. **Read the [docs](https://developers.7lm.app/docs/anime)** and make your first call.

Higher quotas, dedicated throughput, SLAs and white‑label/custom providers are
available — see the portal, or **DM [@bughunter31](https://t.me/bughunter31)**.

---

## 📩 Source code, custom plans, or questions

The full developer documentation and a free key are self‑serve on the
**[developer portal](https://developers.7lm.app)**. For source‑code access
or anything custom:

### **Telegram: [@bughunter31](https://t.me/bughunter31)**

Send me your use case (app type, expected volume, SUB/DUB needs) and I'll get you
set up quickly.

---

<div align="center">
<sub>

**Keywords:** anime API · anime streaming API · free anime API · anime REST API ·
HLS streaming API · AniList API alternative · SUB & DUB anime API · anime metadata API ·
watch anime API · anime data API for developers

7lm Anime API · ad‑free resolved streams · built for developers · DM <a href="https://t.me/bughunter31">@bughunter31</a>

</sub>
</div>
