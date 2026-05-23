# MiMo BizAdvisor

AI business consultant for Indonesian SMEs going digital.

## Problem

Indonesian UMKM (Usaha Mikro Kecil Menengah) want to sell online but face decision paralysis:
- Which platform? (Tokopedia, Shopee, TikTok Shop, Instagram, WhatsApp Business)
- How much budget needed?
- What do competitors do?
- How to price products?

MiMo BizAdvisor turns vague business ideas into actionable digital strategy.

## Target Users

- UMKM owners (warung, home bakery, fashion reseller)
- First-time entrepreneurs
- Offline businesses exploring e-commerce
- Side-hustlers testing product-market fit

## Features

### 1. Competitor Intelligence
**Input:** Business category + location (e.g., "kopi susu Bandung", "hijab online Jakarta")  
**Output:**
- Top 5 competitors (Instagram, TikTok, Shopee)
- Price range analysis
- Content strategy patterns (posting frequency, engagement rate)
- Unique selling points (USP) gaps

### 2. Platform Recommender
**Input:** Product type, target audience, budget, tech skill level  
**Output:**
- Ranked platform recommendations with reasoning
- Setup difficulty score (1-10)
- Monthly cost estimate (ads, subscription, tools)
- Expected time-to-first-sale

**Example:**
```
Product: Handmade candles
Budget: Rp 500k/month
Tech skill: Low

Recommendation:
1. Instagram Shop (8/10) - Visual product, low setup, free start
2. TikTok Shop (7/10) - Trending, viral potential, commission-based
3. Shopee (6/10) - Established marketplace, higher competition
```

### 3. Budget Calculator
**Input:** Platform choice, business scale (micro/small/medium)  
**Output:**
- Startup costs (domain, hosting, tools, initial stock)
- Monthly recurring costs (ads, subscription, payment gateway)
- Break-even analysis (units to sell per month)
- ROI timeline estimate

### 4. Content Strategy Generator
**Input:** Business niche, target audience, posting capacity  
**Output:**
- 30-day content calendar
- Post type mix (product, educational, behind-the-scenes, testimonial)
- Caption templates with Indonesian copywriting best practices
- Hashtag strategy (trending + niche)

## Tech Stack

- **Language:** Python 3.11+
- **MiMo API:** `xmtp/mimo-v2.5-pro` via OpenAI-compatible client
- **Data sources:**
  - Web scraping (Instagram, TikTok public profiles)
  - Google Trends API (trending keywords)
  - Local pricing database (manual curated)
- **CLI demo:** `python -m bizadvisor.cli`
- **Future:** Web UI (Streamlit or Next.js)

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e . pytest
pytest -q

# Demo: Competitor analysis
python -m bizadvisor.cli competitor "kopi susu Bandung"

# Demo: Platform recommendation
python -m bizadvisor.cli platform --product "handmade-candles" --budget 500000

# Demo: Content calendar
python -m bizadvisor.cli content --niche "skincare-natural" --days 30
```

## MiMo Integration

MiMo API is used for:
- Natural language competitor analysis summaries
- Platform recommendation reasoning (why X over Y)
- Content caption generation (Indonesian tone, persuasive)
- Budget advice personalization (risk tolerance, growth goals)

Offline mode available for core calculations (pricing, budget, ROI).

## Example Output

```
=== MiMo BizAdvisor: Competitor Intelligence ===

Niche: Kopi Susu Bandung
Analyzed: 12 Instagram accounts, 8 TikTok shops, 5 Shopee stores

Top Competitors:
1. @kopikotabandung (IG: 45k followers, avg 2k likes)
   - Price: Rp 15k-25k per cup
   - USP: Local beans, aesthetic cafe vibes
   - Posting: 3x/week, heavy on Reels

2. @susukopibdg (TikTok: 120k followers, 8% engagement)
   - Price: Rp 12k-20k
   - USP: Delivery-focused, viral packaging
   - Content: Daily posts, trending sounds

Price Range: Rp 12k-25k (median: Rp 18k)
Content Gap: No one focuses on "kopi susu sehat" (low sugar, oat milk)

Recommendation:
- Position as premium healthy alternative (Rp 22k-28k)
- Start with Instagram + TikTok (visual products)
- Budget: Rp 800k/month (Rp 500k ads, Rp 300k packaging)
- Expected break-even: 50 cups/month
```

## Roadmap

- [ ] Scraper for Instagram/TikTok public data
- [ ] Google Trends integration for trending niches
- [ ] Budget calculator with Indonesian tax (PPh, PPN)
- [ ] Platform API integration (Shopee, Tokopedia seller APIs)
- [ ] Multi-language support (English for export businesses)
- [ ] Web UI (Streamlit prototype)

## Why Xiaomi MiMo?

Indonesian UMKM are mobile-first. Many use Xiaomi/Redmi phones as their primary business device. MiMo BizAdvisor can be:
- Pre-installed on HyperOS Business Edition
- Integrated with Xiaomi GetApps store
- Voice-activated via Xiao AI assistant
- Synced with Mi Cloud for business data backup

Target: 10M+ Indonesian UMKM owners using Xiaomi devices.

## License

MIT — Free for personal and commercial use.
