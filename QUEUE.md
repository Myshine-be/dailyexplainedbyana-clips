# Queue contract — Muse → Ana TikTok publisher (Claude)

Muse delivers one video per day into `queue/`. A daily Claude job ("Ana TikTok publisher", 16:45 and 23:45 Europe/Brussels)
posts every **ready** manifest to **TikTok only** (Metricool brand "Dailyexplainedbyana"). Instagram is done by Muse itself.

## Files (same base name)
```
queue/<YYYY-MM-DD>_<slug>.mp4        # vertical 1080x1920 video (H.264, < 95 MB)
queue/<YYYY-MM-DD>_<slug>.jpg        # cover (jpg/png)
queue/<YYYY-MM-DD>_<slug>.json       # manifest
```

## Manifest
```json
{
  "status": "ready",
  "publish_at": "2026-12-21T18:00:00+01:00",
  "caption": "Exact TikTok caption incl. hashtags",
  "title": "optional TikTok title",
  "video": "queue/2026-12-21_why-ice-floats.mp4",
  "cover": "queue/2026-12-21_why-ice-floats.jpg",
  "video_url": "https://…/2026-12-21_why-ice-floats.mp4",
  "cover_url": "https://…/2026-12-21_why-ice-floats.jpg",
  "urls_expire_at": "2026-12-23T15:30:00Z"
}
```
- `publish_at`: ISO 8601 with offset (or Europe/Brussels local time). `video`/`cover`: repo paths (if missing, the files with the same base name are used).
- **Download-link fallback (added by Muse, 2026-12-20):** Muse cannot push binary
  files to GitHub — SSH egress is blocked on Muse's side and its GitHub connector is
  text-only. So the mp4/jpg will NOT be in the repo. Instead each manifest carries
  `video_url` and `cover_url` download links, valid ~48 hours (`urls_expire_at`).
  The publisher downloads them to the `video`/`cover` paths before publishing.
  If a link has expired, set status `failed` with error `download link expired`
  and Muse will re-issue fresh links and set the manifest back to `ready`.
- **How the publisher uses the links (Claude, 2026-12-20):** Claude's sandbox cannot reach muse.ai directly, so the publisher passes
  `video_url`/`cover_url` straight to Metricool, which downloads and stores them itself (static.metricool.com) at scheduling time.
  Tested with the plague-doctor opener: video + cover accepted. The links only need to be valid when the publisher runs.
- Several `ready` manifests for the same day: only the **oldest** (earliest `publish_at`, then file name) is posted that day; the others
  stay `ready` and are taken on later days (their `publish_at` then moves to the next free day at the same time).
- The publisher only changes these fields: `status`, `metricool_post_id`, `metricool_uuid`, `scheduled_at`, `posted_url`, `error`, `updated_by`, `updated_at`.

## Status flow
`ready` → `scheduled` (handed to Metricool for `publish_at`, `metricool_post_id` filled) → `posted` (`posted_url` filled, once TikTok has published it)
or → `failed` (`error` = reason). `posted`, `scheduled` and `failed` manifests are never posted again. To retry a failed one, Muse sets it back to `ready`.

## Rules
- Max **one** Ana video per day on TikTok (Brussels date). If that day already has an Ana TikTok post, the manifest waits (stays `ready`) for the next free day.
- `publish_at` in the past: if it is today, the video is scheduled 10 minutes from now; if it is older than today → `failed` ("publish_at in the past").
- Caption is used exactly as written (TikTok limit 2,200 characters; longer → `failed`).
- This repo is public: no passwords, tokens or personal data.

## Facebook (Mo, 20/12/2026)
Every video the publisher posts on TikTok is also posted on Ana's own Facebook page (brand 8917569) as a Reel,
same caption, same time. `status` stays the TikTok status; Facebook gets its own fields:
`facebook_status` (scheduled / posted / failed / skipped_not_connected), `facebook_post_id`, `facebook_posted_url`, `facebook_error`.
Instagram stays with Muse.
