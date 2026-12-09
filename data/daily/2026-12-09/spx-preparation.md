## SPX next-trading-session preparation

Conditional preparation only; no executable recommendation. SPX cash index (^GSPC), index points.
Observation/bar timestamp: 2026-12-09T14:30:00+00:00; retrieved: 2026-12-09T21:28:34.727613+00:00.
Daily bar timestamps identify the session, not necessarily its close time. Before use, verify the cash session is complete,
including early closes, against the official exchange calendar. [Saved data source](https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?range=2y&interval=1d&events=history).

| Level basis | Index points |
|---|---:|
| Completed-session high | 7287.51 |
| Completed-session low | 7157.31 |
| Completed-session close / gap reference | 7258.07 |
| 20-session high | 7652.76 |
| 20-session low | 6882.66 |
| SMA20 | 7322.49 |
| SMA50 | 7533.78 |
| SMA200 | 7372.76 |

Select support below and resistance above the fresh opening SPX from these observed levels;
cluster overlapping levels rather than treating every line as a separate signal. These are reference levels, not predicted turning points.

**Calendar/catalyst gate:** Thursday, December 10 is a regular NYSE session. CPI, real earnings and weekly claims are at 8:30 a.m. ET. Broadcom’s Wednesday after-close earnings are an overnight catalyst. [NYSE](https://www.nyse.com/trade/hours-calendars), [CPI](https://www.bls.gov/schedule/2026/12_sched_list.htm), [New York Fed](https://www.newyorkfed.org/research/calendars/i-dec26.html), [Broadcom](https://investors.broadcom.com/news-releases/news-release-details/broadcom-inc-announce-fourth-quarter-and-fiscal-year-2026).

SPX gap reference is 7,258. Support is 7,201–7,205 then 7,157. Resistance is 7,270 then 7,288. Confirm using QQQ above 655.39 or below 641.40 after a five-minute close and retest.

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
