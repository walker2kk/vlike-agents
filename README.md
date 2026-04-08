# vlike-agents

> 自然语言优先的全领域专家 Agent 框架 for OpenClaw

## 设计理念

**自然语言优先，指令仅做兜底** —— 用户说人话就能用，不用记一堆命令。

- 🎯 **意图识别自动路由**：用户说需求，自动匹配对应专家
- 📚 **开箱即用 150+ 专家**：整合 agency-agents + everything-claude-code，全领域覆盖
- 🧠 **两层专家系统**：顶层角色 (agency-agents) + 细分技能 (everything-claude-code)，自动叠加
- 🚀 **Hal Stack 基础设施**：主动工作流 + 记忆分层 + 心跳自检
- 🧬 **自动进化**：ECC 收集用户反馈，持续优化意图识别和专家提示词
- 🔒 **安全护栏**：危险操作强制指令确认，内置安全扫描

## 架构

```
vlike-agents/
├── vlike_agents/             # Python 包
│   ├── intent/              # 意图识别模块
│   ├── dispatcher/          # 专家分发执行
│   ├── storage/             # 存储路径管理
│   ├── specialists/        # 专家管理
│   ├── evolution/           # ECC 自动进化
│   ├── hooks/               # 钩子系统 (来自 ECC)
│   ├── knowledge/           # 知识库整合 (Graphify)
│   └── utils/
├── scripts/                 # 导入脚本
│   ├── import-agency.py    # 导入 agency-agents
│   ├── import-everything-claude-code.py  # 导入 ECC
│   └── sync-upstream.py   # 同步上游更新
├── examples/
│   └── config-example.yaml  # 配置示例
└── docs/
    ├── ARCHITECTURE.md      # 架构文档
    └── DEVELOPMENT.md       # 开发指南
```

## 安装

```bash
git clone https://github.com/your-name/vlike-agents.git
cd vlike-agents
pip install -e .

# 导入 agency-agents
vlike-agents import agency

# 导入 everything-claude-code
vlike-agents import ecc
```

## 使用

### 自然语言直接用

```
用户: 帮我开发一个React登录页面
```

vlike-agents 自动：
1. 意图识别 → 匹配 `frontend-developer` 角色
2. 关键词匹配 → 自动叠加 `react` 技能
3. 加载专家提示词 + 技能规则
4. 执行钩子（安全检查、TDD 检查）
5. 输出结果

### 意图模糊时

当置信度在 70%-90% 之间，会提示：

```
你可能想要：
1. 开发前端页面 → 输入 /role frontend-developer 确认
2. 设计产品需求 → 输入 /role product-manager 确认
```

### 危险操作

删除、覆盖、推送主分支等危险操作，**强制要求指令确认**，防止误执行。

## 存储路径

| 内容 | 路径 |
|------|------|
| 系统配置 | `~/.config/vlike-agents/` |
| 专家工作区 | `~/.openclaw/vlike-agents/` |
| 默认开发项目 | `workspace/develop/` |
| 默认知识库 | `workspace/knowledge-collection/` |

## 整合项目

- [agency-agents](https://github.com/msitarzewski/agency-agents) — 全领域专家角色
- [everything-claude-code](https://github.com/everything-claude-code/everything-claude-code) — 细分技能、钩子、安全护栏、进化框架
- [Hal Stack](https://github.com/openclaw/hal-stack) — 主动工作流、记忆分层、心跳自检
- [Graphify](https://github.com/openclaw/graphify) — 本地向量知识库

## License

MIT
