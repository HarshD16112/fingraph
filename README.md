# Fingraph

Core finance concepts, **visualized as interactive graphs**.

**▶ Live app: https://harshd16112.github.io/fingraph/**

A single, self-contained web page for exploring finance relationships by
moving sliders and watching the graphs respond — no install, no dependencies,
nothing to download. Open the link and use it in your browser.

## Features

- **Interactive graphs** — drag the input sliders and read results straight
  off the chart.
- **Governing equations** rendered cleanly with [KaTeX](https://katex.org/),
  so you can see the math behind each visualization.
- **Per-concept sections** — Overview, Governing equations, "How to read
  this," Inputs, and Results for each module.
- **Worked examples / presets** to anchor each concept in a concrete case.
- **100% self-contained** — the entire app is one HTML file with everything
  inlined. It works offline and needs no build step or server.

## Run it locally

No tooling required — just open the file in any modern browser:

```bash
git clone https://github.com/HarshD16112/fingraph.git
```

Then double-click `Fingraph.html` (or open it from your browser's File menu).

## How it's hosted

The site is served via GitHub Pages from the `main` branch. `index.html` is a
small redirect to `Fingraph.html`, which contains the full application.

## License

Released under the [MIT License](LICENSE) — free to use, share, and adapt with
attribution.
