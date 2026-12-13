<!-- v:hero -->
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/voyage-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/voyage-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/voyage-wide-dark.svg">
  <img src="assets/voyage-wide-light.svg" width="100%" alt="Galleon Labs. USDC cash-out and market data on Base, and open-source tools for DeFi agents. An engraved galleon under way, its wake drawn from 49 ship records and 3,255 commits from the last 180 days across the Galleon projects.">
</picture>
<!-- /v:hero -->

We build [USDCtoFiat](https://usdctofiat.xyz), a USDC cash-out app, plus Peerlytics market data and open-source DeFi agent tools. Started by [Andrew Wilkinson](https://andrewwilkinson.io) in London.

## Products

- **[USDCtoFiat](https://usdctofiat.xyz)**: cash out USDC on Base to a bank or payment app.<br>**<!-- v:fig:usdctofiat-deposited -->$610k+<!-- /v:fig:usdctofiat-deposited -->** deposited through the app, as of <!-- v:asof:usdctofiat-deposited -->Nov 2026<!-- /v:asof:usdctofiat-deposited -->
- **[Peerlytics](https://peerlytics.xyz)**: rate and liquidity data for USDCtoFiat, with a Peer protocol explorer.<br>**<!-- v:fig:peerlytics-indexed -->$37M+<!-- /v:fig:peerlytics-indexed -->** in protocol deposits indexed, as of <!-- v:asof:peerlytics-indexed -->Dec 2026<!-- /v:asof:peerlytics-indexed -->
- **[tokensto.cash](https://tokensto.cash)**: sell spare LLM API capacity for USDC. Cash out to your bank in the app.

Figures are floors from the [published record](https://andrewwilkinson.io/metrics.json). App deposits are lifetime funding, not current balances.

## Open source

Andrew builds and maintains these two projects. Pick the one that fits how you work.

- **[HyperGrok](https://andrewwilkinson.io/tools/hypergrok/)**: a Hyperliquid trading desk for AI agents. Read live market data, review risk and approve trade tickets. Runs in Grok Bot, Claude Code, Cursor, Codex, Gemini CLI and Grok Build. · **<!-- v:stars:galleonlabs/hypergrok-trading-desk -->704<!-- /v:stars:galleonlabs/hypergrok-trading-desk --> stars**
- **[crypto-defi-skills](https://andrewwilkinson.io/tools/crypto-defi-skills/)**: give your existing agent a specific task, such as checking an Aave position or comparing swap quotes.

[Sponsor Andrew on GitHub](https://github.com/sponsors/ADWilkinson) to support release testing and updates when protocols change.

## Latest ships

<!-- v:log -->
- `13 Dec 2026` [crypto-defi-skills: 17 packs updated](<https://github.com/galleonlabs/crypto-defi-skills/releases/tag/galleon-defi-data-skills%400.8.2>)
- `13 Dec 2026` [HyperGrok 1.10.3 and 1.11.0](<https://github.com/galleonlabs/hypergrok-trading-desk/releases/tag/v1.11.0>)
- `10 Dec 2026` [HyperGrok passed 650 GitHub stars](<https://github.com/galleonlabs/hypergrok-trading-desk>)
- `10 Dec 2026` [Peerlytics passed $37M in protocol deposits indexed](<https://peerlytics.xyz>)
- `2 Dec 2026` [crypto-defi-skills: 2 packs updated](<https://github.com/galleonlabs/crypto-defi-skills/releases/tag/galleon-defi-routing-skills%400.5.2>)
<!-- /v:log -->

## Peer protocol data

Use Peerlytics' [weekly Peer volume and fill reports](https://peerlytics.xyz/explorer/reports), [weekly CSV](https://peerlytics.xyz/explorer/reports/weekly.csv), and [realised USDC seller-rate evidence](https://peerlytics.xyz/explorer/seller-rates) for read-only research on Base. The [source and citation guide](peerlytics-data.md) explains coverage, methodology, downloads and how these figures differ from advertised rates and other volume sources.

## Contributing and licence

These projects are open source and MIT licensed. Keep the copyright and license notice when reusing their work. See [Contributing](https://github.com/galleonlabs/.github/blob/main/CONTRIBUTING.md) for checks and contribution guidance.

[gm@galleonlabs.io](mailto:gm@galleonlabs.io) · [andrewwilkinson.io](https://andrewwilkinson.io)

The drawing above is regenerated daily by [`scripts/voyage.ts`](../scripts/voyage.ts) from public records: one mark per release or milestone, one lane per project, commit days as streaks in the wake.
