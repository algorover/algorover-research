<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme-assets/algorover-logo-white.png">
  <source media="(prefers-color-scheme: light)" srcset="./readme-assets/algorover-logo-black.png">
  <img src="./readme-assets/algorover-logo-black.png" alt="AlgoRover Research" width="320">
</picture>

# AlgoRover Research — Strategy Research MCP Server

[English](README.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md)

[![Latest release](https://img.shields.io/github/v/release/algorover/algorover-research)](https://github.com/algorover/algorover-research/releases/latest)

**AlgoRover Research is a hosted MCP service for finding published trading strategies and running historical backtests in Codex. Choose a strategy preset to get started without writing code or providing exchange or broker API keys.**

Search published trading strategies, open an interactive MCP card for a strategy, and prepare a 30-day, 90-day, or 365-day historical backtest from a supported Binance, OKX, or Alpaca preset. Review the preset, market, historical window, and configuration before starting, then inspect metrics, trades, and research reports from completed backtests.

Backtests run in the AlgoRover cloud. You can use the plugin without a local Runtime, Python, Docker, the main AlgoRover application, or an exchange or broker account.

[Research website](https://research.algorover.ai/app/strategies?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en) · [Website](https://www.algorover.ai/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en) · [AlgoRover Live](https://github.com/algorover/algorover-hub) · [Help](https://www.algorover.ai/en/help/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en)

[Capabilities](#what-can-you-do) · [Quick start](#quick-start) · [Compatibility](#requirements-and-compatibility) · [Workflow](#example-workflow) · [Data and permissions](#accounts-data-and-permissions) · [FAQ](#frequently-asked-questions) · [License scope](#distribution-and-license-scope)

<a id="installation-and-sign-in"></a>

## Quick start

### Install with help from Codex

Paste this request into Codex. When the browser opens, sign in and review the requested permissions.

```text
Please add the plugin marketplace https://github.com/algorover/algorover-research and install algorover-research-cloud from algorover-research-github. Help me complete Research sign-in and authorization through the browser. After installation, tell me how to activate the plugin and give me the first message to send to open the strategy catalog.
```

### Install with commands

Use a Codex client with plugin support. Run these commands in order:

```bash
codex plugin marketplace add algorover/algorover-research
codex plugin add algorover-research-cloud@algorover-research-github
codex mcp login algorover-research
```

The last command opens authorization in your browser. Sign in with your AlgoRover account, review the permissions, and allow access.

### Start your first session

After installation, start a new Codex chat to load the plugin. If your client offers a plugin reload action, use that action instead. In the new chat, select `@AlgoRover Research` and send:

```text
I want to start using AlgoRover Research. Open the strategy catalog and help me prepare my first historical backtest.
```

Choose a strategy on the interactive card, inspect its details and available presets, then review the backtest configuration before starting. If Research tools are unavailable, check the plugin connection.

This message opens the strategy catalog. It does not start a backtest. Review the strategy version, preset, market, and historical window, then confirm the preview before a run starts.

The image below shows the MCP strategy catalog card returned in Codex.

![AlgoRover Research MCP strategy catalog card](./readme-assets/research-strategy-catalog.png)

[Download the latest plugin release](https://github.com/algorover/algorover-research/releases/latest). For a manual download, check the ZIP against the `SHA256SUMS` file attached to the same release.

## What can you do?

- Discover published trading strategies and inspect their versions, package licenses, and runnable presets.
- Prepare a backtest with a supported market and preset, using a 30-day, 90-day, or 365-day historical window. Review the configuration before starting.
- Run historical backtests, check progress, and cancel unfinished tasks.
- Inspect backtest metrics, trade details, and task history. Download research reports and request published strategy package download links.
- Request deletion of a selected backtest result or all your Research data. Deletion requires separate authorization.

Available strategies, markets, presets, and metrics depend on the service. Strategies that require preset preparation go through that step before backtesting. If preparation fails, the plugin shows the reason returned by the service.

## How it works

| Component | Role |
| --- | --- |
| Codex | Describe research questions and review tool responses |
| Research cloud plugin | Connect supported requests to the hosted MCP service |
| Hosted Research service | Search strategies, prepare configurations, and run historical backtests |
| Interactive MCP cards and Research website | Browse strategy cards, inspect configuration and task status, review results, and download reports |

The MCP endpoint is `https://research.algorover.ai/mcp`. Research tasks and results are associated with the signed-in account. Downloaded reports are saved to the location you choose.

## Requirements and compatibility

| Item | Support |
| --- | --- |
| Packaged client | Codex with plugin support |
| Connection | Internet access to the hosted Research MCP service |
| Languages | English and Simplified Chinese |
| Backtest venues | BINANCE, OKX, ALPACA, subject to the selected strategy and runnable preset |
| Historical windows | Last 30, 90, or 365 days |
| Personal backtests and reports | AlgoRover sign-in and Research OAuth authorization |

The strategy catalog may list venues that are not yet available for cloud backtesting. Use the runnable presets and markets returned for the selected strategy — a venue filter in the catalog doesn't mean backtests can run on that venue.

No local Runtime, Python, Docker, exchange or broker account, or exchange API key is required. Other AI clients need their own supported MCP connection and authorization setup; this repository supplies the Codex plugin.

## Example workflow

| Step | Action | What to review |
| --- | --- | --- |
| Discover | Search the published catalog with the MCP card | Strategy rules, version, benchmark evidence, and runnable presets |
| Prepare | Choose a runnable preset and historical window on the details card | Strategy version, venue, markets, parameters, and start and end dates |
| Confirm | Review the backtest preview in the card | Exact inputs before creating a task |
| Run | Start the confirmed historical test | Task ID, status, and any service errors |
| Review | Inspect metrics, trades, and the report | Reported fees, assumptions, limitations, and data sources |

### 1. Find a strategy

```text
Find EMA pullback strategies and show their published versions, supported markets, and runnable presets.
```

### 2. Prepare a backtest

```text
Choose an available ETH preset and prepare a 90-day backtest. Before starting, show me the strategy version, preset, market, parameters, and start and end dates.
```

The image below shows the MCP strategy details card with preset and historical-window controls.

![AlgoRover Research MCP strategy details card and backtest configuration](./readme-assets/research-backtest-configuration.png)

The card also exposes configuration and market data, catalog evidence, package and license sections, and a link to adjust balance, leverage, and fees in My strategies.

### 3. Run and review

```text
Start the backtest with the configuration I just confirmed. When it finishes, show me the metrics, trade details, and any fees and assumptions in the report. Give me the report download link.
```

Use the strategy version, market, preset, historical window, and reported cost assumptions when reviewing results. Past backtest performance does not guarantee future results.

## Accounts, data, and permissions

Strategy search and backtest configuration previews are publicly accessible. Starting backtests, viewing personal tasks, and downloading personal reports require sign-in and authorization.

- `research:read` — Read tasks, results, and reports belonging to the signed-in account.
- `research:run` — Start and cancel backtest tasks belonging to the signed-in account.
- `research:delete` — Delete Research data. This additional permission is not included in the quick-start command.

The plugin sends the strategy reference, market, preset, and historical window needed for your task to the AlgoRover Research service. Tasks and results belong to the signed-in account and can be retrieved across conversations. Personal data access follows account permissions.

Request deletion of a selected result or explicitly request deletion of all Research data. Authorize the additional deletion permission through your client, or manage your data on the Research website. Deleting your Research data is separate from deleting the AlgoRover account you sign in with.

Complete sign-in and authorization in your browser. Do not share passwords, access tokens, or exchange or broker API keys in the conversation.

## Frequently asked questions

### Is AlgoRover Research free?

AlgoRover Research is free to use: there is no paid product subscription and no trial expiry. Running personal backtests requires an AlgoRover account, and your AI tool or model provider may charge separately. Free access is subject to service limits; strategy package download limits are separate from backtest usage. See [pricing and service limits](https://www.algorover.ai/en/pricing/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en).

### Which trading venues and backtest periods are supported?

Cloud backtests currently support Binance, OKX, and Alpaca, using the last 30, 90, or 365 days of historical data. The exact venue, instrument, timeframe, and preset must be available for the selected strategy — a venue label in the catalog doesn't guarantee cloud backtest support.

### Where do backtests run?

Backtests run on the hosted AlgoRover Research service at `https://research.algorover.ai/mcp`. No local Runtime is required.

### Can I use Research in Claude, Cursor, or other MCP clients?

This repository distributes the Codex cloud plugin and its installation package. Other MCP clients need compatible remote MCP transport, Research OAuth authorization, and their own connection setup. MCP protocol support alone doesn't guarantee that sign-in, tools, or interactive cards work in a particular client, so check the official client-specific instructions first.

### Do I need exchange or broker API keys?

Research uses public historical market data and does not require exchange or broker API keys. Running backtests requires an AlgoRover account.

### Can Research place trades?

Research runs historical simulations. For exchange demo trading or live execution, see [AlgoRover Live](https://github.com/algorover/algorover-hub).

### How do I update the plugin?

```bash
codex plugin marketplace upgrade algorover-research-github
codex plugin add algorover-research-cloud@algorover-research-github
```

Check the installed version in Codex plugin details. Research cards cannot detect the installed plugin version automatically. Reopen the card after updating.

## Connection issues

If you see `OAuth authorization required`, `reauthenticationRequired`, or `notLoggedIn`, reconnect Research through your client or rerun the sign-in command. Finish browser sign-in and approve the requested permissions, then retry after the client confirms the connection. Google identity confirmation alone does not confirm Research sign-in or the plugin connection.

If the callback times out, start a fresh authorization attempt. Start a new conversation only when your connected client requires it to load tools. If the service cannot be reached, check your network and the client's MCP connection status.

After deletion of all Research data completes, sign in and authorize again with the same AlgoRover account to begin new research. Deleted tasks, results, and reports remain unavailable. Access and authorization stay paused while deletion is pending.

When contacting support, include the error message and request ID. Leave out passwords and tokens.

## Releases

[Latest release and installation package](https://github.com/algorover/algorover-research/releases/latest) · [Release history](https://github.com/algorover/algorover-research/releases)

## Distribution and license scope

This repository contains the Codex plugin, its configuration and skills, and the installation package. The hosted Research service and backtest engine run on AlgoRover’s infrastructure.

Published strategy packages may carry their own licenses. Inspect the selected package's license before using, modifying, or redistributing it. Use of the hosted service is governed by the [Terms of service](https://www.algorover.ai/terms/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en), and data handling is described in the [Privacy policy](https://www.algorover.ai/privacy/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en).

## Publisher and support

Published by Rivendell Holdings Investment Limited.

[Help and support](https://www.algorover.ai/en/help/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en) · [Report an issue](https://github.com/algorover/algorover-research/issues) · [Privacy policy](https://www.algorover.ai/privacy/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en) · [Terms of service](https://www.algorover.ai/terms/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_en)
