## SPX next-trading-session preparation

Conditional preparation only; no executable recommendation. SPX cash index (^GSPC), index points.
Observation/bar timestamp: 2026-12-01T14:30:00+00:00; retrieved: 2026-12-01T21:33:45.140083+00:00.
Daily bar timestamps identify the session, not necessarily its close time. Before use, verify the cash session is complete,
including early closes, against the official exchange calendar. [Saved data source](https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?range=2y&interval=1d&events=history).

| Level basis | Index points |
|---|---:|
| Completed-session high | 7417.36 |
| Completed-session low | 7350.23 |
| Completed-session close / gap reference | 7404.20 |
| 20-session high | 7715.57 |
| 20-session low | 6882.66 |
| SMA20 | 7383.34 |
| SMA50 | 7582.40 |
| SMA200 | 7359.67 |

Select support below and resistance above the fresh opening SPX from these observed levels;
cluster overlapping levels rather than treating every line as a separate signal. These are reference levels, not predicted turning points.

**Calendar/catalyst gate:** Wednesday, December 2 is a regular NYSE session. ADP is at 8:15 a.m. ET, the Labor Market Tightness Index at 9:00 a.m. ET and Salesforce reports after the 4:00 p.m. ET close. Material Fed appearances or Treasury events were not independently confirmed. Reassess after releases. [NYSE](https://www.nyse.com/trade/hours-calendars), [New York Fed](https://www.newyorkfed.org/research/calendars/i-dec26.html), [Salesforce](https://investor.salesforce.com/news/news-details/2026/Salesforce-Announces-Date-of-Third-Quarter-Fiscal-2027-Earnings-Release-and-Webcast/default.aspx).

Use 7,404 for the gap reference, 7,417 for resistance, 7,383 for the first downside trend check and 7,350–7,360 for clustered support. Confirm with QQQ above 670.98 on an upside break or below 659.50 on a downside break. Use a five-minute close and retest before treating a break as sustained.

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
