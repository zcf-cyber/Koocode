# Koocode

> Wallet-native terminal coding agent with x402 pay-per-use protocol.

Koocode 是一个**钱包原生**的终端 AI 编程助手。它通过 [x402 协议](https://www.x402.org/) 实现即用即付的 LLM 调用，让 AI Agent 能够在链上钱包的授权和安全约束下自主完成编码任务。

## Core Pillars

```
┌─────────────────────────────────────────────────────────────────┐
│                         Koocode                                  │
│                                                                  │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│   │   Wallet     │  │  x402        │  │  Provider Router     │  │
│   │   Native     │  │  Gateway     │  │  (x402 | Legacy)     │  │
│   └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│          │                  │                     │              │
│   ┌──────▼──────────────────▼─────────────────────▼───────────┐  │
│   │              Agent Security Sandbox                        │  │
│   │         (Safe Mode / Free Mode / Approve Control)         │  │
│   └──────────────────────────┬────────────────────────────────┘  │
│                              │                                   │
│   ┌──────────────────────────▼────────────────────────────────┐  │
│   │            Progressive Service Discovery                   │  │
│   └──────────────────────────┬────────────────────────────────┘  │
│                              │                                   │
│   ┌──────────────────────────▼────────────────────────────────┐  │
│   │         TUI  (Usage-Cost Heatwave Bar)                     │  │
│   └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Features

### 1. Wallet Native (钱包原生)

- **导入已有钱包**：支持通过 MetaMask、Phantom 等主流 EOA 浏览器钱包插件签名授权导入
- **新建钱包**：在工具内生成新的 EOA 钱包，反向导入到 MetaMask 等外部钱包使用
- **链上身份优先**：钱包地址作为主身份标识，API Key 仅作为 legacy 降级凭据
- **会话持久化**：钱包地址、链 ID、付费收据引用均持久化于本地会话

### 2. x402 Provider (解耦设计)

x402 协议目前没有统一为 OpenAI/Anthropic 风格的标准 API 格式，因此 Provider 层采用**最大解耦**设计：

```
Provider Interface (抽象层)
├── X402DecoratingProvider    ← x402 协议适配 (可频繁替换实现)
│   ├── 402 协商 / 签名 / 重试 / 结算
│   └── 幂等键 / 收据流水
├── LegacyProvider            ← 传统 API 兼容
│   ├── OpenAI
│   ├── Anthropic
│   ├── Gemini
│   └── Bedrock
└── ProviderRouter            ← 统一路由 (按配置切换)
```

- **单一组合层 (seam)**：所有 x402 逻辑汇聚于 `X402DecoratingProvider`，禁止在多处复制协议逻辑
- **频繁解耦友好**：协议变更只需替换装饰器实现，不影响 legacy 路径
- **双栈并存**：同一会话内可按模型路由在 x402 与 legacy 间切换

### 3. x402 Server Collection & Progressive Discovery (渐进式服务发现)

- **服务目录 (Directory)**：维护可用 x402 端点列表（endpoint、capabilities、price hints、健康状态）
- **默认低打扰**：不主动全量扫描链上服务；仅维护轻量缓存
- **渐进披露**：列表阶段仅展示摘要 → 选中后拉取完整元数据
- **触发条件**：
  - 用户手动 `/discover <keyword>`
  - Agent 连续失败达阈值后自动扩大搜索
  - 用户勾选「允许自动发现」
- **Allowlist 安全默认**：发现的新端点默认禁用，需用户确认加入白名单后方可调用

### 4. Agent Security Sandbox (Agent 安全方案)

当用户将钱包导入到 Agent 使用时，提供多层安全保障：

| 模式 | 行为 | 适用场景 |
|------|------|----------|
| **Safe Mode** | 每笔超过阈值的支付弹窗要求用户确认 | 连接主钱包 / 大额操作 |
| **Free Mode** | 在用户限定额度内 Agent 自主花费，超额后锁定 | 限定预算的自动化任务 |
| **Sandbox** | 沙盒隔离 + 最高优先级限额，Agent 永远不能花超限定额度 | 安全最大化 |

- **额度限制**：用户可设定单次上限、会话上限、日上限
- **Approve 权限**：ERC-20 approve 操作遵循同一安全模型（Safe/Free 模式同理）
- **不可逾越原则**：无论任何模式，沙盒额度为硬上限，Agent 无法绕过

### 5. TUI Usage-Cost Heatwave (用量-金额热点波浪)

借鉴 DeepSeek-TUI 底部 `usage-time` 设计，在终端底部呈现**实时用量-金额热点波浪条**：

```
╭─────────────────────────────────────────────────────────╮
│  ▂▃▅▇█▇▅▃▂▁▂▃▅▆▇█▇▅▃▁▁▂▃▄▅▆▇█▇▅▃▂▁                   │
│  Tokens: 12.4k  │  Cost: $0.037  │  Balance: 2.1 USDC  │
╰─────────────────────────────────────────────────────────╯
```

- 实时反映当前会话的 token 消耗与金额支出
- 波浪峰值对应高密度 LLM 调用区段
- 直观展示钱包余额消耗趋势

## Project Structure

```
.
├── main.go                 # 入口
├── cmd/                    # CLI 命令定义
├── internal/
│   ├── llm/
│   │   ├── agent/          # Agent 循环与工具调用
│   │   ├── provider/       # Provider 抽象 (x402/legacy 双栈)
│   │   ├── models/         # 模型定义
│   │   ├── prompt/         # Prompt 模板
│   │   └── tools/          # 内置工具集
│   ├── tui/                # 终端 UI (Bubble Tea)
│   ├── session/            # 会话管理
│   ├── message/            # 消息模型
│   ├── config/             # 配置管理
│   ├── db/                 # 本地存储 (SQLite)
│   ├── lsp/                # LSP 集成
│   └── ...
├── SPEC.md                 # 需求规格书 (SSOT)
├── ROADMAP.md              # 开发路线图
├── PROVENANCE.txt          # 上游代码溯源
├── go.mod
└── go.sum
```

## Getting Started

### Prerequisites

- Go 1.24+
- 一个 EOA 钱包（MetaMask / Phantom）或在启动时新建

### Build

```bash
go build -o koocode .
```

### Configuration

```bash
# 首次运行会引导钱包连接
./koocode

# 使用 legacy 模式 (传统 API Key)
./koocode --provider=legacy

# 指定 x402 gateway
./koocode --gateway=https://your-gateway.example.com
```

## Design Principles

1. **Wallet-first** — 任何付费动作默认走钱包签名路径
2. **Provider seam-first** — x402 逻辑汇聚于单一可组合层，禁止散落
3. **Progressive disclosure** — 发现能力默认低打扰，越界需显式策略
4. **Safe defaults** — 未配置网关/未连接钱包时不得静默扣费
5. **Dual-stack** — x402 与 legacy 并存，同一会话按规则切换
6. **Maximum decoupling** — x402 Provider 适配层可随协议变化频繁替换

## Upstream

基于 [OpenCode](https://github.com/opencode-ai/opencode) commit `bbfa60c78` 快照二开。原始 module path 为 `github.com/kujtimiihoxha/termai`，将在 M0 里程碑替换为本项目 module path。

## License

MIT

## Links

- [x402 Protocol](https://www.x402.org/)
- [SPEC.md](./SPEC.md) — 完整需求规格
- [ROADMAP.md](./ROADMAP.md) — 开发路线图
