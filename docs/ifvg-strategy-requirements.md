# Requirements: ICT "Sweep → Inversion" IFVG Model (NY session)

Status: draft v0.1 · Platform: not decided (requirements are platform-agnostic)

## 1. Chosen strategy and why

The indicator implements the **IFVG Reversal Model**: during the New York session, price
**sweeps an obvious liquidity level**, displaces away and leaves a **Fair Value Gap (FVG)** in the
sweep leg, then **closes back through that FVG**. The failed FVG becomes an **Inverse FVG (IFVG)**
and is the entry zone for a reversal toward the opposite liquidity.

Why this one: it is the most consistently described IFVG model across public sources (TradeZella's
"IFVG Trading Model", the open-source "Inversion Fair Value Gap Model [PJ Trades]" script, and the
"A+ IFVG Entry Model"), and every step can be defined mechanically, which suits an indicator.
Discretionary parts of ICT (e.g. "is the draw on liquidity obvious?") are turned into explicit
parameters below.

## 2. Definitions

| Term | Rule |
|---|---|
| Candle *i* | Bars indexed oldest → newest; *c1, c2, c3* are three consecutive closed bars, *c3* most recent. |
| Bullish FVG | `low(c3) > high(c1)`. Zone = `[high(c1), low(c3)]`. |
| Bearish FVG | `high(c3) < low(c1)`. Zone = `[high(c3), low(c1)]`. |
| FVG size filter | `top − bottom ≥ minGapATR × ATR(atrLen)` (and optionally ≥ `minGapTicks`). |
| Displacement filter (optional) | `body(c2) ≥ dispBodyATR × ATR` and `body(c2)/range(c2) ≥ dispBodyRatio`. |
| CE (consequent encroachment) | Midpoint of the zone. |
| Swing high / low | Fractal pivot: bar high (low) is the highest (lowest) of `swingLen` bars on each side. Confirmed only after `swingLen` bars. |
| Liquidity level | Any of: prior swing high/low, previous day high/low (PDH/PDL), Asia and London session high/low, NY midnight open is shown as reference only. Selectable. |
| Sweep | A bar trades beyond a liquidity level (wick) by ≥ `sweepMinTicks`. If `sweepRequireCloseBack` = true the same or next bar must close back inside the level. Buy-side sweep (BSL) → short context; sell-side sweep (SSL) → long context. |
| Inversion (IFVG) | **Bullish IFVG**: a bearish FVG where a later bar **closes above its top**. **Bearish IFVG**: a bullish FVG where a later bar **closes below its bottom**. Wicks through do not count (body close required). Must occur within `inversionMaxBars` of the FVG forming. |
| IFVG invalidation | Bullish IFVG invalid once a bar closes below its bottom (bearish: closes above its top), or after `ifvgExpiryBars`, or at session end. |
| FVG mitigation (display) | Configurable: wick touch, CE touch, or full fill; source = wick or close. |

## 3. Setup sequence (state machine per direction)

Long setup (short is the mirror):

1. **Window** – current bar is inside an enabled trading window (default NY AM 09:30–11:00 America/New_York).
2. **Bias (optional)** – HTF bias is bullish or "both" (see §5).
3. **Sweep** – an SSL level is swept (rule above). Store `sweepLow` = lowest low of the sweep leg.
4. **FVG in the sweep leg** – a *bearish* FVG formed in the down-leg into the sweep (between the last swing high before the sweep and the sweep bar, or up to `fvgLookbackBars` after the sweep).
   If `firstFvgOnly` = true, use only the first qualifying FVG of the leg; if `rejectMultipleFvg` = true, skip the setup when the leg holds more than `maxFvgInLeg` FVGs (TradeZella notes multiple gaps lower accuracy).
5. **Inversion** – a bar closes above that bearish FVG's top within `inversionMaxBars` and within `maxBarsSweepToInversion` of the sweep → **signal bar**. Bearish FVG is now a bullish IFVG.
6. **Signal** emitted once per setup; setup resets on invalidation, window end, or after a trade closes. Cooldown `cooldownBars` between signals.

Sweep must happen before inversion; an inversion with no sweep is drawn (if enabled) but does not signal unless `requireSweep` = false.

## 4. Entry, stop, targets, management

**Entry modes** (`entryMode`):
- `close` – market at close of the signal bar (PJ Trades style).
- `retest` – limit at IFVG edge (top for longs) or CE; valid for `retestMaxBars`, cancelled if IFVG invalidates first (TradeZella style).

**Stop** (`stopMode`):
- `sweep` (default) – beyond the sweep extreme ± `stopBufferTicks` (or `stopBufferATR × ATR`).
- `ifvg` – beyond the far side of the IFVG ± buffer.
- `swing` – nearest confirmed opposite swing ± buffer.

**Targets**:
- TP1 = nearest opposite internal liquidity (next swing high for longs) beyond entry.
- TP2 = next major liquidity (session high / PDH or `tp2SwingRank`-th swing), or fixed `rrTarget` × risk if `targetMode = rr`.
- `minRR`: skip the signal if (TP2 − entry)/(entry − stop) < `minRR` (default 2.0).

**Management**:
- Move stop to breakeven when TP1 hits (`beAtTp1` = true) or at `beAtR` R.
- Optional partial close `tp1PartialPct` (default 50%).
- Close any open trade at `flatTime` (default 15:55 NY) if `forceFlat` = true.

## 5. Filters

| Filter | Default | Notes |
|---|---|---|
| Trading windows | NY AM 09:30–11:00 on; London 02:00–05:00 off; NY PM 13:30–16:00 off | All times America/New_York, DST-aware. |
| Killzone/macro highlight | 09:50–10:10, 10:50–11:10 | Can be used as a "bonus" grade, not mandatory. |
| HTF bias | `manual` (both) | Modes: manual (bull/bear/both), `htfStructure` (last HTF break of structure on `biasTF`, default 1H), `htfFvg` (price inside/respecting HTF FVG), `ma` (price vs EMA on `biasTF`). |
| HTF FVG confluence | off | Signal grade +1 if inversion happens inside/after tapping an FVG on `htfFvgTF` (default 15m/1H). |
| SMT divergence | off | Compare with `smtSymbol` (e.g. ES vs NQ): one makes a new low at the sweep and the other does not. Grade +1. |
| Multi-level sweep | — | Grade +1 if one push sweeps two same-side levels. |
| News blackout | off | Manual list of times; no signals within ±`newsMinutes`. |
| Max signals per session | 2 | |

**Grade**: A = sweep + FVG + inversion inside window and bias; A+ = A + one confluence (HTF FVG, SMT, multi-sweep, macro); A++ = A + two or more. `minGrade` filter.

## 6. Timeframes and markets

- Execution TF: 1m–5m (default 3m or 5m); inversion must be confirmed on the same TF the FVG came from.
- Context TF: 1H / 4H for bias and draw on liquidity.
- Markets: index futures (NQ, ES), also FX/crypto; session times must be configurable for 24h markets.
- Indicator must work on any symbol; tick size taken from the instrument.

## 7. Parameters (inputs) with defaults

| Group | Name | Default |
|---|---|---|
| FVG | `atrLen` 14, `minGapATR` 0.1, `minGapTicks` 0, `dispBodyATR` 0 (off), `dispBodyRatio` 0.5, `fvgLookbackBars` 10, `firstFvgOnly` true, `rejectMultipleFvg` false, `maxFvgInLeg` 1 |
| IFVG | `inversionMaxBars` 20, `ifvgExpiryBars` 60, `mitigationMode` CE, `mitigationSource` wick |
| Liquidity | `swingLen` 5, levels = swings + PDH/PDL + Asia + London, `sweepMinTicks` 1, `sweepRequireCloseBack` false, `maxBarsSweepToInversion` 30, `requireSweep` true |
| Session | windows above, `timezone` America/New_York, `forceFlat` false, `flatTime` 15:55, `maxSignalsPerSession` 2, `cooldownBars` 5 |
| Bias | `biasMode` manual-both, `biasTF` 60, `htfFvgTF` 15 |
| Trade | `entryMode` close, `retestMaxBars` 10, `stopMode` sweep, `stopBufferTicks` 2, `stopBufferATR` 0, `targetMode` liquidity, `rrTarget` 2, `minRR` 2, `beAtTp1` true, `tp1PartialPct` 50 |
| SMT | `smtEnabled` false, `smtSymbol` "", `smtLookback` 20 |
| Display | toggles + colors for each element below, `showLastN` 10 |

## 8. Visuals

- FVG boxes (bull/bear colors), extended right until mitigated/expired; optional CE line.
- IFVG boxes in a distinct color/style (e.g. dashed border), label "IFVG", extended until invalidated.
- Liquidity levels as horizontal lines with labels (PDH, PDL, Asia H/L, London H/L, swing H/L); swept levels change style (e.g. crossed/dimmed) with an "x" marker at the sweep bar.
- Session/killzone background shading.
- Signal marker on the signal bar (▲ long / ▼ short) with grade text (A / A+ / A++).
- Trade box: entry, stop, TP1, TP2 lines + R labels; outcome markers (TP1, TP2, BE, SL).
- Info table (corner): current bias, session, last signal, today's stats (signals, wins, losses, avg R).
- All drawings must be repaint-free: nothing appears or moves after the bar it belongs to closes, except right-edge extensions.

## 9. Alerts

One alert per event, message includes symbol, TF, direction, grade, entry/stop/TP prices, time:
- Liquidity sweep (BSL/SSL)
- New FVG (optional, off by default)
- IFVG formed (inversion) — main signal
- Retest of IFVG (when `entryMode = retest`)
- TP1 / TP2 / BE / SL hit
- SMT divergence (if enabled)

Alerts fire **on bar close only** (no intrabar repaint). Optional JSON payload for webhooks.

## 10. Non-functional requirements

- No repainting / no look-ahead: HTF data uses the last *closed* HTF bar; swings are only usable after confirmation.
- Deterministic: same data → same signals; a backtest/strategy mode should reuse the exact signal logic.
- Performance: cap stored zones (e.g. 200 FVGs, 50 IFVGs), prune expired ones.
- Unit-testable core: detection functions (FVG, inversion, sweep, swing) separated from drawing.

## 11. Acceptance tests (examples)

1. Bars with `high(c1)=100, low(c3)=101` → bullish FVG [100, 101]; with `minGapATR` large → none.
2. Bearish FVG [105, 107]; a later bar closes at 107.5 → bullish IFVG; a wick to 108 that closes at 106.9 → no inversion.
3. Long signal only when an SSL sweep precedes the inversion within `maxBarsSweepToInversion`.
4. Signal at 08:45 NY with default windows → no signal.
5. Bullish IFVG; bar closes below its bottom → IFVG invalidated, pending retest order cancelled.
6. TP1 hit then price returns to entry → outcome = BE (when `beAtTp1`).
7. Rerunning on the same data after more bars arrive does not change past signals.

## 12. Platform options (decision pending)

| Option | Pros | Cons |
|---|---|---|
| **TradingView Pine Script v6** | Charts, drawings, alerts, `request.security` for HTF, strategy tester built-in; where nearly all reference IFVG scripts live | Pine-only, limited unit testing |
| **Python** (pandas + e.g. `smartmoneyconcepts`, backtesting.py / vectorbt) | Easy research/backtests, testable | No live chart UI out of the box |
| **Dart/Flutter** (repo name) | Own mobile/desktop app | Must build charting, data feed and alerts yourself; most work |
| NinjaTrader (C#) / MT5 (MQL5) | Direct execution for futures/FX | Platform lock-in |

Suggested path: prototype in Pine Script for visual validation, keep the core rules in a testable
spec (this doc) so a Python or Dart port can follow.

## 13. Open questions

1. Which markets and timeframe will you trade first (NQ/ES futures, FX, crypto)?
2. Signals only, or also a backtest/strategy mode?
3. Entry on inversion close or on retest by default?
4. Is SMT needed (requires a second symbol feed)?
5. Target platform (see §12).

## Sources

- TradeZella, "IFVG Trading Model": https://www.tradezella.com/strategies/ifvg-trading-model
- TradingView, "Inversion Fair Value Gap Model [PJ Trades]": https://www.tradingview.com/script/PYg9cFMp-Inversion-Fair-Value-Gap-Model-PJ-Trades/
- TradingView, "Inversion Fair Value Gaps (iFVG) [Zeiierman]" (open source): https://www.tradingview.com/script/WXQ2HbrS-Inversion-Fair-Value-Gaps-iFVG-Zeiierman/
- TradingView, "FVG & IFVG ICT [TradingFinder]": https://in.tradingview.com/script/rnE7qIkI-FVG-IFVG-ICT-TradingFinder-Inversion-Fair-Value-Gap-Signal/
- TradingView, "A+ IFVG Entry Model - SNIPE + HTF": https://www.tradingview.com/script/wKzO4MVC-A-IFVG-Entry-Model-SNIPE-HTF/
- GitHub, joshyattridge/smart-money-concepts (Python FVG/swing/liquidity functions): https://github.com/joshyattridge/smart-money-concepts
- TMGM Academy, "Inverse Fair Value Gap": https://www.tmgm.com/en/academy/trading-academy/inverse-fair-value-gap

Default numbers marked in §7 are starting values chosen for this spec, not taken from any source; tune them by backtest.
