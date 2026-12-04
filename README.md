# BTCUSDT 4H 30D — QuantConnect Trial Export

**Purpose:** compact, isolated QuantConnect Free compatibility/upload trial only.  
**NOT** Backtest B, NOT strategy optimization, NOT a replacement for A200 dataset.

## Contents
- `btcusdt_4h_last30d.csv` — 180 rows (30 days, 4H candles), 12,270 bytes.
- `manifest.json` — dataset/source metadata and checksums.
- `validation_report.json` — local validation results.
- `README.md` — this file.

## Dataset
- Symbol: `BTCUSDT` (Binance USDT-M perp historical source)
- Timeframe: `4H`
- Period: 2026-11-02T00:00:00Z to 2026-12-01T20:00:00Z (candle open times, UTC)
- Rows: 180 (chronological, no gaps/dups, OHLCV validated against source)
- Columns: `timestamp,open,high,low,close,volume`
  - `timestamp`: UTC ISO8601, candle **open** time (`YYYY-MM-DDTHH:MM:SSZ`)
  - `open/high/low/close`: USDT price, source string precision preserved
  - `volume`: base-asset volume (BTC), source precision preserved
- Candle close time convention: `open_time_ms + 14,400,000 - 1` (closed/finalized historical bar)

## Source (read-only, not modified)
- `HQ\data\a200\candles\BTCUSDT.json` (existing A200 4H dataset)
- Source window: 2021-12-02T00:00:00Z to 2026-12-01T20:00:00Z, 10,956 candles, validation ok/gaps=0/dups=0/ohlc_bad=0.

## QuantConnect Free compatibility (verified against QC docs, NOT runtime-upload verified)
- QC docs (cloud-platform/organizations/resources#12-File-Quotas): Free tier max file size **32 KB**, max 25 files/project; project workspace quota 1 GB (docs). Keep well below 32 KB.
- This export: 1 CSV file, 12,270 bytes (< 32 KB). No split needed.
- Import method (custom streaming data): upload `btcusdt_4h_last30d.csv` to QC Object Store (or project) and read via `SubscriptionDataSource`.

Example PythonData reader (QC Cloud / Lean):

```python
from AlgorithmImports import *

class BtcUsdt4h(PythonData):
    def get_source(self, config, date, is_live_mode):
        return SubscriptionDataSource("btcusdt_4h_last30d.csv", SubscriptionTransportMedium.OBJECT_STORE, FileFormat.CSV)

    def reader(self, config, line, date, is_live_mode):
        if not line or line.startswith("timestamp"):
            return None
        t, o, h, l, c, v = line.split(",")
        bar = BtcUsdt4h()
        bar.symbol = config.symbol
        bar.time = datetime.strptime(t, "%Y-%m-%dT%H:%M:%SZ")
        bar.end_time = bar.time + timedelta(hours=4)
        bar["Open"] = float(o)
        bar["High"] = float(h)
        bar["Low"] = float(l)
        bar["Close"] = float(c)
        bar["Volume"] = float(v)
        bar.value = float(c)
        return bar

# in Initialize():
# self.add_data(BtcUsdt4h, "BTCUSDT4H", Resolution.HOUR)
```

Notes:
- `Resolution.HOUR`/custom: QC schedules by `end_time`; set `end_time = open + 4h`.
- This was **not** executed/uploaded in QuantConnect from this workspace; user should verify import in QC.
- Do not treat this as Backtest B evidence.
