# BIP-110 Technical Review

A deep technical review of **BIP-110** (Reduced Data Temporary Softfork) —
how its seven heuristics filter non-financial data from Bitcoin blocks. Code
references are taken from Bitcoin Knots v29.3.knots20260508.

Published at the [Fork Talk](https://fork-talk.github.io/) site as a static
page — no build step, just `index.html` + `style.css` served by GitHub Pages
from the `gh-pages` branch.

## Development

Open `index.html` in a browser, or serve the directory:

```bash
npx http-server .
```

Related: [bip110-monitor](https://github.com/fork-talk/bip110-monitor) tracks
node adoption of BIP-110 across the network.

## License

[MIT](LICENSE). Community effort — contributions welcome via pull request.
