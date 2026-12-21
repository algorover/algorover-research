<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme-assets/algorover-logo-white.png">
  <source media="(prefers-color-scheme: light)" srcset="./readme-assets/algorover-logo-black.png">
  <img src="./readme-assets/algorover-logo-black.png" alt="AlgoRover Research" width="320">
</picture>

# AlgoRover Research — 策略研究 MCP 服务

[English](README.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md)

[![Latest release](https://img.shields.io/github/v/release/algorover/algorover-research)](https://github.com/algorover/algorover-research/releases/latest)

**AlgoRover Research 是用于搜索已发布的交易策略和运行历史回测的云端 MCP 服务。在 Codex 中选择策略预设即可开始，无需编写代码或提供交易所或券商 API 密钥。**

搜索已发布的交易策略，在 MCP 交互卡片中查看策略版本、基准证据、可运行预设、市场和历史窗口，并使用币安（Binance）、OKX 或 Alpaca 支持的预设准备最近 30 天、90 天或 365 天的历史回测。启动前检查配置，完成后查看指标、交易明细和研究报告。

回测在 AlgoRover 云端运行。使用插件无需在本机安装 Runtime、Python、Docker 或 AlgoRover 主程序，也无需交易所或券商账户。

[Research 网页](https://research.algorover.ai/app/strategies?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn) · [官网](https://www.algorover.ai/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn) · [AlgoRover Live](https://github.com/algorover/algorover-hub) · [帮助](https://www.algorover.ai/en/help/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn)

[功能](#可以做什么) · [快速开始](#快速开始) · [兼容范围](#环境要求与兼容范围) · [使用流程](#使用流程) · [数据与权限](#账号数据与权限) · [常见问题](#常见问题) · [许可范围](#分发与许可范围)

<a id="安装与登录"></a>

## 快速开始

### 让 Codex 协助安装

将下面的内容发送给 Codex。浏览器打开后，由你登录并确认申请的权限。

```text
请添加插件市场 https://github.com/algorover/algorover-research，并从 algorover-research-github 安装 algorover-research-cloud。通过浏览器帮助我完成 Research 登录和授权。安装完成后，告诉我如何启用插件，并给出打开策略目录时需要发送的第一条消息。
```

### 使用命令安装

使用支持插件的 Codex 客户端，依次执行：

```bash
codex plugin marketplace add algorover/algorover-research
codex plugin add algorover-research-cloud@algorover-research-github
codex mcp login algorover-research
```

最后一条命令会在浏览器打开授权页面。登录 AlgoRover 账号，检查申请的权限并允许访问。

### 开始第一次对话

安装后新建 Codex 对话以加载插件。如果客户端提供插件重新加载操作，也可以使用该操作。在新对话中选择 `@AlgoRover Research`，发送：

```text
我想开始使用 AlgoRover Research。请打开策略目录，帮助我准备第一次历史回测。
```

在交互卡片中选择策略，查看详情和可用预设，再检查回测配置。如果 Research 工具不可用，请检查插件连接。

这条消息会打开策略目录，不会启动回测。检查策略版本、预设、市场和历史窗口后，确认预览中的配置再启动任务。

下面是 Codex 返回的 MCP 策略目录卡片。

![AlgoRover Research MCP 策略目录卡片](./readme-assets/research-strategy-catalog.png)

[下载最新插件版本](https://github.com/algorover/algorover-research/releases/latest)。手动下载时，可用同一发布页所附的 `SHA256SUMS` 核对 ZIP 文件。

## 可以做什么？

- 搜索已发布的交易策略，查看版本、策略包许可证和可运行预设。
- 使用支持的市场和预设，准备最近 30 天、90 天或 365 天的历史回测，启动前检查配置。
- 运行历史回测、查看进度，并取消尚未完成的任务。
- 查看回测指标、交易明细和任务历史，下载研究报告，并按需申请已发布策略包的下载链接。
- 请求删除指定回测结果或全部 Research 数据。删除操作需要单独授权。

可用策略、市场、预设和指标以服务实际返回内容为准。需要准备预设的策略会先完成该步骤；准备失败时，插件显示服务返回的原因。

## 运行方式

| 组成部分 | 用途 |
| --- | --- |
| Codex | 描述研究问题并查看工具响应 |
| Research 云端插件 | 将支持的请求发送到托管 MCP 服务 |
| 托管 Research 服务 | 搜索策略、准备配置并运行历史回测 |
| MCP 交互卡片与 Research 网站 | 浏览策略卡片，查看配置、任务状态和结果，下载报告 |

MCP 地址为 `https://research.algorover.ai/mcp`。研究任务与结果归登录账号所有；下载的报告保存到你选择的位置。

## 环境要求与兼容范围

| 项目 | 支持范围 |
| --- | --- |
| 仓库提供的客户端插件 | 支持插件的 Codex |
| 连接 | 可访问托管 Research MCP 服务的网络 |
| 界面语言 | 英文、简体中文 |
| 回测交易场所 | BINANCE、OKX、ALPACA，取决于所选策略和可运行预设 |
| 历史窗口 | 最近 30 天、90 天或 365 天 |
| 个人回测与报告 | AlgoRover 登录及 Research OAuth 授权 |

策略目录可能列出云端回测尚未支持的交易场所。请使用所选策略返回的可运行预设和市场；目录中出现某个交易场所筛选项，不代表该交易场所已支持回测。

无须本地 Runtime、Python、Docker、交易所或券商账户，也无须交易所 API 密钥。其他 AI 客户端需要各自支持的 MCP 连接和授权配置；本仓库提供 Codex 插件。

## 使用流程

| 步骤 | 操作 | 检查内容 |
| --- | --- | --- |
| 发现 | 使用 MCP 卡片搜索已发布的策略目录 | 规则、版本、基准证据和可运行预设 |
| 准备 | 在策略详情卡片中选择可运行的预设和历史窗口 | 策略版本、交易场所、市场、参数和回测起止时间 |
| 确认 | 在卡片中检查回测预览 | 创建任务前确认具体输入 |
| 运行 | 启动已确认的历史测试 | 任务编号、状态及服务错误 |
| 复查 | 查看指标、成交明细和报告 | 报告中的费用、回测假设、结果限制和数据来源 |

### 1. 查找策略

```text
查找 EMA 回调策略，展示已发布版本、支持的市场和可运行预设。
```

### 2. 准备回测

```text
选择一个可用的 ETH 预设，准备最近 90 天的回测。启动前展示策略版本、预设、市场、参数和回测起止时间。
```

下面是包含预设和历史窗口控件的 MCP 策略详情卡片。

![AlgoRover Research MCP 策略详情卡片与回测配置](./readme-assets/research-backtest-configuration.png)

卡片还提供配置与市场数据、目录证据、策略包与许可证折叠区，并提供前往“我的策略”调整余额、杠杆和费用的入口。

### 3. 运行并复查

```text
按我刚才确认的配置启动回测。完成后展示指标、成交明细，以及报告中提供的费用和回测假设，并给我报告下载链接。
```

评价结果时，结合策略版本、市场、预设、历史窗口和报告中的成本假设。历史回测结果不代表未来收益。

## 账号、数据与权限

策略搜索和回测配置预览可公开访问。启动回测、查看个人任务和下载个人报告需要登录并授权。

- `research:read`：读取登录账号的任务、结果和报告。
- `research:run`：启动和取消登录账号的回测任务。
- `research:delete`：删除 Research 数据。快速安装命令未包含此项额外权限。

插件会将任务所需的策略引用、市场、预设和历史窗口发送给 AlgoRover Research 服务。任务和结果归登录账号所有，更换对话后仍可查询。个人数据访问遵循账号权限。

可以请求删除指定结果，或明确请求删除全部 Research 数据。请通过客户端授权额外的删除权限，或在 Research 网站管理数据。删除 Research 数据与删除用于登录的 AlgoRover 账号是两个独立操作。

在浏览器中完成登录和授权。请勿在对话中分享密码、访问令牌或交易所、券商 API 密钥。

## 常见问题

### AlgoRover Research 收费吗？

AlgoRover Research 可免费使用：没有付费产品订阅，也没有试用到期。运行个人回测需要 AlgoRover 账号；你使用的 AI 工具或模型服务可能单独收费。免费使用仍受服务限额约束，策略包下载限额与回测用量分开计算。详见[价格与服务限额](https://www.algorover.ai/en/pricing/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn)。

### 支持哪些交易场所和回测周期？

云端回测目前支持币安（Binance）、OKX 和 Alpaca，历史窗口为最近 30 天、90 天或 365 天。具体交易场所、标的、周期和预设须对所选策略可用；目录中出现某个交易场所标签，不代表该交易场所已支持云端回测。

### 回测在哪里运行？

回测在托管 AlgoRover Research 服务运行，MCP 地址为 `https://research.algorover.ai/mcp`，无须本地 Runtime。

### 可以在 Claude、Cursor 或其他 MCP 客户端中使用吗？

本仓库分发 Codex 云端插件及安装包。其他 MCP 客户端需要兼容的远程 MCP 连接、Research OAuth 授权和各自的接入配置。支持 MCP 协议不代表登录、工具和交互卡片在该客户端中一定可用，使用前请查看对应客户端的官方说明。

### 需要交易所或券商 API 密钥吗？

Research 使用公开历史行情，无须交易所或券商 API 密钥。运行回测需要 AlgoRover 账号。

### Research 可以交易吗？

Research 用于历史回测。交易所模拟交易和实盘执行功能见 [AlgoRover Live](https://github.com/algorover/algorover-hub)。

### 如何更新插件？

```bash
codex plugin marketplace upgrade algorover-research-github
codex plugin add algorover-research-cloud@algorover-research-github
```

在 Codex 插件详情中检查已安装版本。Research 卡片无法自动检测已安装的插件版本；更新后重新打开卡片。

## 连接问题

出现 `OAuth authorization required`、`reauthenticationRequired` 或 `notLoggedIn` 时，通过客户端重新连接 Research，或重新执行登录命令。完成浏览器登录并批准申请的权限，等待客户端确认连接后重试。Google 身份确认本身不代表 Research 登录或插件连接已经完成。

回调超时后，请重新发起授权。仅当已连接的客户端需要新对话加载工具时，再新建对话。服务不可达时，检查网络和客户端 MCP 连接状态。

全部 Research 数据删除完成后，可以用同一 AlgoRover 账号重新登录、授权并开始新研究。已删除的任务、结果和报告保持不可用；删除处理中暂停访问和授权。

联系支持时，请提供错误信息和请求编号，避免附上密码或令牌。

## 版本发布

[最新版本与安装包](https://github.com/algorover/algorover-research/releases/latest) · [版本历史](https://github.com/algorover/algorover-research/releases)

## 分发与许可范围

本仓库提供 Codex 插件、配置、技能和安装包。Research 托管服务和回测引擎运行在 AlgoRover 的服务器上。

已发布的策略包可能具有各自的许可证。使用、修改或再分发前，请检查所选策略包的许可。托管服务使用遵循[服务条款](https://www.algorover.ai/terms/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn)，数据处理方式见[隐私政策](https://www.algorover.ai/privacy/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn)。

## 发布方与支持

发布方：Rivendell Holdings Investment Limited。

[帮助与支持](https://www.algorover.ai/en/help/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn) · [报告问题](https://github.com/algorover/algorover-research/issues) · [隐私政策](https://www.algorover.ai/privacy/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn) · [服务条款](https://www.algorover.ai/terms/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_zh_cn)
