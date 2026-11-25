---
layout: default
title: How to Interpret the Books' Backtest Evidence
description: "A reader's guide to Sub Martingale's reported historical results: drawdown, costs, exposure time, correlation and independent validation."
permalink: /research-notes.html
last_modified_at: 2026-11-25
---
# How to interpret the books' backtest evidence

By Sub Martingale

The book pages show selected author-reported historical statistics. They help you decide whether to study a framework; they are not evidence of guaranteed income or an independently audited live track record.

## What the public figures establish

They describe the reported simulation, using the assumptions and definitions in the relevant book. Compare return with maximum drawdown, costs and time in market. A high historical return or a high share of positive days is not enough on its own to establish a durable edge.

## What the public figures do not establish

The public summaries do not independently validate fills, execution quality, future returns or out-of-sample robustness. The displayed statistics are not a substitute for the complete methodology. Do not assume independent audit or out-of-sample validation unless explicitly documented.

## Questions to bring to any options backtest

- What instruments, data source and test dates were used?
- Were commissions, fees, bid-ask spreads and slippage modeled? How sensitive are the results to worse fills?
- How were positions sized, and what capital and margin assumptions were used?
- Were parameters selected using the same data used to report performance?
- What validation was performed on data that did not influence model selection?
- What were the worst losses and drawdowns, and what exposures remained during stress?
- Does the reported “hit rate” refer to days, trades or something else?

These are evaluation questions, not claims that every check has been independently satisfied. Consult each book's methodology and test the framework under assumptions appropriate to your own execution.

## Keep the measures distinct

**Annualized return** describes growth under a stated capital convention. **Maximum drawdown** describes the largest historical peak-to-trough decline in the test, not a maximum possible loss. **Correlation** describes historical co-movement and can change. **Time in market** describes exposure duration and does not measure the size of a loss by itself.

[0DTE book and historical summary](book-1-0dte.html) · [Volatility book and historical summary](book-2-volatility.html) · [All books](./)

