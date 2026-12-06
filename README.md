![proxy-cost-calculator — what proxies really cost per month](assets/banner.webp)

**🚀 Try the live demo — https://smabdulmueid97.github.io/proxy-cost-calculator/**

![Live](https://img.shields.io/badge/Live-GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white) ![License: MIT](https://img.shields.io/github/license/smabdulmueid97/proxy-cost-calculator?style=flat-square) ![Stars](https://img.shields.io/github/stars/smabdulmueid97/proxy-cost-calculator?style=flat-square)

# proxy-cost-calculator

**Work out what proxies really cost you per month, before you buy.**

Enter your monthly traffic in GB, pick a proxy type, and compare real per GB prices across providers, cheapest first. One file, no signup, nothing leaves your browser.

🔗 **Live: https://smabdulmueid97.github.io/proxy-cost-calculator/**

Install • Use it • Prices • Rules • Layout

---

```mermaid
flowchart LR
    A[Monthly traffic<br/>in GB] --> B[Pick a type<br/>residential / datacenter / mobile]
    B --> C[Monthly cost<br/>per provider]
    C --> D[Cheapest first<br/>highlighted]
```

## 🚀 Install (30 seconds)

```
git clone https://github.com/smabdulmueid97/proxy-cost-calculator.git
cd proxy-cost-calculator
open index.html
```

No build step. No dependencies. The whole app is one file, `index.html`, with all CSS and JS inline.

## 💬 Use it

1. Type your expected monthly traffic in GB (100 GB is prefilled as a starting point).
2. Pick a proxy type: Residential, Datacenter, or Mobile.
3. Read the table: providers are sorted cheapest first, with the cheapest row highlighted.
4. For datacenter, only a typical range is shown, because no provider datacenter per GB price was verified. For mobile, only Bright Data has a verified per GB price, other providers say "check provider site".

## 💰 Prices — checked November 2026, check before buying

Monthly estimate = monthly traffic in GB × price per GB. Pay as you go prices are shown.

| Provider | Type | Per GB |
| --- | --- | --- |
| DataImpulse | Residential | $1 |
| ProxyEmpire | Residential | $3.50 |
| Rayobyte | Residential | $3.50 |
| Webshare | Residential | $3.50 |
| Decodo | Residential | $4 |
| NetNut | Residential | $5 |
| Oxylabs | Residential | $6 to $8 |
| IPRoyal | Residential | $7.35 |
| Bright Data | Residential | $8 (promo $4) |
| Typical range | Datacenter | $0.50 to $3 |
| Bright Data | Mobile | $8.40 |

## 🛑 Rules

- Every price says check before buying — prices change often.
- No invented prices: every figure comes from public 2026 comparisons.
- Cost per successful request matters more than dollars per GB alone. A cheaper per GB price can still cost more if more requests fail or get blocked.
- Flags the Webshare free tier: 10 datacenter proxies plus 1 GB of monthly traffic free, forever.

## Screenshots

| Mobile | Desktop |
| --- | --- |
| ![Mobile](screenshot-mobile.png) | ![Desktop](screenshot-desktop.png) |

> Tested at 360 / 768 / 1280 px — no horizontal overflow, no clipped buttons.

## 🗂️ Layout

```
proxy-cost-calculator/
├── index.html                  Single file app, all CSS and JS inline
├── assets/banner.webp          README banner
├── README.md                   This file
├── LICENSE                     MIT
├── screenshot-mobile.png       360 px render
└── screenshot-desktop.png      1280 px render
```

## License

MIT — use it, sell with it, no attribution required.
