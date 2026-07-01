# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 这个仓库是什么

RuleHub 是 Stash（iOS/macOS 上兼容 Clash Premium 的网络代理工具）的**配置资源仓库**：YAML 规则集合、覆盖配置、图标资源，以及一份 Stash 语法知识库。这里**没有代码、没有构建系统**，日常工作是**编写和整理配置文件**。同时它充当远程「镜像资源仓库」——`rules/` 等文件被主配置以 URL 远程引用。

## 权威知识库：Stash Skill

`.claude/skills/stash/` 是 Stash 语法的**唯一权威来源**，写任何配置前必读：

- `SKILL.md` — 配置结构、proxy-groups、rules、HTTP engine、DNS、override 全景
- `references/proxy-types.md` — 每种代理协议（SS/VMess/Trojan/VLESS/Hysteria…）的完整字段
- `references/rules.md` — 所有规则类型与高级模式（逻辑规则、SCRIPT 表达式）

不要凭记忆写 Stash 语法，先查这里。

## 目录结构与职责

```
rulehub/
├── stash/            # 配置资源区（纯 YAML，无代码）
│   ├── rules/        # 分类规则集合（仓库主体；被远程引用）
│   ├── overrides/    # 覆盖配置（.stoverride / .yaml），优先级高于主配置
│   ├── icons/        # 图标资源（PNG 108x108 / SVG）
│   ├── scripts/      # 自动化脚本（当前为空，仅 README + .gitkeep）
│   ├── docs/         # 文档（当前为空，README 里的链接文件尚未创建）
│   └── sample/       # 完整示例配置（整份 main config）
├── .claude/skills/   # Stash 语法权威知识库
├── CLAUDE.md         # 本文件（仓库指引）
└── README.md         # 项目简介
```

`rules/README.md` 是规则集合的**索引**，按类别（游戏/流媒体/AI/通讯/加密货币/科技公司）列出每个文件。新增或删除规则文件时同步更新该索引。

## 规则文件格式（最关键的约定）

每个 `rules/*.yaml` 是一个**纯 payload 规则集合**，遵循固定格式：

```yaml
# Name: Netflix
# Total: 22
payload:
  - DOMAIN-SUFFIX,netflix.com
  - DOMAIN-KEYWORD,dualstack.apiproxy-
  - IP-CIDR,23.246.0.0/18,no-resolve
```

两条不可破坏的约定：

1. **文件头必须保留**：`# Name: <名称>` 和 `# Total: <条目数>`。`Total` 必须等于 `payload:` 列表的实际行数——增删条目时同步修正这个数字（纯数字，不加千分位逗号）。
2. **规则是"裸"匹配条件，不带出站目标**。只写 `DOMAIN-SUFFIX,netflix.com`，**不要**写 `DOMAIN-SUFFIX,netflix.com,Proxy`。出站策略组由使用者在引用时指定：
   ```yaml
   rule-providers:
     Netflix:
       behavior: classical
       format: yaml
       type: http
       url: "https://<repo>/stash/rules/netflix.yaml"
       interval: 86400
   rules:
     - RULE-SET,Netflix,Netflix策略组   # 策略组在这里指定
   ```
   IP 类规则惯例加 `no-resolve`（跳过 DNS 解析），与现有文件保持一致。

### 排序约定

所有文件统一采用以下排序，便于维护和查找：

1. **按类型分组**，顺序：`PROCESS-NAME` → `DOMAIN` → `DOMAIN-SUFFIX` → `DOMAIN-KEYWORD` → `IP-CIDR` → `IP-CIDR6`
2. **同类型内按值字母序升序**（`IP-CIDR` 按网络地址数值排序）
3. `IP-CIDR` / `IP-CIDR6` 统一追加 `no-resolve` 后缀

> `custome.yaml` 例外：按原 config 的 target 分段保留结构注释，段内同样遵循上述排序。

新增规则文件：`<小写英文>.yaml`，按类别归入 `rules/README.md` 索引。

## 密钥安全（红线）

代理配置天然含密码、订阅地址、节点信息。`.gitignore` 用文件名模式拦截敏感文件：`*private*`、`*secret*`、`*.env`。

- 含真实凭据的文件**必须**命名匹配这些模式，或放在仓库外。
- `sample/`、`overrides/` 中的示例**只能用占位符**（`myserver.com`、`mypassword`），绝不放真实节点信息。
- 不要把订阅链接、SS/VMess 密码写进会被 commit 的文件。

## 验证

没有测试套件。"改完主动跑验证"= 确认 YAML 语法正确。任选其一：

```bash
# 单文件
python3 -c "import yaml,sys; yaml.safe_load(open('stash/rules/netflix.yaml'))"

# 全量校验 rules 目录
for f in stash/rules/*.yaml; do python3 -c "import yaml; yaml.safe_load(open('$f'))" && echo "OK: $f"; done

# 有 yamllint 时
yamllint stash/rules/*.yaml
```

校验 payload 条目数是否等于 `# Total:`，可用：
```bash
f=stash/rules/netflix.yaml; echo "declared=$(grep '^# Total' $f | grep -o '[0-9]*') actual=$(($(grep -c '^  - ' $f)))"
```

## 操作约束

- iOS 内存限制：单个规则集不宜过大，iOS 14 ≤15MB、iOS 15+ ≤50MB，否则 Stash 会被系统杀死。当前 `direct.yaml`（4553 条）和 `proxies.yaml`（983 条）已是最大文件，扩容时留意。
- `scripts/` 和 `docs/` 目前是空目录占位，`docs/README.md` 中的链接指向的文件尚未创建——引用前先确认文件存在，不要假定。
- 改配置用 UTF-8、2 空格缩进、保持与现有文件一致的注释风格。
