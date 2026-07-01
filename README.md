# RuleHub

Stash（iOS/macOS 上兼容 Clash Premium 的网络代理工具）的配置资源仓库。统一管理分类规则集合、覆盖配置和图标资源，同时充当远程「镜像资源仓库」——`rules/` 下的文件可被主配置以 URL 远程引用。

## 📂 项目结构

```
RuleHub/
├── stash/
│   ├── rules/          # 分类规则集合（仓库主体，被远程引用）
│   ├── overrides/      # 覆盖配置（.stoverride / .yaml）
│   ├── icons/          # 图标资源（PNG 108x108 / SVG）
│   ├── scripts/        # 自动化脚本
│   ├── docs/           # 文档说明
│   └── sample/         # 完整示例配置
└── .claude/skills/     # Stash 语法知识库
```

## 📋 规则集合

`stash/rules/` 下按策略组分类存放规则文件（游戏 / 流媒体 / AI / 通讯 / 金融 / 科技公司等），完整清单与条数见 [`stash/rules/README.md`](stash/rules/README.md)。

每个文件都是纯 payload 规则集合，规则只写裸匹配条件、不带出站目标，由使用者在引用时通过 `RULE-SET,<name>,<策略组>` 指定。

## 🚀 使用方法

在 Stash 配置中以 URL 远程引用这些规则集合：

```yaml
rule-providers:
  Netflix:
    behavior: classical
    format: yaml
    type: http
    url: "https://<your-raw-url>/stash/rules/netflix.yaml"
    interval: 86400

rules:
  - RULE-SET,Netflix,Netflix策略组
```

## 🔒 密钥安全

`.gitignore` 拦截敏感文件（`*private*`、`*secret*`、`*.env`）。`sample/`、`overrides/` 中的示例仅用占位符，绝不放真实节点信息。

## 📝 详细文档

- [`stash/rules/README.md`](stash/rules/README.md) — 规则集合索引与排序约定
- [`CLAUDE.md`](CLAUDE.md) — 仓库编辑指引（规则文件格式、验证方法、操作约束）
