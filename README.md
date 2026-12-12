# TikTok Trends Dataset – Trending Videos, Creators & Topics by Country

* Down for the next few days
**Automated TikTok trending data scraper** collecting real-time **TikTok trends**, **viral videos**, **trending creators**, and **trending topics/hashtags** across 13 major countries.

This repository provides structured, cleaned, and historical **TikTok trend data** for research, data analysis, machine learning, content strategy, and social media intelligence.

---

## Features

- Real-time **TikTok trending videos**
- **Trending TikTok creators** by country
- **Trending topics & hashtags**
- Multi-country / regional TikTok data
- Historical trend tracking
- Clean JSON format (no media URLs)
- Automatically updated every 6 hours

---

## Supported Countries

| Code | Country            |
|------|--------------------|
| US   | United States      |
| DE   | Germany            |
| GB   | United Kingdom     |
| FR   | France             |
| BR   | Brazil             |
| ES   | Spain              |
| IT   | Italy              |
| AU   | Australia          |
| KR   | South Korea        |
| ID   | Indonesia          |
| PH   | Philippines        |
| CA   | Canada             |
| MX   | Mexico             |

---

## Dataset Structure

```text
data/
├── video/          # Trending TikTok videos
│   ├── US/
│   │   ├── latest.json
│   │   └── history/
│   ├── DE/
│   └── ...
├── creator/        # Trending TikTok creators
│   ├── US/
│   ├── DE/
│   └── ...
└── topic/          # Trending TikTok topics & hashtags
    ├── US/
    ├── DE/
    └── ...
```

### File Types

- `latest.json` → Current trending snapshot
- `history/YYYY-MM-DD_HH-MM-SS.json` → Historical snapshots for trend analysis

All media links (covers, avatars, video URLs) are removed. Only structured ranking and engagement data is stored.

---

## Use Cases

- TikTok trend analysis
- Viral content research
- Creator discovery & influencer marketing
- Regional content strategy
- Social media analytics
- Machine learning / trend prediction models
- Hashtag & topic research
- Competitive intelligence
- Cultural & market research

---

## Keywords

`tiktok` `tiktok trends` `trending tiktok` `tiktok scraper` `tiktok data` `tiktok api` `viral videos` `trending creators` `tiktok creators` `trending hashtags` `tiktok hashtags` `social media trends` `trend analysis` `data scraping` `tiktok analytics` `content research` `influencer data` `regional trends` `tiktok dataset` `open data` `json dataset` `social listening` `content strategy` `viral content` `creator economy`

---

## Hugging Face Dataset

Full dataset also available on Hugging Face:

**→ [https://huggingface.co/datasets/EinzzCookie/TikTok-Trends](https://huggingface.co/datasets/EinzzCookie/TikTok-Trends)**

---

## Automation

This repository is automatically updated by a GitHub Action that:

1. Fetches the latest TikTok trending data from `einzzcookie.org`
2. Cleans URL fields
3. Saves country-level JSON files
4. Pushes updates to GitHub + Hugging Face

Update frequency: **every 6 hours**

---

## License

Data is provided for research, analysis, and educational purposes.
