# ai_communityyy reels

Media for @ai_communityyy, plus a GitHub Actions publisher that posts
**directly to Instagram, Facebook and Threads** through Meta's official APIs. No
third-party scheduler sits in between.

Existing files in `reels/` stay where they are, and their public raw URLs still work
for Metricool. A file is only auto-published once it has a `.yaml` next to it.

## Posting a reel

```
reels/2026-12-01_k8s_tip.mp4    the video (9:16)
reels/2026-12-01_k8s_tip.jpg    cover (optional, matched by name)
reels/2026-12-01_k8s_tip.yaml   caption + schedule  ← copy templates/reel.yaml
```

```yaml
caption: |
  Kubernetes tip of the day…
  #devops #kubernetes
publish_at: "2026-12-01 19:00"        # IST; omit to post on the next run
threads:
  text: Shorter Threads version (≤500 chars)
```

Open a PR → the **Validate posts** check catches mistakes → merge → it publishes
at `publish_at` (checked every 15 min).

Carousels: `posts/<name>/post.yaml` plus the slide JPEGs. See `templates/carousel.yaml`.

## How it works

| Workflow | Trigger | Does |
|---|---|---|
| `publish.yml` | push to main, every 15 min, manual | Posts everything due, records IDs/links in `state/published.json` |
| `validate.yml` | pull requests | Dry-run validation of every post spec |
| `tokens.yml` | weekly + manual | Refreshes the Threads token, checks all tokens and the IG quota |

- **No double posts:** each platform's result goes into `state/published.json` right after
  it succeeds. If one platform fails, only that one is retried on the next run.
- **No retry storms:** a platform that fails 3 times is parked. Run the workflow manually
  with `only = <post id>` to retry it after a fix.
- **Repost on purpose:** delete that post's entry (or one platform) from `state/published.json`.
- **Manual run options:** `only`, `platforms` (e.g. `threads`), `dry_run`.

Run locally: `pip install -r requirements.txt && python -m publisher --dry-run`

First-time token setup: **[docs/SETUP.md](docs/SETUP.md)**.
