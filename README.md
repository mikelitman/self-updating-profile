# self-updating-profile

**A GitHub profile README that rebuilds itself every morning.** No manual edits, no stale numbers.

![A GitHub profile that rebuilds itself](assets/social.png)

A tiny, dependency-free engine (one Node file plus one GitHub Action) that refreshes the dynamic parts of your profile `README.md` on a daily cron: a live brief from your own site, self-healing project stats, your latest writing, and a "last refreshed" stamp. Built and maintained by a coding agent. That is rather the point.

**See it live:** [github.com/mikelitman](https://github.com/mikelitman) refreshes itself at 06:00 UTC every day.

---

## What it refreshes

The engine rewrites only the content between HTML comment markers, so the rest of your README is yours to hand-write.

| Block | Source | Example |
|---|---|---|
| **Live signal** | your site's RSS (`feed.xml`) | a daily headline plus score, pulled from the latest item |
| **Self-healing stats** | each project's `<meta>` tags | `(140+ sources)` updates itself as the real number grows |
| **Latest writing** | your blog's RSS | the three most recent posts, titles humanised and date-sorted |
| **Refresh stamp** | the run itself | `Last refresh: 28 June 2026` |

Anything outside the markers (and any line you mark "do not touch") is never modified, so a hand-written "building this week" note survives every run.

## How it works

1. Your README contains marker pairs, e.g. `<!-- WRITING:START -->` ... `<!-- WRITING:END -->`.
2. `update-readme.mjs` fetches your public feeds and meta tags, then replaces the content inside each marker pair.
3. A GitHub Action runs it daily and commits the diff (only if something changed) using the built-in `GITHUB_TOKEN`. No personal tokens or secrets required.
4. Every fetch is wrapped in `try/catch`, so an unreachable source leaves that block untouched rather than breaking your profile.

## Setup (about 3 minutes)

1. In your special `your-username/your-username` repo, add `update-readme.mjs` (root) and copy `examples/update-readme.yml` to `.github/workflows/update-readme.yml`.
2. Add the marker pairs to your `README.md` where you want live content.
3. Edit the `CONFIG` section at the top of `update-readme.mjs` to point at your own feeds and projects.
4. Push. Trigger it once from the Actions tab (`Run workflow`) to populate everything.

## Customise

Open `update-readme.mjs`. The bits to change are flagged near the top:

- `METRICS`: a list of `{ url, regex }` pairs for the project numbers you want kept honest.
- The feed URLs inside `refreshPattern` and `refreshWriting`.
- `ACRONYMS`: words that should stay capitalised when a blog slug is humanised (`ai` to `AI`, etc).

The signal parser (`refreshPattern`) is written for [The Pattern](https://thepattern.media)'s feed format, which carries a daily "Culture Pulse" score. Adapt the regex to whatever your own feed exposes, or delete the block if you do not need it.

## Why

Most profiles are written once and quietly rot. This treats the profile as a small live product: it shows today's thinking, not last year's. If the claim on your page is that you build things with agents, the page itself should prove it.

## License

MIT. Use it, fork it, make it yours.
