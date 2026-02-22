# LLM Share Network 治理文档

> 去中心化治理框架 | Decentralized Governance Framework

---

## 概述

本仓库包含 LLM Share Network 的所有治理文档、提案模板和决策记录。我们的治理模式旨在实现透明、公平和高效的去中心化决策。

---

## 目录结构

```
governance/
├── README.md                    # 治理概览
├── LICENSE                      # MIT许可证
│
├── GOVERNANCE.md                # 治理框架
├── PROPOSAL_TEMPLATE.md         # 提案模板
│
├── proposals/                   # 治理提案
│   ├── README.md
│   ├── LIP-001.md              # 提案示例: 初始代币经济模型
│   └── template.md             # 提案模板 (可复制使用)
│
├── voting/                      # 投票记录
│   └── README.md
│
├── treasury/                    # 国库管理
│   ├── README.md
│   └── reports/                # 财务报告
│
├── meetings/                    # 会议纪要
│   └── README.md
│
└── docs/                        # 治理文档
    ├── decision-making.md       # 决策制定指南
    ├── conflict-resolution.md   # 冲突解决指南
    └── code-of-conduct.md       # 社区行为准则
```

---

## 快速链接

| 文档 | 描述 |
|------|------|
| [治理框架](GOVERNANCE.md) | 治理结构、决策流程、角色职责 |
| [提案模板](PROPOSAL_TEMPLATE.md) | 标准提案格式 |
| [提案列表](proposals/) | 所有治理提案 |
| [投票记录](voting/) | 链上投票历史 |
| [国库管理](treasury/) | 财务报告和预算 |
| [会议纪要](meetings/) | 治理会议记录 |

---

## 参与治理

### 提案流程

```
1. 准备阶段 - 在 Discord/Forum 进行初步讨论
2. 提交阶段 - 使用提案模板创建提案
3. 讨论阶段 - 社区公开讨论 (7天)
4. 审核阶段 - 治理委员会审核 (7天)
5. 投票阶段 - 链上投票 (7天)
6. 执行阶段 - 执行团队实施
```

### 提案类型

| 类型 | 法定人数 | 通过门槛 | 举例 |
|------|----------|----------|------|
| 常规 | 30% | >50% | 功能更新、参数调整 |
| 重要 | 40% | >60% | 资金分配、合作伙伴 |
| 关键 | 50% | >66.7% | 协议升级、治理变更 |
| 紧急 | 20% | >60% | 安全修复、紧急暂停 |

### 如何提交提案

1. 复制 [提案模板](proposals/template.md)
2. 填写所有必填部分
3. 在 Discord #governance 频道进行初步讨论
4. 提交 PR 到 [proposals/](proposals/) 目录
5. 等待社区讨论和投票

---

## 治理结构

```
┌─────────────────────────────────────────────────────────┐
│                    社区全体成员                           │
│              (Token Holders / Stakeholders)              │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    治理委员会                             │
│           (Governance Council / 7-11 members)            │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    执行团队                               │
│              (Executive Team / Core Team)                │
└─────────────────────────────────────────────────────────┘
```

---

## 重要文档

### 核心治理

- [**GOVERNANCE.md**](GOVERNANCE.md) - 完整的治理框架文档
- [**PROPOSAL_TEMPLATE.md**](PROPOSAL_TEMPLATE.md) - 提案编写指南

### 社区规范

- [**行为准则**](docs/code-of-conduct.md) - 社区行为规范
- [**决策制定**](docs/decision-making.md) - 决策流程和最佳实践
- [**冲突解决**](docs/conflict-resolution.md) - 争议处理机制

---

## 统计数据

| 指标 | 值 |
|------|-----|
| 总提案数 | 1 |
| 已通过 | 1 |
| 进行中 | 0 |
| 平均投票率 | 52.3% |

---

## 联系方式

| 渠道 | 链接 |
|------|------|
| Discord | #governance |
| 论坛 | [GitHub Discussions] |
| Email | governance@llmshare.network |

---

## 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

---

*最后更新: 2024年1月*
