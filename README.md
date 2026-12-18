# Star Wars Unlimited Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Star Wars: Unlimited set (**28 sets**, **11,020 cards**).

**Browse the full [Star Wars Unlimited Card Database](https://starwars.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Star Wars: Unlimited set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://starwars.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Star-Wars-Unlimited-Card-CSV/main/sets/SWU-Spark-of-Rebellion.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Star-Wars-Unlimited-Card-CSV/main/sets/SWU-Spark-of-Rebellion.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Star-Wars-Unlimited-Card-CSV/main/sets/SWU-Spark-of-Rebellion.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Star-Wars-Unlimited-Card-CSV/main/sets/SWU-Spark-of-Rebellion.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Star Wars Unlimited Card Database](https://starwars.tradingcarddex.com/database) covers every Star Wars: Unlimited set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Star Wars Unlimited Card Database](https://starwars.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Star Wars Unlimited Card CSV Index

**Total: 28 sets (11,020 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [2024 Convention Exclusive](https://starwars.tradingcarddex.com/sets/2024-convention-exclusive-card-list) | 6 | [`sets/SWU-2024-Convention-Exclusive.csv`](sets/SWU-2024-Convention-Exclusive.csv) |
| [2025 Convention Exclusive](https://starwars.tradingcarddex.com/sets/2025-convention-exclusive-card-list) | 6 | [`sets/SWU-2025-Convention-Exclusive.csv`](sets/SWU-2025-Convention-Exclusive.csv) |
| [2025 Gift Box](https://starwars.tradingcarddex.com/sets/2025-gift-box-card-list) | 4 | [`sets/SWU-2025-Gift-Box.csv`](sets/SWU-2025-Gift-Box.csv) |
| [A Lawless Time](https://starwars.tradingcarddex.com/sets/a-lawless-time-card-list) | 990 | [`sets/SWU-A-Lawless-Time.csv`](sets/SWU-A-Lawless-Time.csv) |
| [A Lawless Time: Weekly Play Promos](https://starwars.tradingcarddex.com/sets/a-lawless-time-weekly-play-promos-card-list) | 40 | [`sets/SWU-A-Lawless-Time-Weekly-Play-Promos.csv`](sets/SWU-A-Lawless-Time-Weekly-Play-Promos.csv) |
| [Ashes of the Empire](https://starwars.tradingcarddex.com/sets/ashes-of-the-empire-card-list) | 975 | [`sets/SWU-Ashes-of-the-Empire.csv`](sets/SWU-Ashes-of-the-Empire.csv) |
| [Event Exclusive Promos](https://starwars.tradingcarddex.com/sets/event-exclusive-promos-card-list) | 4 | [`sets/SWU-Event-Exclusive-Promos.csv`](sets/SWU-Event-Exclusive-Promos.csv) |
| [Gamegenic Promos](https://starwars.tradingcarddex.com/sets/gamegenic-promos-card-list) | 6 | [`sets/SWU-Gamegenic-Promos.csv`](sets/SWU-Gamegenic-Promos.csv) |
| [Homeworlds](https://starwars.tradingcarddex.com/sets/homeworlds-card-list) | 978 | [`sets/SWU-Homeworlds.csv`](sets/SWU-Homeworlds.csv) |
| [Icons 2027 Edition](https://starwars.tradingcarddex.com/sets/icons-2027-edition-card-list) | 572 | [`sets/SWU-Icons-2027-Edition.csv`](sets/SWU-Icons-2027-Edition.csv) |
| [Intro Battle Hoth](https://starwars.tradingcarddex.com/sets/intro-battle-hoth-card-list) | 104 | [`sets/SWU-Intro-Battle-Hoth.csv`](sets/SWU-Intro-Battle-Hoth.csv) |
| [Judge Promos](https://starwars.tradingcarddex.com/sets/judge-promos-card-list) | 36 | [`sets/SWU-Judge-Promos.csv`](sets/SWU-Judge-Promos.csv) |
| [Jump to Lightspeed](https://starwars.tradingcarddex.com/sets/jump-to-lightspeed-card-list) | 1175 | [`sets/SWU-Jump-to-Lightspeed.csv`](sets/SWU-Jump-to-Lightspeed.csv) |
| [Jump to Lightspeed - Weekly Play Promos](https://starwars.tradingcarddex.com/sets/jump-to-lightspeed-weekly-play-promos-card-list) | 40 | [`sets/SWU-Jump-to-Lightspeed-Weekly-Play-Promos.csv`](sets/SWU-Jump-to-Lightspeed-Weekly-Play-Promos.csv) |
| [Legends of the Force](https://starwars.tradingcarddex.com/sets/legends-of-the-force-card-list) | 1197 | [`sets/SWU-Legends-of-the-Force.csv`](sets/SWU-Legends-of-the-Force.csv) |
| [Legends of the Force: Weekly Play Promos](https://starwars.tradingcarddex.com/sets/legends-of-the-force-weekly-play-promos-card-list) | 40 | [`sets/SWU-Legends-of-the-Force-Weekly-Play-Promos.csv`](sets/SWU-Legends-of-the-Force-Weekly-Play-Promos.csv) |
| [Organized Play Promos](https://starwars.tradingcarddex.com/sets/organized-play-promos-card-list) | 131 | [`sets/SWU-Organized-Play-Promos.csv`](sets/SWU-Organized-Play-Promos.csv) |
| [Prerelease Promos](https://starwars.tradingcarddex.com/sets/prerelease-promos-card-list) | 6 | [`sets/SWU-Prerelease-Promos.csv`](sets/SWU-Prerelease-Promos.csv) |
| [Secrets of Power](https://starwars.tradingcarddex.com/sets/secrets-of-power-card-list) | 1313 | [`sets/SWU-Secrets-of-Power.csv`](sets/SWU-Secrets-of-Power.csv) |
| [Sector and Regional Promos: Season 1](https://starwars.tradingcarddex.com/sets/sector-and-regional-promos-season-1-card-list) | 255 | [`sets/SWU-Sector-and-Regional-Promos-Season-1.csv`](sets/SWU-Sector-and-Regional-Promos-Season-1.csv) |
| [Shadows of the Galaxy](https://starwars.tradingcarddex.com/sets/shadows-of-the-galaxy-card-list) | 979 | [`sets/SWU-Shadows-of-the-Galaxy.csv`](sets/SWU-Shadows-of-the-Galaxy.csv) |
| [Shadows of the Galaxy: Weekly Play Promos](https://starwars.tradingcarddex.com/sets/shadows-of-the-galaxy-weekly-play-promos-card-list) | 28 | [`sets/SWU-Shadows-of-the-Galaxy-Weekly-Play-Promos.csv`](sets/SWU-Shadows-of-the-Galaxy-Weekly-Play-Promos.csv) |
| [Spark of Rebellion](https://starwars.tradingcarddex.com/sets/spark-of-rebellion-card-list) | 983 | [`sets/SWU-Spark-of-Rebellion.csv`](sets/SWU-Spark-of-Rebellion.csv) |
| [Spark of Rebellion: Weekly Play Promos](https://starwars.tradingcarddex.com/sets/spark-of-rebellion-weekly-play-promos-card-list) | 29 | [`sets/SWU-Spark-of-Rebellion-Weekly-Play-Promos.csv`](sets/SWU-Spark-of-Rebellion-Weekly-Play-Promos.csv) |
| [Store Showdown Promos](https://starwars.tradingcarddex.com/sets/store-showdown-promos-card-list) | 27 | [`sets/SWU-Store-Showdown-Promos.csv`](sets/SWU-Store-Showdown-Promos.csv) |
| [Twilight of the Republic](https://starwars.tradingcarddex.com/sets/twilight-of-the-republic-card-list) | 981 | [`sets/SWU-Twilight-of-the-Republic.csv`](sets/SWU-Twilight-of-the-Republic.csv) |
| [Twilight of the Republic: Weekly Play Promos](https://starwars.tradingcarddex.com/sets/twilight-of-the-republic-weekly-play-promos-card-list) | 31 | [`sets/SWU-Twilight-of-the-Republic-Weekly-Play-Promos.csv`](sets/SWU-Twilight-of-the-Republic-Weekly-Play-Promos.csv) |
| [Twin Suns](https://starwars.tradingcarddex.com/sets/twin-suns-card-list) | 84 | [`sets/SWU-Twin-Suns.csv`](sets/SWU-Twin-Suns.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
