## SPX next-trading-session preparation

Conditional preparation only; no executable recommendation. SPX cash index (^GSPC), index points.
Observation/bar timestamp: 2026-12-31T14:30:00+00:00; retrieved: 2027-01-01T16:18:56.414814+00:00.
Daily bar timestamps identify the session, not necessarily its close time. Before use, verify the cash session is complete,
including early closes, against the official exchange calendar. [Saved data source](https://finance.yahoo.com/quote/%5EGSPC/history/?ltr=1).

| Level basis | Index points |
|---|---:|
| Completed-session high | 7322.60 |
| Completed-session low | 7217.92 |
| Completed-session close / gap reference | 7265.61 |
| 20-session high | 7436.59 |
| 20-session low | 6885.91 |
| SMA20 | 7239.48 |
| SMA50 | 7377.74 |
| SMA200 | 7404.78 |

For the January 4 open, recheck SPX against the 7,218–7,239 support cluster, 7,323 December 31 high, 7,378–7,405 moving-average resistance, and 7,437 swing high. If below the near-term cluster, the next observed swing low is 6,885.91. These are reference levels, not predictions. Confirm using fresh opening spot, not the December 31 close.

**Calendar/catalyst gate — Monday January 4, 2027:** [NYSE calendar](https://www.nyse.com/trade/hours-calendars) confirms the January 1 holiday, then a regular Monday session (09:30–16:00 ET). The [ISM official calendar](https://www.ismworld.org/supply-management-news-and-reports/reports/rob-report-calendar/) moves the report to Tuesday Jan 5, 10:00 ET; do not treat it as a Monday release. [New York Fed January calendar](https://www.newyorkfed.org/research/calendars/i-jan27.html) has no listed NY Fed January 4 event. That is not proof of an empty macro calendar. Confirm S&P Global PMI timing, Treasury announcements, any Fed appearance or company release against primary calendars before entry; these were not all independently verified at the cutoff. If still unresolved, retain the no-trade gate. Weekend energy and geopolitical developments can alter the open; reassess using current spot and rates. No January data outcomes are used.

| Opening scenario | Conditional behavior and confirmation | Invalidation / possible defined-risk structure |
|---|---|---|
| Gap down below completed close | At mapped support, wait for a touch, reclaim and a five-minute close above it, then a retest that holds. A break below support followed by a failed reclaim instead supports a downside continuation case. | Bullish case invalid on a five-minute close back below reclaimed support; consider a call debit spread only after confirmation. Bearish case invalid on a reclaim/hold above broken support; consider a put debit spread. |
| Gap up above completed close | At mapped resistance, rejection plus a five-minute close below and failed retest supports a fade. A five-minute breakout close above resistance followed by a holding retest supports continuation. | Fade invalid on reclaim/hold above resistance; possible put debit spread. Continuation invalid on close back below breakout level; possible call debit spread. |
| Flat near close / inside completed range | Flat tolerance must be explicitly set using fresh opening conditions; inside refers to the completed high/low and may overlap a small gap. Wait for range-edge rejection/reclaim, or a five-minute range break and holding retest. | Reversal invalid beyond rejected range edge; breakout invalid back inside range. Directional debit spread only after confirmation; staying flat is valid. |

**No trade:** mere touch without confirmation; conflicting signals; chop in the middle of the range;
gap beyond all mapped levels without a new intraday structure; stale/delayed index quotes; unknown catalysts;
imminent major release; absent/illiquid chain or excessive spread; insufficient time before expiration.
SPX has no directly traded volume or native traded VWAP. SPY volume/VWAP or ES futures volume/VWAP,
if separately sourced and timestamped, are labeled participation proxies, never SPX prices or SPX volume.

**SPX risk cap:** USD 500 maximum loss per trade including fees when known. Require quantity × multiplier × actual debit + all fees ≤ 500 for debit verticals; unknown premium/fees means eligibility is unconfirmed.

**0DTE gate:** Fresh opening SPX, actual same-day option chains, bid/ask, expiration and settlement type
are required before any strikes, premiums, widths or sizing can be evaluated. No probabilities are assigned.
For a same-expiry debit vertical, maximum theoretical loss is debit paid times the contract multiplier plus costs;
maximum theoretical gain is (width minus debit) times multiplier less costs. Confirm positive debit below width.
Credit verticals are an alternative only with confirmed rejection/hold and actual executable quotes;
maximum theoretical loss is (width minus credit) times multiplier plus costs. Stops do not guarantee fills.
Rapid gamma, time decay and slippage can consume the full defined risk. No naked options.
SPX options are cash settled and European exercise; verify AM versus PM settlement and last trading time
for the exact series. The cash close is not the AM special settlement value (SET).
[Cboe contract specifications](https://www.cboe.com/en/tradable-products/sp-500/spx-options/spx-specifications/).
