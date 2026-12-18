---
name: algorover-research-setup
description: Set up AlgoRover Research after installation or on an explicit setup request by connecting to the hosted service and showing the strategy catalog.
---

# AlgoRover Research setup

When Research tools are available, follow [Show the Research card first](../algorover-research/SKILL.md#show-the-research-card-first): call `show_strategies` with an explicit conversation locale to open the strategy catalog card before replying. Point to the card's search and strategy controls, and mention that strategies can also be filtered by conditions (`show_strategy_finder`). Mention that browsing and filtering are public; My Strategies, settings and backtests require OAuth.

If tools are missing or the host requires authorization, follow [Connection recovery](../algorover-research/SKILL.md#connection-recovery), then resume setup after the host confirms the connection.

If the remote service cannot be reached, report that connection failure. Do not install or start a local Runtime as a substitute.
