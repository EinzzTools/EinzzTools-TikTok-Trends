# TikTok Trends Dataset – Videos, Creators & Topics by Country

**Automated TikTok trending snapshots** for research and analysis: viral videos, creators, and topics/hashtags across **13 countries**.

Powered by **[EinzzTools](https://einzzcookie.org/) paid API** · `GET /v1/trends`

---

## Features

- Trending **videos**, **creators**, and **topics / hashtags**
- Multi-country coverage
- Historical snapshots every **6 hours** (GitHub Actions)
- Clean **JSON** (media/CDN URLs stripped)
- Optional mirror to **Hugging Face** datasets

---

## Supported countries

| Code | Country |
|------|---------|
| US | United States |
| DE | Germany |
| GB | United Kingdom |
| FR | France |
| BR | Brazil |
| ES | Spain |
| IT | Italy |
| AU | Australia |
| KR | South Korea |
| ID | Indonesia |
| PH | Philippines |
| CA | Canada |
| MX | Mexico |

---

## Dataset layout

```text
data/
├── video/
│   ├── US/
│   │   ├── latest.json
│   │   └── history/YYYY-MM-DD_HH-MM-SS.json
│   └── …
├── creator/
└── topic/
```

---

## How the scraper works

1. Runs every 6 hours (or manual dispatch)
2. Calls the **paid API** with secrets `API_USER` / `API_KEY`:

```http
GET https://einzzcookie.org/v1/trends?type=video|creator|topic&region=ALL_WORKING&vertical=All
X-Email: …
X-Api-Key: …
```

3. Saves each country under `data/{type}/{region}/`
4. Commits to GitHub; optionally uploads to Hugging Face

Legacy alias: `/v1/other/trending` (same handler).

---

## Paid API usage

```bash
# Single country
curl -s 'https://einzzcookie.org/v1/trends?type=video&region=US&pageSize=12' \
  -H 'X-Email: you@example.com' \
  -H 'X-Api-Key: einzztools-xxxxxxxx'

# All 13 countries (one quota unit)
curl -s 'https://einzzcookie.org/v1/trends?type=creator&region=ALL_WORKING' \
  -H 'X-Email: you@example.com' \
  -H 'X-Api-Key: einzztools-xxxxxxxx'
```

| Param | Values |
|-------|--------|
| `type` | `video` · `creator` · `topic` |
| `region` | `US`…`MX` · `ALL` · **`ALL_WORKING`** |
| `vertical` | `All` · `Lifestyle` · `Entertainment` |
| `pageNum` / `pageSize` | video & creator |
| `cursor` / `count` | topic |

Free browser tool (not used by this Action): `GET /api/tools/trends` (Turnstile).

---

## Secrets

| Secret | Required |
|--------|----------|
| `API_USER` | yes (`X-Email`) |
| `API_KEY` | yes (`X-Api-Key`) |
| `HF_TOKEN` / `HF_USERNAME` / `HF_DATASET` | optional HF upload |

A full run costs **3** daily quota units (video + creator + topic with `ALL_WORKING`).

---

## Disclaimer

Unofficial dataset via EinzzTools / TikTok Creator Studio. Not affiliated with TikTok / ByteDance.
