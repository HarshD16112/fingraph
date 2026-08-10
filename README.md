# Fingraph

**The core equations of finance, turned into graphs you can drag.**

Nudge the interest rate — the amortization schedule redraws, the total interest paid ticks up, the payoff date slides out. Move implied volatility — the option price jumps and every Greek repaints. That's the whole idea. A finance textbook you can *poke*.

**▶ Open it in your browser:** https://harshd16112.github.io/fingraph/

---

## Why this exists

Finance runs on a handful of relationships — time value of money, discounting, compounding, risk vs. return, no-arbitrage — but most people meet them as one-line formulas in a slide deck or a plug-and-chug cell in Excel. You get the number; you don't get the *shape*.

Fingraph puts the shape back. Every module gives you:

- The **governing equation**, typeset properly with KaTeX.
- A **live chart** that responds to your inputs — no rebuild, no macro, just drag.
- A short "**how to read this**" walkthrough — so a first-year student and a working analyst both get something out of it.
- A worked example you can perturb until the intuition sticks.

The goal isn't to replace your DCF model or a Bloomberg terminal. It's to make the levers behind the number obvious.

## Who it's for

- **Undergrads** in finance, accounting, or economics — build intuition for TVM, CAPM, and option pricing before an exam without opening Excel.
- **MBA & CFA candidates** — a fast visual refresher for the topics that get tested to death: WACC, DCF, duration, portfolio theory.
- **Early-career analysts** who want a quick sanity check without spinning up a full model.
- **Retail investors & the finance-curious** — see what actually happens to your portfolio when rates move, inflation ticks up, or volatility spikes.
- **Anyone paying down a mortgage or student loan** and wanting to *see* what an extra $200/month does to the payoff date.

## What's inside

A growing library of interactive modules across the finance canon:

| Area | Sample tools |
|---|---|
| **Time value of money** | Compound interest, present & future value, annuities, perpetuities |
| **Personal finance** | Amortization / mortgage payoff, retirement drawdown, inflation-adjusted returns, savings goals |
| **Corporate finance** | WACC, DCF & terminal value, NPV, IRR, payback period, break-even |
| **Investing & portfolios** | CAPM, Sharpe ratio, efficient frontier, portfolio return & risk, beta, correlation |
| **Fixed income** | Bond pricing, yield to maturity, duration, convexity, yield-curve shifts |
| **Derivatives** | Black–Scholes call & put, the Greeks (Δ, Γ, ν, Θ, ρ), payoff diagrams, put–call parity |
| **Risk & simulation** | Monte Carlo return paths, value at risk, hedging & scenario analysis |
| **FX & rates** | Currency conversion, covered interest parity, rate swaps |

New tools land with each release — the version currently deployed is whatever's on `main`.

## Under the hood

- **One file, no build step.** The entire app is a single self-contained `Fingraph.html` — HTML, CSS, JS, KaTeX, and SVG all inlined. No npm, no bundler, no server.
- **Works offline.** Save the page, open it on a plane, on a locked-down work laptop, or in a study room with flaky wifi — it just runs.
- **KaTeX** for equation rendering. **SVG** for every chart, so it stays sharp at any zoom.
- **~2 MB** total. Loads instantly on the live URL and clones in seconds.
- **Nothing leaves your browser.** No analytics, no accounts, no numbers phoned home — the inputs you type stay on your machine.

## Run it locally

No tooling required:

```bash
git clone https://github.com/HarshD16112/fingraph.git
```

Then double-click `Fingraph.html` — that's it. Any modern browser will do.

## Feedback & ideas

Missing your favorite model? Think a default should be something else? [Open an issue](https://github.com/HarshD16112/fingraph/issues) — tool suggestions and equation requests are especially welcome.

## Disclaimer

Fingraph is an educational tool. It is **not** investment, tax, or financial advice, and the numbers it produces are illustrations of the underlying math, not recommendations. Talk to a licensed professional before making financial decisions.

## License

Released under the [MIT License](LICENSE). Use it in class, fork it, remix it, embed it in your course website or study notes — just keep the attribution.
