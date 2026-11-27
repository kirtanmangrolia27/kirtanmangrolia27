# Kirtan Mangrolia

Junior at **Rutgers Business School – New Brunswick**, studying for a B.S. in Finance and a B.S. in Computer Science (May 2028). I'm interested in investment banking, markets and quantitative finance. I build the models from scratch in Python and test them on real data from SEC EDGAR, FRED, Yahoo Finance and academic datasets.

Every project below runs end to end with one command and has unit tests. The results quoted come from the code's own output. Where a strategy didn't work, the README says so.

## Valuation & Corporate Finance
| Project | What it does | Key result | Tech |
|---|---|---|---|
| [DCF + Comps Engine](https://github.com/kirtanmangrolia27/dcf-comps-engine) | DCF from SEC XBRL 10-K data + trading comps, football field, auto-generated equity research note | Home Depot: DCF $213/share vs $362 price, peer EV/EBITDA $254; blended target $234 (SELL) | pandas, SEC EDGAR API, yfinance, ReportLab |
| [LBO Model](https://github.com/kirtanmangrolia27/lbo-model) | Sources & uses, debt schedule with sweep, revolver and interest circularity, IRR/MOIC attribution | Illustrative deal: 17.5% IRR / 2.24x MOIC at 10x in, 10x out | NumPy, pandas, openpyxl |
| [Merger Model](https://github.com/kirtanmangrolia27/merger-model) | Accretion/dilution with consideration mix, purchase price allocation, breakeven synergies | Illustrative deal: −9.3% EPS in Year 1 → +5.1% in Year 3; $379mm synergies to break even | pandas, openpyxl |
| [Three-Statement + FP&A](https://github.com/kirtanmangrolia27/three-statement-fpa-model) | Linked IS/BS/CF with scenarios and revolver, plus budget-vs-actual price/volume/mix bridge | Balances in every year and scenario; downside forces a $41mm revolver draw | pandas, matplotlib |
| [Real Estate Pro Forma](https://github.com/kirtanmangrolia27/real-estate-proforma) | Multifamily value-add acquisition: NOI, debt, DSCR, LP/GP promote waterfall | Illustrative deal: 12.6% levered IRR, 1.78x; LP 11.7% / GP 19.3% | NumPy, pandas |

## Risk & Credit
| Project | What it does | Key result | Tech |
|---|---|---|---|
| [Credit Risk PD Model](https://github.com/kirtanmangrolia27/credit-risk-pd-model) | WoE scorecard vs gradient boosting on 30,000 real card accounts; EL and Basel IRB capital | Test AUC 0.760 (scorecard) / 0.777 (boosting); EL 7.8% and capital 7.4% of EAD | scikit-learn, pandas, SciPy |
| [VaR Risk Engine](https://github.com/kirtanmangrolia27/var-risk-engine) | VaR/ES five ways, component VaR, Kupiec and Christoffersen backtests, stress tests | $10mm portfolio: historical 1-day 99% VaR $238k; normal VaR understates it by ~25% | NumPy, SciPy, yfinance |
| [Yield Curve & Fixed Income](https://github.com/kirtanmangrolia27/yield-curve-fixed-income) | Bootstrapping, Nelson-Siegel, duration/convexity/DV01, key-rate durations, PCA | Level/slope/curvature explain 98.6% of daily Treasury curve moves since 2000 | NumPy, SciPy, FRED |

## Quant & Markets
| Project | What it does | Key result | Tech |
|---|---|---|---|
| [Options Pricing & Greeks](https://github.com/kirtanmangrolia27/options-pricing-greeks) | Black-Scholes, binomial (American), Monte Carlo, implied vol on live SPY chain, delta hedging | Three methods agree within 0.03; SPY 1-month skew +11 vol pts at the 90% strike | NumPy, SciPy, yfinance |
| [Momentum Factor Backtest](https://github.com/kirtanmangrolia27/momentum-factor-backtest) | Sector rotation and trend following net of costs, Fama-French 5 + momentum attribution | No significant alpha; trend following +15.4% in 2008 with −0.10 correlation to SPY | pandas, statsmodels |
| [Portfolio Optimization](https://github.com/kirtanmangrolia27/portfolio-optimization) | Mean-variance, risk parity, Ledoit-Wolf, Black-Litterman, walk-forward test | Out of sample: Black-Litterman Sharpe 0.79 vs 0.61 for sample max-Sharpe | NumPy, SciPy (SLSQP) |
| [Pairs Trading Stat Arb](https://github.com/kirtanmangrolia27/pairs-trading-stat-arb) | Rolling Engle-Granger cointegration screen, OU half-life, z-score trading with costs | Market-neutral (beta −0.01) but −1.8% CAGR after costs, an honest negative result | statsmodels, pandas |

## NLP / Data
| Project | What it does | Key result | Tech |
|---|---|---|---|
| [Lazy Prices: 10-K NLP](https://github.com/kirtanmangrolia27/lazy-prices-10k-nlp) | Extracts 10-K risk factors from EDGAR, measures year-over-year TF-IDF similarity, tests returns | 238 filing pairs; COVID-era rewriting visible (similarity 0.865 → 0.794); no significant return effect in mega-caps | scikit-learn, SEC EDGAR API |

**Tools:** Python (pandas, NumPy, SciPy, scikit-learn, statsmodels, matplotlib), Excel output via openpyxl, Git, pytest.
