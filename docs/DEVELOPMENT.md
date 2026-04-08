# vlike-agents 开发指南

## 环境准备

- Python 3.9+
- OpenClaw 已安装
- 依赖：见 `requirements.txt`

## 开发流程

1. 阅读 `ARCHITECTURE.md` 理解整体架构
2. 按模块开发，先写接口，再实现
3. 保持函数简洁，单一职责
4. 遵循本项目命名规范：
   - 项目名：`vlike-agents`
   - Python 包：`vlike_agents`（下划线命名）
   - 模块：小写，单词用 `-` 分隔

## 导入上游项目

### 导入 agency-agents

```bash
python scripts/import-agency.py [--source /path/to/agency-agents]
```

脚本做什么：
1. 读取 agency-agents 按 division 分类的 markdown 文件
2. 提取 frontmatter 信息
3. 转换成 OpenClaw 工作区格式（`SOUL.md` + `AGENTS.md` + `IDENTITY.md`）
4. 输出到 `~/.openclaw/vlike-agents/roles/`
5. 更新 `registry.json`

### 导入 everything-claude-code

```bash
python scripts/import-everything-claude-code.py [--source /path/to/everything-claude-code]
```

脚本做什么：
1. 读取 everything-claude-code `skills/` 目录
2. 提取 skill 内容，转换成 vlike-agents 格式
3. 输出到 `~/.openclaw/vlike-agents/skills/`
4. 更新 `registry.json`

### 同步上游更新

```bash
python scripts/sync-upstream.py
```

- 保留用户的自定义专家
- 保留 ECC 增量补丁
- 只更新从上游导入的部分

## 代码结构

```
vlike_agents/
├── __init__.py           # 版本信息
├── cli.py                # 命令行入口
├── intent/               # 意图识别
│   ├── classifier.py     # LLM 意图分类
│   ├── confidence.py     # 置信度计算
│   └── training.py       # ECC 训练更新
├── dispatcher/           # 分发执行
│   ├── router.py         # 专家路由
│   └── executor.py       # 执行 + 钩子
├── storage/              # 存储路径
│   ├── paths.py          # 路径定义
│   └── manager.py        # 存储管理
├── specialists/          # 专家管理
│   ├── loader.py         # 加载提示词
│   ├── registry.py       # 注册索引
│   └── converter.py      # 格式转换
├── evolution/            # ECC 进化
│   ├── collector.py      # 反馈收集
│   ├── optimizer.py      # 提示词优化
│   └── intent_trainer.py # 意图优化
├── hooks/                # 钩子系统
│   ├── base.py           # 钩子基类
│   ├── tdd.py            # TDD 钩子
│   └── security.py       # 安全钩子
├── knowledge/            # 知识库
│   ├── collector.py      # 网页收集
│   └── graphify_client.py # Graphify 接口
└── utils/
    ├── logger.py         # 日志
    └── fs.py             # 文件操作
```

## 命名规范

- **项目**：kebab-case → `vlike-agents`
- **Python 包**：snake_case → `vlike_agents`
- **模块**：snake_case → `intent_classifier.py`
- **类**：PascalCase → `IntentClassifier`
- **函数/变量**：snake_case → `classify_intent`

## 配置

默认配置文件路径：`~/.config/vlike-agents/config.yaml`

配置项说明见 `examples/config-example.yaml`

## 注册表格式

`registry.json` 格式：

```json
{
  "version": 1,
  "roles": {
    "frontend-developer": {
      "name": "Frontend Developer",
      "description": "Expert frontend developer",
      "category": "engineering",
      "path": "roles/frontend-developer",
      "source": "agency-agents",
      "keywords": ["前端", "react", "vue", "css", "html"],
      "patch_version": 0
    }
  },
  "skills": {
    "api-design": {
      "name": "API Design",
      "description": "REST API 设计最佳实践",
      "path": "skills/api-design",
      "source": "everything-claude-code",
      "keywords": ["api", "rest", "接口设计"]
    }
  }
}
```

## 钩子开发

钩子基类在 `hooks/base.py`：

```python
from vlike_agents.hooks.base import BaseHook

class MyHook(BaseHook):
    name = "my-hook"
    description = "My hook"
    
    def pre_execute(self, context):
        # 在执行前运行
        # 返回 (should_continue, message)
        return (True, None)
    
    def post_execute(self, context):
        # 在执行后运行
        # 返回 (should_continue, message)
        return (True, None)
```

- `pre_execute` 返回 `(False, message)` 会中断执行
- 钩子可以修改上下文

## ECC 进化格式

增量补丁格式：

```markdown
# Patch for frontend-developer
# Date: 2026-04-08
# Feedback count: 5

## Changes

- 增加 accessibility 要求的强调
- 修正 React 最佳实践版本

---

# 优化后的提示词增量
```

补丁存在 `~/.config/vlike-agents/evolution/patches/`，不覆盖原版。加载时合并：`原版 + 补丁`。

## 测试

- 单元测试：`tests/`
- 运行测试：`pytest tests/`

## 发布

- 版本号遵循语义化版本：`major.minor.patch`
- 更新 `vlike_agents/__init__.py` 中的 `__version__`
- 打 Git tag

## 贡献指南

1. Fork 本仓库
2. 创建特性分支：`git checkout -b feature/my-feature`
3. 提交改动：`git commit -am 'Add new feature'`
4. 推送到分支：`git push origin feature/my-feature`
5. 创建 Pull Request

## License

MIT
