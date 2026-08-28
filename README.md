# AIO Albi

An all-in-one overlay for TradingView: one Pine v6 indicator that draws the
moving averages and price levels you want on any chart, and keeps the chart
readable while doing it. Every level is a single ray that is redrawn only on the
last bar, so there are no stepped historical plots, no clutter on the price
scale, and nothing dumped in the status line.

![AIO Albi on XAUUSD 15m](docs/screenshot.png)

## What it draws

- **Multi-timeframe EMAs.** A fast EMA (21, from the 5m) and a slow EMA (200,
  from the D1), both shown on whatever timeframe the chart is on. Length, source
  timeframe, colour and width are per-EMA inputs, and either one can be turned
  off.
- **Current day, previous day, previous week high and low.** Yellow for the
  current day, purple for the previous day, orange for the previous week. Each is
  a labelled ray anchored to where its period opened.
- **Unfilled D1 fair value gaps.** Computed in the daily context, and a gap is
  dropped the moment price trades back through it. Drawn as a translucent box
  with a dotted mid line. You set the colour, both transparencies, how many gaps
  to keep (8 by default), and whether a partially filled gap shrinks to what is
  left of it.
- **Untouched daily swings and the daily open.** Daily pivot highs and lows that
  price has not returned to yet, cleared when they are hit or when they age out.
  Off by default. Pivot strength and maximum age are both counted in daily bars.
- **VWAP suite.** Session VWAP, using the same hlc3 session calculation as
  TradingView's built-in, plus anchored weekly and monthly VWAP. Each anchored
  VWAP has a running "current" value and a frozen "previous" value taken from the
  last completed period. All off by default.

## Why the anchored VWAPs run on a higher timeframe

A free TradingView plan does not hold enough 1m history to span a whole week, let
alone a month, so the weekly and monthly VWAPs are accumulated inside a 60m
context by default. That timeframe is an input. Anything lower than the chart
timeframe is clamped up to the chart timeframe automatically, and the source is
hlc3 to match the built-in VWAP.

## Keeping the chart clean

Levels are not plotted bar by bar. Each one is a single right-extending ray that
gets deleted and redrawn only on `barstate.islast`, so history stays untouched
and the price scale stays readable. EMAs and VWAP lines use `display.pane`, which
keeps them off the price scale and out of the status line. The floating labels
(DH, PDL, PWH and the rest) sit a few bars to the right of the last bar; their
size and offset are inputs, and they can be switched off.

Day and week tracking runs in the chart's own context with `lookahead` off, so
nothing repaints.

## Installing

There is no build step. Open the Pine editor in TradingView, paste
`AIOAlbi.pine`, and add it to the chart. Every feature has its own input group in
the indicator settings, and each one can be toggled independently.

## Files

| file | what |
|---|---|
| `AIOAlbi.pine` | the whole indicator |
| `docs/screenshot.png` | the image above |
