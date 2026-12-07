# Vijetha live feed

The app downloads `feed.json` from this repository once a day (WorkManager, Wi-Fi or mobile data) and when the user pulls to refresh on News/Alerts. No server or paid hosting is needed: GitHub serves the raw file for free.

## One-time setup (5 minutes)

1. ✅ Done: public repository `pingalitdsparasuram/vijetha-feed`.
2. ✅ Done: `feed.json` is on the `main` branch.
3. Open the file on GitHub, tap **Raw**, and copy the address. It looks like
   `https://raw.githubusercontent.com/<your-name>/vijetha-feed/main/feed.json`
4. Put that address in `app/build.gradle.kts`:
   `buildConfigField("String", "FEED_URL", "\"<the raw address>\"")`
   and build a new version. (Every installed copy then reads this address, so pick the final name before publishing.)

## Updating the feed (anytime, from your phone)

Edit `feed.json` on GitHub and **increase `version` by 1** each time. Phones ignore a feed whose `version` is lower than the one they already have, so never lower it.

What you can add:

| Key | What it is |
|---|---|
| `news` | `date`, `title`, `detail`, `source`, `topic` (syllabus id like `e6`) |
| `alerts` | exam notices: `date`, `title`, `detail`, `url` (optional) — new ones also pop up as a phone notification |
| `examDate` | `{"date": "2027-02-21", "note": "..."}` — drives the countdown on the home screen |
| `questions` | extra questions: `t` (topic id), `q`, `o` (4 options), `a` (0–3), `x` (explanation) |

Keep the file valid JSON (check it at jsonlint.com before saving). A broken file is ignored by the app, so users keep the last good feed.
