> **REPLIT AGENT — START BUILDING IMMEDIATELY**
> Read this entire file, then start on Task 1 right now. Do not ask questions. Do not wait for input. Build everything in the task list, commit each completed task with prefix `replit: `, and push to main. When all tasks are done, run the project and verify it works.


# Drop Announcement Pipeline — Replit Agent Build Spec

Build from scratch. Commit with "replit: " prefix.

## Purpose
Monitors product drops (sneakers, streetwear, NFTs) → auto-generates hype content (images, captions, stories) → schedules and posts across social platforms. Built for Trapables, Blazing Tails, and NYC Tailblazers drops.

## Stack
- Python 3.11+, anthropic, requests, beautifulsoup4, schedule, sqlite3, python-dotenv, fal-client

## Tasks

### 1. drop_monitor.py
Monitor sources for upcoming drops:
```python
SOURCES = {
    "sneakers": [
        "https://stockx.com/upcoming",
        "https://www.nike.com/launch",
        "https://www.adidas.com/en/upcoming",
    ],
    "streetwear": [
        "https://www.complex.com/sneakers/upcoming-sneaker-releases",
        "https://hypebeast.com/footwear",
    ],
}
def scan_drops(category="sneakers|streetwear|nft") -> list[dict]:
    """Returns [{name, brand, date, price, url, image_url}]"""
```
Store found drops in `drops.db` (SQLite). Skip duplicates.

### 2. hype_writer.py
Claude generates platform-specific hype copy:
```python
def write_hype(
    drop: dict,
    platform: str,         # instagram | tiktok | twitter | story
    brand_voice: str,      # "blazing-tails" | "trapables" | "nyctailblazers"
    urgency: str,          # "early-notice | countdown | live-now | sold-out"
) -> dict:
    """Returns {caption, hashtags, story_text, tweet}"""
```
System: "You are a hype copywriter for {brand_voice}. Write {platform} content for this drop: {drop}. Urgency: {urgency}. Be authentic, not corporate. Use current slang. Max 150 words."

### 3. asset_generator.py
Generate drop announcement visuals via fal.ai:
```python
def generate_announcement(drop: dict, brand: str, format="post|story|banner") -> str:
    """Generates branded drop announcement image. Returns path."""
```
Uses product image + brand colors overlay via Pillow. Falls back to fal.ai generation if no product image.

### 4. countdown_scheduler.py
Schedule a multi-post countdown campaign for a drop:
```python
def schedule_campaign(drop: dict, brand: str, platforms: list[str]) -> list[dict]:
    """
    Creates posting schedule:
    - T-7 days: "Coming soon" teaser
    - T-3 days: Details reveal
    - T-24h: Countdown hype
    - T-1h: Final reminder
    - T+0: GO LIVE post
    - T+1h: Sell-out announcement (if sold out)
    Returns list of scheduled post dicts → saves to content-scheduler-pipeline queue
    """
```

### 5. affiliate_tracker.py
Add affiliate/referral links to posts:
```python
def wrap_link(url: str, brand: str, platform: str) -> str:
    """Appends UTM params: ?utm_source={platform}&utm_campaign={brand}&utm_medium=social"""
```

### 6. main.py CLI
```
python main.py scan --category sneakers
python main.py announce --drop "Air Jordan 1 Retro High OG" --brand trapables --platforms instagram,twitter
python main.py campaign --drop "Blazing Tails Summer Drop" --brand blazing-tails --date "2026-07-04"
python main.py monitor  # continuous monitoring daemon, posts automatically
```

### 7. requirements.txt
```
anthropic>=0.39.0
requests>=2.31.0
beautifulsoup4>=4.12.0
fal-client>=0.5.0
schedule>=1.2.0
python-dotenv>=1.0.0
tqdm>=4.66.0
```

### 8. .env.example
```
ANTHROPIC_API_KEY=
FAL_KEY=
INSTAGRAM_ACCESS_TOKEN=
TWITTER_API_KEY=
TWITTER_API_SECRET=
TWITTER_ACCESS_TOKEN=
TWITTER_ACCESS_SECRET=
```