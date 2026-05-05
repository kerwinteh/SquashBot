# SquashBot

A small Python utility that reads the latest varsity squash match from [ClubLocker](https://clublocker.com), formats it as a result line, and posts it to **X (Twitter)** with a randomly chosen image from your media folder.

---

## What it does

1. **Loads** a team’s results page (currently team `33722` in `main.py`) and renders it with a headless browser so JavaScript-driven content is available.
2. **Parses** the most recent match: winner, score, and opponent, and builds a short `RESULT:` tweet.
3. **Picks** a random image under `twitterBot/pics` (skips `.DS_Store` and files larger than 3&nbsp;MB).
4. **Posts** the tweet via the Twitter API v1.1 media endpoint, then **deletes that image file** from disk (so each photo is only used once).

---

## Requirements

- **Python 3** with:
  - [`requests-html`](https://github.com/psf/requests-html) (dynamic HTML / rendering)
  - [`tweepy`](https://www.tweepy.org/) (X/Twitter API)

Install dependencies (versions may vary with your environment):

```bash
pip install requests-html tweepy
```

> **Chromium:** `requests-html` uses Pyppeteer/Chromium for `render()`. The first run may download a browser binary.

---

## Setup

1. **API keys** — Create a four-line text file at `twitterBot/twitterkeys` (no blank lines between secrets):

   ```
   <API key>
   <API key secret>
   <Access token>
   <Access token secret>
   ```

   These map to Tweepy’s OAuth 1.0a credentials. Keep this file out of version control (see `.gitignore`).

2. **Images** — Add photos to `twitterBot/pics/`. The bot chooses one at random per run and removes it after a successful post.

3. **Team / URL** — The scraped URL is set in `main.py`:

   ```python
   url = 'https://clublocker.com/teams/33722/results'
   ```

   Change the team ID if you follow a different program.

---

## Run

From the repository root:

```bash
python main.py
```

---

## Project layout (expected)

| Path | Purpose |
|------|---------|
| `main.py` | Scrape, format result, tweet |
| `twitterBot/twitterkeys` | OAuth credentials (not committed) |
| `twitterBot/pics/` | Images for `update_status_with_media` |

---

## Notes

- **Scope:** The scraper targets the **first** match block on the results page (`match-container` index `0`). Adjust selectors in code if ClubLocker’s markup changes.
- **Compliance:** Scraping is subject to ClubLocker’s terms of use and site policies; use responsibly.
- **API:** The script uses Tweepy’s legacy `API` class and `update_status_with_media`. New X developer tiers or API versions may require updates.
