# Ouba Character.AI Export ZIP Password (Lowercase Email) & Dead-App Rescue Utility

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ouba-studio/cai-export-zip-unlocker/blob/main/cai-export-zip-unlocker.ipynb)

100% offline client-side utility to:
1. **Normalize and test Character.AI export ZIP passwords** (lowercase trimmed email candidates, mixed-case fallback, Apple Hide My Email relay reminder) locally in your browser without uploading chat archives.
2. **Look up surviving local storage & export formats** after 2026–2027 closures and removals (**Character.AI Dec 16 $24.7M bankruptcy sale**, **Backyard AI Nov 6 2026**, **Raptor Write Nov 10 2026**, **MeChat Sep 23 2026**, **Lovelink Feb 23 2026**, **PullLedger HTTP 410 Gone**, **Chai Jan 11**, **Tapas Mar 31**, **Wattpad Originals Mar 1**).
3. Expose deterministic client-side tools via **WebMCP** (`document.modelContext.registerTool` + `navigator.modelContext` + `/.well-known/mcp.json`).

## Links

- **Live Browser Tool:** https://ouba-studio.github.io/cai-export-zip-unlocker/
- **Full Chat Export Viewer (C.AI / Tavern V2 / PolyBuzz / Chai):** https://www.ouba.art/tools/chat-export-viewer
- **Chrome Web Store Extension:** https://chromewebstore.google.com/detail/ouba-chat-export-viewer/hfdhflpakmpaofadnfakbkgkebhojfje
- **Microsoft Edge Add-on:** https://microsoftedge.microsoft.com/addons/detail/nehieicfacpajeebahaonhoapadijoho
- **MeChat Shutdown Guide:** [apps like MeChat after the shutdown](https://www.ouba.art/apps-like-mechat)
- **Otome Gacha Pity Calculator (PullLedger alternative):** https://www.ouba.art/tools/otome-gacha-pity-cost-calculator
- **Machine-Readable Specs:** [index.md](./index.md) · [spec.toon](./spec.toon) · [entitymap.json](./entitymap.json)

## Honest Scope & Limitations

This utility **never brute-forces** unknown passwords; it deterministically derives normalization candidates from email addresses you supply locally and verifies them against ZIP entries in memory.
