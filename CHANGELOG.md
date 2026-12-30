# Changelog

A high‑level history of developer‑facing changes to the 7lm Anime API (formerly EmnexAnime).
We follow a stability promise: documented response fields are **additive** —
existing fields won't be removed or renamed without a deprecation notice here.

> Full docs: **[developers.7lm.app/docs/anime](https://developers.7lm.app/docs/anime)**.
> Questions: **[@bughunter31](https://t.me/bughunter31)** on Telegram.

## 2026‑12
- **Now part of 7lm** — new base URL `https://api.7lm.app/anime`, with one key for
  anime, movies, manga and music.
- Free keys for `api.emnexanime.site` stop working on 6 January 2027 at 00:00 UTC.

## 2026‑11
- **Multi‑server streaming** — sources now expose **two servers** (HD‑1, HD‑2)
  for both SUB and DUB, with the option to pin a specific server.
- **Wider stream coverage** via a second resolver — more titles return a playable
  source.
- **Skip data** — source responses include intro / outro timestamps for
  Skip‑Intro / Skip‑Outro buttons.

## 2026‑10
- Public launch: normalized anime metadata (discovery, detail, seasons, episodes,
  characters, schedule, search) + ad‑free resolved HLS sources with subtitle
  tracks and preview thumbnails.
- API keys, monthly quotas, and a free trial.
