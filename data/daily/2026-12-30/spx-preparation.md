## SPX next-trading-session preparation

Conditional preparation only; no executable recommendation. SPX cash index (^GSPC), index points.
Observation/bar timestamp: 2026-12-30T14:30:00+00:00; retrieved: 2026-12-30T21:26:19.933457+00:00.
Daily bar timestamps identify the session, not necessarily its close time. Before use, verify the cash session is complete,
including early closes, against the official exchange calendar. [Saved data source](https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?range=2y&interval=1d&events=history).

| Level basis | Index points |
|---|---:|
| Completed-session high | 7401.70 |
| Completed-session low | 7300.64 |
| Completed-session close / gap reference | 7331.44 |
| 20-session high | 7436.59 |
| 20-session low | 6885.91 |
| SMA20 | 7246.26 |
| SMA50 | 7386.68 |
| SMA200 | 7402.03 |

Select support below and resistance above the fresh opening SPX from these observed levels;
cluster overlapping levels rather than treating every line as a separate signal. These are reference levels, not predicted turning points.

Thursday, December 31 is the next regular U.S. cash session. NYSE is closed Friday, January 1. [NYSE hours and holidays](https://www.nyse.com/trade/hours-calendars)

| ET | Scheduled catalyst |
|---|---|
| 8:30 a.m. | Initial jobless claims. [December economic calendar](https://www.newyorkfed.org/research/calendars/i-dec26) |
| 11:30 a.m. / 12:45 p.m. | Weekly Economic Index and New York Fed Staff Nowcast, respectively. [December economic calendar](https://www.newyorkfed.org/research/calendars/i-dec26) |
| Thursday | Treasury’s tentative calendar lists year-end settlements. [Treasury auction calendar](https://home.treasury.gov/system/files/221/Tentative-Auction-Schedule.pdf) |

- **Near flat.** Watch 7,331, Wednesday’s close. A holding retest with firmer Nasdaq-100 and IWM favors a move toward 7,377. A failed reclaim weakens that case.
- **Gap up.** A five-minute close over 7,377 and a holding retest with stronger participation opens a test of the 50-day average near 7,387. A move back below 7,377 invalidates it.
- **Gap down.** A failed reclaim after a five-minute break below 7,301 leaves Wednesday’s range behind and brings the 20-day average near 7,246 into view. A sustained reclaim of 7,301 invalidates immediate continuation.
- **No trade.** Wait for fresh structure when an opening gap bypasses the map or index and ETF confirmation diverge. Reassess after claims.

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
