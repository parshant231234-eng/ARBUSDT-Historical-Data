# ARBUSDT 1-Minute Historical Kline Dataset

An institutional-grade, open-source archive of cleaned, standardized, and validated **1-minute intraday historical kline data** for **ARBUSDT** (Binance Spot).

---

## 📊 Dataset Specifications
- **Symbol:** `ARBUSDT`
- **Market:** Binance Spot
- **Timeframe:** 1 Minute (`1m`)
- **Total Months:** `45` months
- **Total Candles:** `1,908,460` 1-minute candles
- **Historical Range:** `2023-03-23 15:00:00` to `2026-11-07 23:59:00` (UTC)
- **Schema:** `timestamp, datetime_utc, open, high, low, close, volume, quote_volume, trade_count, taker_buy_volume, taker_buy_quote_volume`

---

## 🏛️ Directory Hierarchy
```text
ARBUSDT-Historical-Data/
├── README.md
└── 1m/
    └── <YYYY>/
        └── <MM>/
            └── ARBUSDT_1m_<YYYY-MM>.csv
```

---

## ⚡ 1-Line Pandas Stream Loader
Load any month directly from GitHub's raw CDN without cloning the repository:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/parshant231234-eng/ARBUSDT-Historical-Data/main/1m/2026/11/ARBUSDT_1m_2026-11.csv"
df = pd.read_csv(url)
print(df.head())
```
