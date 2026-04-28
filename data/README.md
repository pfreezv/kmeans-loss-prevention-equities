# Data / Datos

## English

All price data used in this project is sourced from **Yahoo Finance** via the `yfinance` Python library and is **not included in this repository** in compliance with Yahoo Finance's terms of service.

Data is downloaded automatically on the first run of any notebook. A local cache is created in `data/raw/` as `.parquet` files to avoid repeated downloads.

### Assets

| Ticker | Name | Sector |
|--------|------|--------|
| KO | Coca-Cola Company | Consumer Staples |
| XOM | ExxonMobil Corporation | Energy |
| PEP | PepsiCo, Inc. | Consumer Staples |
| PG | Procter & Gamble Co. | Consumer Staples |
| JNJ | Johnson & Johnson | Healthcare |

### Sample Period

- **Full range:** 2015-01-01 – 2026-04-24 (2,844 trading days)
- **Train:** 2015-01-01 – 2022-12-31
- **Validation:** 2023-01-01 – 2024-12-31
- **Test:** 2025-01-01 – 2026-04-24

### Manual Download

If automatic download fails, run:

```python
import yfinance as yf
tickers = ['KO', 'XOM', 'PEP', 'PG', 'JNJ']
for t in tickers:
    df = yf.download(t, start='2015-01-01', end='2026-04-25', auto_adjust=True)
    df.to_parquet(f'data/raw/{t}_daily.parquet')
```

---

## Español

Todos los datos de precios utilizados en este proyecto provienen de **Yahoo Finance** mediante la librería Python `yfinance` y **no están incluidos en este repositorio** en cumplimiento de los términos de servicio de Yahoo Finance.

Los datos se descargan automáticamente en la primera ejecución de cualquier notebook. Se crea una caché local en `data/raw/` en formato `.parquet` para evitar descargas repetidas.

### Activos

| Ticker | Nombre | Sector |
|--------|--------|--------|
| KO | Coca-Cola Company | Consumo básico |
| XOM | ExxonMobil Corporation | Energía |
| PEP | PepsiCo, Inc. | Consumo básico |
| PG | Procter & Gamble Co. | Consumo básico |
| JNJ | Johnson & Johnson | Salud |

### Descarga Manual

Si la descarga automática falla, ejecuta:

```python
import yfinance as yf
tickers = ['KO', 'XOM', 'PEP', 'PG', 'JNJ']
for t in tickers:
    df = yf.download(t, start='2015-01-01', end='2026-04-25', auto_adjust=True)
    df.to_parquet(f'data/raw/{t}_daily.parquet')
```
