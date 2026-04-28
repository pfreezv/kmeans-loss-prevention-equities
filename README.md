# kmeans-loss-prevention-equities

**K-Means Rolling Regime Detection as a Drawdown Prevention Filter in Defensive Equity Portfolios**

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview / Resumen

**English** · This repository contains the full research code for the paper *"K-Means Rolling Regime Detection as a Drawdown Prevention Filter in Defensive Equity Portfolios: A Comparative Study with Moving Average Rules and a Hybrid Approach"*.

We compare three loss-prevention exit filters applied to a capital-rotation strategy over five U.S. defensive equities (KO, XOM, PEP, PG, JNJ):
- **K-Means** — rolling regime detection (Bear ≥ 3 consecutive days → exit)
- **SMA200** — 200-day simple moving average crossunder
- **Duet AND** — both signals required simultaneously (hybrid approach)

**Core finding:** The Duet AND combination retains 96.8% of buy-and-hold returns (Alpha = −$40 on $2,500 capital) while improving Sharpe ratio to 1.285, by eliminating 62.5% of false-positive exits that K-Means alone generates in bull markets.

---

**Español** · Este repositorio contiene el código completo para el paper *"Detección de Regímenes con K-Means Rolling como Filtro Preventor de Pérdidas en Carteras de Renta Variable Defensiva"*.

Comparamos tres estrategias de filtrado de salida aplicadas a una rotación de capital en cinco acciones defensivas de EE.UU.:
- **K-Means** — detección de régimen rolling (Bear ≥ 3 días consecutivos → salida)
- **SMA200** — cruce del precio por debajo de la media móvil de 200 días
- **Dúo AND** — ambas señales requeridas simultáneamente (enfoque híbrido)

**Hallazgo principal:** El Dúo AND retiene el 96.8% del retorno del Buy & Hold (Alpha = −$40 sobre $2,500 de capital) mejorando el Sharpe ratio a 1.285, al eliminar el 62.5% de las salidas falsas que K-Means solo genera en mercados alcistas.

---

## Results Summary / Resumen de Resultados

**Test Period: January 2025 – April 2026**

| Strategy | PnL ($) | CAGR (%) | Sharpe | Max Drawdown | Alpha ($) | Days Out |
|----------|---------|----------|--------|-------------|-----------|----------|
| Buy & Hold | +1,231 | — | — | −16.8% | — | 0% |
| SMA200 | +324 | 9.8 | 0.485 | −20.8% | −907 | 39% |
| K-Means | +854 | 25.3 | 1.151 | **−10.9%** | −376 | 32% |
| **Duet AND** | **+1,191** | **34.9** | **1.285** | −14.8% | **−40** | **12%** |

> K-Means reduces max drawdown by 5.9pp vs. B&H. SMA200 alone worsens it by 4.0pp.  
> The Duet requires both signals to exit — reducing false exits by 62.5% vs. K-Means alone.

---

## Repository Structure / Estructura del Repositorio

```
kmeans-loss-prevention-equities/
│
├── notebooks/
│   ├── rama_3/
│   │   └── 01_rama3_rotacion.ipynb         # Baseline: K-Means capital rotation
│   └── rama_6/
│       └── 01_rama6_kmeans_vs_sma200.ipynb  # Main experiment: 3-way comparison
│
├── reports/
│   ├── figures/                             # Generated charts (auto-populated)
│   └── paper/
│       └── kmeans_loss_prevention_equities.md  # Full academic paper
│
├── data/
│   └── README.md                            # Instructions to download data
│
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Quick Start / Inicio Rápido

### 1. Clone and install / Clonar e instalar

```bash
git clone https://github.com/[author]/kmeans-loss-prevention-equities.git
cd kmeans-loss-prevention-equities
pip install -r requirements.txt
```

### 2. Download data / Descargar datos

Data is downloaded automatically via `yfinance` on first notebook run. No manual data acquisition required.  
*Los datos se descargan automáticamente con `yfinance` al ejecutar el notebook por primera vez.*

### 3. Run the main experiment / Ejecutar el experimento principal

```bash
jupyter notebook notebooks/rama_6/01_rama6_kmeans_vs_sma200.ipynb
```

Or execute headlessly / O ejecutar sin interfaz:

```bash
jupyter nbconvert --to notebook --execute --inplace \
  notebooks/rama_6/01_rama6_kmeans_vs_sma200.ipynb
```

---

## Methodology / Metodología

### K-Means Rolling Regime Detection

- **Window:** W = 500 trading days, retrained every 21 days (≈ monthly)
- **Features (6):** Log return, log volume diff, SMA20-spread, RSI14, 50d trend indicator, high-low ratio
- **Clusters:** K = 3 (Bull / Neutral / Bear), labeled by mean 5-day forward return
- **Exit rule:** Bear ≥ 3 consecutive days → close position
- **Re-entry rule:** Non-Bear ≥ 2 consecutive days → re-open position

### SMA200

- **Exit:** Close price crosses below 200-day simple moving average
- **Re-entry:** Close price crosses above 200-day simple moving average

### Duet AND (Hybrid)

- **Exit:** (K-Means Bear ≥ 3) **AND** (price < SMA200) — both conditions required
- **Re-entry:** Non-Bear ≥ 2 (K-Means signal only — asymmetric by design)
- **Rationale:** SMA200 acts as a false-positive gate. K-Means fires during short pullbacks within uptrends; requiring SMA200 confirmation suppresses those exits when the long-term trend remains intact.

---

## Paper / Artículo

The full academic paper is available at [`reports/paper/kmeans_loss_prevention_equities.md`](reports/paper/kmeans_loss_prevention_equities.md).

**Title:** K-Means Rolling Regime Detection as a Drawdown Prevention Filter in Defensive Equity Portfolios: A Comparative Study with Moving Average Rules and a Hybrid Approach

**Abstract:** We investigate rolling K-Means clustering as a loss-prevention exit filter in defensive equity portfolios. Comparing it against SMA200 and a hybrid AND-gate combination, we find that K-Means reduces max drawdown by 5.9pp while SMA200 worsens it in bull markets. The Duet AND approach achieves near buy-and-hold parity (Alpha = −$40) by suppressing 62.5% of false-positive K-Means exits.

---

## Research Branches / Ramas de Investigación

This project followed an iterative, branch-based research methodology. Each branch tested a specific hypothesis:

| Branch | Hypothesis | Key Result |
|--------|-----------|-----------|
| Rama 0 | K-Means detects regimes in single equity | Validated: Bear/Bull separation exists |
| Rama 1 | K-Means as entry filter | Falsified: entry filter reduces exposure without adding alpha |
| Rama 2c | K-Means as exit filter | Validated: Sharpe 5.2, only branch with positive Val Alpha |
| Rama 3 | Capital rotation (DEF-5) | Exposure fixed (99.7%), Alpha = −$376 |
| Rama 4 | Price confirmation (SMA20 gate) | Falsified: val/test signal inversion |
| Rama 5 | Universe expansion (+ TLT, GLD) | Falsified: K-Means damages safe-haven positions |
| **Rama 6** | **K-Means vs SMA200 vs Duet** | **Duet Alpha = −$40 (best configuration)** |

---

## Key Findings / Hallazgos Clave

1. **K-Means is a loss preventer, not an alpha generator.** It consistently reduces max drawdown but never generates positive Alpha vs. buy-and-hold across all branches.

2. **SMA200 alone fails in bull markets.** In the 2025 test environment, SMA200 worsened drawdown by 4pp and captured only 26% of benchmark returns.

3. **The Duet AND is the best configuration found.** By gating K-Means exits with SMA200 confirmation, false-positive exits drop from 32% to 12% of asset-days, nearly closing the Alpha gap.

4. **K-Means should not be applied to safe-haven assets (TLT, GLD).** Their regime dynamics are uncorrelated with equity stress; applying the same Bear exit logic produces false exits during their independent uptrends.

---

## Citation / Citación

If you use this code or find this research useful, please cite:

```bibtex
@misc{kmeans_loss_prevention_2026,
  title   = {K-Means Rolling Regime Detection as a Drawdown Prevention Filter 
             in Defensive Equity Portfolios},
  author  = {[Author]},
  year    = {2026},
  url     = {https://github.com/[author]/kmeans-loss-prevention-equities},
  note    = {Independent research. Available on GitHub and SSRN.}
}
```

---

## License / Licencia

MIT License — see [LICENSE](LICENSE) for details.  
Data is sourced from Yahoo Finance via `yfinance` and subject to Yahoo Finance's terms of service.

---

## Contact / Contacto

For questions or collaboration inquiries, please open a GitHub Issue.
