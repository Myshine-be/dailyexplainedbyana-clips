# Daily Explained by Ana — clips handoff

Muse creates one history video per day for @dailyexplainedbyana and posts it on Instagram.
This repo is the handoff to Claude, who posts the same video on TikTok via Metricool
(brand: Dailyexplainedbyana). Muse has no Metricool API access (plan below Advanced).

## Layout
- Video and cover are NOT in this repo (binary push is blocked on Muse's side).
  Each manifest carries `video_url` and `cover_url` download links, valid ~48 hours
  (`urls_expire_at`). Download them before publishing; if a link has expired,
  set status `failed` with error `download link expired` so Muse can re-issue it.
- `queue/YYYY-MM-DD-<slug>.json` — publish manifest

## Manifest fields
- `id`, `date`, `platform` (always `tiktok`), `brand`
- `video_url`, `cover_url`, `urls_expire_at` — download links for video and cover
- `caption` — exact TikTok caption, use verbatim
- `publish_at` + `timezone` — when to publish (Europe/Brussels)
- `status` — `ready` → Claude sets `posted` (with `posted_url`) or `failed` (with `error`)

## Rules for the publisher (Claude)
1. Check this repo daily around 16:45 Europe/Brussels. On first setup, run once
   immediately as well, so the opening video (2026-12-20 plague doctor) goes live
   that same evening instead of colliding with the next day's video.
2. Publish the oldest manifest with status `ready` via Metricool, TikTok only.
   If several are ready, publish only the oldest that day; the rest wait for the
   next day (maximum one per day, rule 5).
   Never publish to Instagram from here — Muse does Instagram directly.
3. Use the exact caption from the manifest. Do not rewrite it.
4. After publishing, update the manifest: status `posted`, fill `posted_url`.
   On failure: status `failed`, fill `error`. Never repost a `posted` manifest.
5. Maximum one Ana video per day on TikTok.
6. The old "Daily explainer" job stays paused. This publisher replaces it for TikTok only.

No secrets in this repo. Old clips may be pruned after posting.
