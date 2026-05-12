# Koocode Roadmap

> 基于 [SPEC.md](./SPEC.md) 的 FR-* 需求编号与 M0–M6 里程碑拆解。

---

## M0: Engineering Baseline (工程基线)

**目标**：项目可编译可运行，legacy provider 行为与上游一致。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| 替换 module path `termai` → `koocode` | — | go.mod + 全量 import 修正 |
| 修正编译，确保 `go build` 通过 | — | CI green |
| Legacy provider 回归测试 | FR-P2 | 测试用例覆盖 OpenAI/Anthropic/Gemini/Bedrock |
| 项目重命名与仓库初始化 | — | GitHub repo `Koocode` |
| README / ROADMAP / SPEC 入库 | — | 文档完备 |

---

## M1: Wallet Module MVP (钱包模块)

**目标**：实现钱包连接、导入、新建功能，建立链上身份体系。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| 定义 Wallet 接口抽象（可插拔驱动） | FR-W1 | `internal/wallet/wallet.go` |
| MetaMask 导入支持（WalletConnect / 签名桥接） | FR-W1 | MetaMask 驱动实现 |
| Phantom 导入支持 | FR-W1 | Phantom 驱动实现 |
| 工具内新建 EOA 钱包 + 导出到外部钱包 | FR-W1 | 密钥生成 + 导出流程 |
| 会话元数据持久化（钱包地址、链 ID、收据引用） | FR-W2 | DB schema 扩展 |
| 付费前人类可读摘要展示 | FR-W3 | TUI 确认弹窗 |
| 本地审计日志基础设施 | FR-G4 | 结构化日志（不含私钥） |

---

## M2: X402 Provider Vertical Slice (x402 Provider 垂直切片)

**目标**：打通单一网关 + 单一模型路由的完整支付流程。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| x402-gateway 配置契约实现 | FR-G1 | base_url / namespace / timeout / retry |
| 402 响应解析为结构化内部类型 | FR-G2 | `internal/x402/types.go` |
| 幂等签名与重试机制 | FR-G3 | idempotency key + retry with backoff |
| `X402DecoratingProvider` 实现 | FR-P1 | 装饰器模式包装 ProviderClient |
| Provider 解耦接口设计（适应协议频繁变化） | FR-P1 | 接口版本化 + adapter pattern |
| X402 模式默认经 gateway 路由 | FR-P3 | 配置驱动路由 |
| 端到端集成测试 (mock gateway) | — | pay → call → receipt 闭环 |

---

## M3: Legacy Parallel & Mode Switch (Legacy 并行与切换)

**目标**：x402 与 legacy 双栈可在同一会话内按规则切换。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| Legacy 模式行为对齐上游 (回归) | FR-P2 | 快照对比测试 |
| 模式切换优先级实现 | FR-P4 | CLI flag > config > session cmd > default |
| 切换策略可解释性文档 | FR-P4 | 用户文档 + 内部注释 |
| 防双倍计费保护 | — | 显式规则禁止混用 |

---

## M4: Discovery Module MVP (发现模块)

**目标**：手动关键字搜索 x402 服务，支持 allowlist 管理。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| 服务目录 (Directory) 抽象 | FR-D1 | endpoint / capabilities / price / health |
| 轻量缓存与订阅机制 | FR-D2 | 本地 cache + optional subscription |
| 关键字模糊搜索 + 分页 | FR-D4 | `/discover <keyword>` 命令 |
| Allowlist 管理（用户可编辑） | FR-D6 | 白名单持久化 + 默认拒绝 |
| 未授权端点默认禁用 | FR-S2 | 安全默认策略 |

---

## M5: Progressive Discovery & Failure Triggers (渐进式发现与失败触发)

**目标**：Agent 智能扩大搜索空间，与失败阶梯联动。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| 渐进披露（摘要 → 详情）| FR-D5 | 分阶段 UI 展示 |
| 自动触发条件实现 | FR-D3 | 连续 N 次失败 / 置信度阈值 |
| 与 Agent 循环集成 | FR-D3 | 失败阶梯 → 发现扩展 |
| 「允许自动发现」用户开关 | FR-D3 | 配置项 |

---

## M6: Agent Security & Hardening (安全加固与发布)

**目标**：完善 Agent 安全沙盒，生产级安全审计。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| **Safe Mode** 实现 | — | 大额弹窗确认 + 阈值配置 |
| **Free Mode** 实现 | — | 额度内自主花费 + 超额锁定 |
| **Sandbox 硬隔离** | — | 最高优先级限额 + 不可逾越 |
| Approve 权限安全控制 | — | ERC-20 approve 同安全模型 |
| 单次/会话/日额度限制 | — | 多层级额度配置 |
| 私钥/签名材料日志脱敏 | FR-S1 | 最小权限签名模块 |
| 重试风暴防护 | — | circuit breaker / rate limiting |
| 安全审计 | FR-S1, FR-S2 | 审计报告 |
| 用户文档 | — | 安全配置指南 |

---

## M7: TUI Usage-Cost Heatwave (用量热点波浪 UI)

**目标**：终端底部实时用量-金额热点波浪可视化。

| Task | SPEC Ref | 交付物 |
|------|----------|--------|
| 钱包状态行 (连接状态/链/余额) | FR-U1 | TUI status bar |
| Usage-Cost heatwave 组件 | — | 实时 token/cost 波浪渲染 |
| 波浪数据采集 (token count + cost per request) | — | 数据管道 |
| 402 签名等待阻塞 UI + 可取消 | FR-U2 | 非破坏性取消 |
| 余额趋势与峰值标记 | — | 波浪峰值 = 高密度调用区 |

---

## Epic / Story 映射总览

| SPEC 领域 | Epic | 里程碑 |
|-----------|------|--------|
| FR-W* (钱包) | Wallet Native | M1 |
| FR-G* (网关) | Gateway Client | M2 |
| FR-P* (Provider) | Provider Dual-Stack | M2, M3 |
| FR-D* (发现) | Service Discovery | M4, M5 |
| FR-S* (安全) | Security & Sandbox | M6 |
| FR-U* (TUI) | Terminal UX | M7 |

---

## Key Architecture Decisions

### ADR-001: x402 Provider 最大解耦

**决定**：x402 Provider 层采用 adapter + decorator 模式，与具体 x402 协议实现解耦。

**原因**：
- x402 协议尚未统一为 OpenAI/Anthropic 风格的标准格式
- 预期协议频繁变化，需要低成本替换适配层
- 业务逻辑（路由、计费、审计）不应与协议细节耦合

**影响**：
- `X402DecoratingProvider` 封装所有协议交互
- 协议变更只需替换 adapter 实现
- Legacy provider 路径完全不受影响

### ADR-002: 安全沙盒分层模型

**决定**：采用 Safe/Free/Sandbox 三级安全模式。

**原因**：
- 用户可能将主钱包导入，需要最高等级安全保护
- 不同使用场景需要不同的自动化程度
- Agent 不可信原则：无论任何模式都需要硬上限

**影响**：
- 所有支付路径都经过安全检查中间件
- 沙盒额度为不可逾越的硬限制
- Approve 权限与支付共享同一安全模型

### ADR-003: 不默认选 DeepSeek-TUI fc4884b0

**决定**：基于 OpenCode bbfa60c78 而非 DeepSeek-TUI。

**原因**：
- OpenCode 的 Provider/ProviderClient 边界最适合插入 402 协商
- 当前主轴在「供应商 LLM 调用链」而非「工具级微支付」
- DeepSeek-TUI 的 HookSink 模型可在未来按需引入

**保留**：借鉴 DeepSeek-TUI 的 usage-time heatwave UI 设计（M7）。

---

## Open Questions (待决议项)

1. **链上索引来源**：自建索引器 vs 第三方服务？
2. **402 Schema 版本**：需与 gateway 团队锁定 schema 版本号
3. **多链支持**：MVP 仅支持单链？还是从开始就多链？
4. **WalletConnect 版本**：v2 协议集成细节
5. **合规约束**：地区限制、KYC 需求对钱包方案的影响
