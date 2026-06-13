---
name: "x-tweet-fetcher"
description: "Fetch tweets via URL or timeline via RSS. Zero deps, no API key."
---

# X Tweet Fetcher

Fetch tweets from X/Twitter without authentication. Uses FxTwitter API + RSS.

## What It Can Fetch

| Content Type | Method | Support |
|-------------|--------|---------|
| Regular tweets | API by tweet ID | ✅ Full text + stats |
| Long tweets (Twitter Blue) | API by tweet ID | ✅ Full text |
| X Articles (long-form) | API by tweet ID | ✅ Complete article text |
| Quoted tweets | API by tweet ID | ✅ Included |
| **User timeline (recent ~20)** | **RSS feed** | ✅ Latest posts, no tweet ID needed |
| Stats (likes/RT/views) | API by tweet ID | ✅ Included |

## Two Methods

### Method 1: Single Tweet by URL (existing)

Use `fetch_tweet.py` script:

```bash
python3 scripts/fetch_tweet.py --url "https://x.com/user/status/123456" --text-only
```

See existing docs for details. Returns full JSON with text, stats, articles, quoted tweets.

### Method 2: User Timeline via RSS (NEW)

Fetch a user's recent ~20 tweets without knowing individual tweet IDs.

**Step 1 - Get user info:**

```bash
curl -s "https://api.fxtwitter.com/<username>"
```

Returns JSON with:
- `user.name` — display name
- `user.followers` — follower count
- `user.description` — bio
- `user.verified` — verification status

**Step 2 - Get recent tweets via RSS:**

```bash
curl -s "https://fxtwitter.com/<username>/feed.xml"
```

Returns RSS XML. Each `<item>` contains:
- `title` — truncated preview text
- `link` — full tweet URL (includes tweet ID for Method 1 deep-dive)
- `pubDate` — timestamp in GMT
- `description` — CDATA-wrapped full text in HTML
- `enclosure` — media attachment URL (optional)

**Step 3 - Parse the RSS:**

```python
import sys, xml.etree.ElementTree as ET, re, html

data = sys.stdin.read()
root = ET.fromstring(data)
for item in root.findall('.//item')[:10]:
    link = item.find('link')
    pub = item.find('pubDate')
    desc = item.find('description')
    text = desc.text or ''
    if text:
        text = re.sub(r'<[^>]+>', ' ', text)  # strip HTML
        text = html.unescape(text)             # decode entities
        text = re.sub(r'\s+', ' ', text).strip()
    
    # Extract quoted tweet if present
    quoted = ''
    if '<blockquote>' in (desc.text or ''):
        quoted = '(含引用推文)'
    
    print(f"[{pub.text}]" if pub is not None else "")
    print(text[:500])
    print(f"🔗 {link.text} {quoted}")
    print()
```

**Step 4 - Time conversion:**

RSS `pubDate` is in GMT. Convert to Beijing time: add 8 hours.
Example: `Sat, 13 Jun 2026 04:20:16 GMT` → 北京时间 12:20

**One-liner timeline dump:**

```bash
echo "=== User Info ===" && \
curl -s "https://api.fxtwitter.com/aleabitoreddit" | python3 -c "import json,sys; d=json.load(sys.stdin)['user']; print(f\"{d['name']} (@{d['screen_name']}) — {d['followers']:,} followers\")" && \
echo "" && \
echo "=== Latest Tweets ===" && \
curl -s "https://fxtwitter.com/aleabitoreddit/feed.xml" | python3 -c "
import sys, xml.etree.ElementTree as ET, re, html
data = sys.stdin.read()
root = ET.fromstring(data)
for item in root.findall('.//item')[:10]:
    link = item.find('link')
    pub = item.find('pubDate')
    desc = item.find('description')
    text = desc.text or ''
    if text:
        text = re.sub(r'<[^>]+>', ' ', text)
        text = html.unescape(text)
        text = re.sub(r'\s+', ' ', text).strip()[:300]
    print(f'  [{pub.text}]' if pub is not None else '')
    print(f'  {text}')
    print(f'  {link.text}')
    print()
"
```

## Workflow: Summarize Today's Tweets

For cron jobs or daily summaries:

1. Fetch RSS feed
2. Parse all items
3. Filter by today's date (compare `pubDate` against current date)
4. Extract tickers via regex: `\$[A-Z]+`
5. Translate to Chinese if needed
6. Sort by timestamp descending
7. Output summary (suggested: 200-300 chars in Chinese)

## Limitations

- RSS returns only ~20 most recent tweets, no history search
- No search/filter by keyword
- fxTwitter is a third-party service; stability not guaranteed 100%
- Public accounts only; private/protected accounts won't work
- Cannot fetch reply threads (only counts available)
- Deleted tweets are unavailable

## File Structure

```
skills/x-tweet-fetcher/
├── SKILL.md              (this file)
└── scripts/
    └── fetch_tweet.py    (single file, zero deps, for Method 1)
```
