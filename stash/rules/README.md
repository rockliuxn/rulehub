# Stash Rules

存放 Stash 规则集合配置文件。数据源为 `stash/sample/clash_default_config.yaml`，按策略组分类拆分为独立规则文件，被主配置以 URL 远程引用。

## 📋 可用规则集合

### 🎮 游戏平台
- `steam.yaml` - Steam 游戏平台规则（58 条）
- `epic.yaml` - Epic Games 游戏平台规则（15 条）
- `xbox.yaml` - Xbox 游戏平台规则（42 条）
- `playstation.yaml` - PlayStation 游戏平台规则（4 条）

### 🎬 流媒体服务
- `netflix.yaml` - Netflix 流媒体规则（22 条）
- `youtube.yaml` - YouTube 流媒体规则（14 条）
- `hbo.yaml` - HBO 流媒体规则（34 条）
- `disneyplus.yaml` - Disney+ 流媒体规则（9 条）
- `bilibili.yaml` - 哔哩哔哩规则（14 条）
- `bahamut.yaml` - 巴哈姆特动画疯规则（5 条）
- `mytvsuper.yaml` - MyTVSuper 规则（6 条）
- `tiktok.yaml` - TikTok 规则（28 条）

### 🤖 AI 服务
- `ai.yaml` - AI 服务规则，包含 OpenAI、Claude、Gemini、Grok 等（65 条）

### 💬 通讯 / 社交
- `telegram.yaml` - Telegram 规则（14 条）
- `linkedin.yaml` - LinkedIn 职场社交规则（12 条）

### 💰 金融 / 加密货币
- `crypto.yaml` - 加密货币交易所及相关服务规则（286 条）
- `paypal.yaml` - PayPal 支付服务规则（247 条）

### 🏢 科技公司
- `google.yaml` - Google 服务规则（401 条）
- `microsoft.yaml` - Microsoft 服务规则（81 条）
- `apple.yaml` - Apple 服务规则（29 条）
- `github.yaml` - GitHub 服务规则（11 条）
- `meta.yaml` - Meta 服务规则（Facebook / Instagram / WhatsApp / Oculus / Threads 等，583 条）

### 🔧 功能性
- `ipcheck.yaml` - IP 检测站点规则（6 条）
- `reject.yaml` - 广告/系统更新拦截规则（10 条）

### 🌐 兜底流量
- `direct.yaml` - 国内直连规则（4549 条）
- `proxies.yaml` - 代理转发规则（311 条）

### 📝 个人定制
- `custome.yaml` - 个人定制规则收集处（空模板）。不通过 `RULE-SET` 远程引用，以内联 `custom` 形式直接写入 Stash 主配置。按目标策略组分段填写。

## 📝 使用方法

在 Stash 配置文件中引用这些规则集合（出站策略组在引用时指定）：

```yaml
rule-providers:
  Netflix:
    behavior: classical
    format: yaml
    type: http
    url: "https://your-repo-url/stash/rules/netflix.yaml"
    interval: 86400

  Crypto:
    behavior: classical
    format: yaml
    type: http
    url: "https://your-repo-url/stash/rules/crypto.yaml"
    interval: 86400

rules:
  - RULE-SET,Netflix,Netflix策略组
  - RULE-SET,Crypto,Crypto策略组
```

## 💡 规则格式说明

每个规则文件均为纯 payload 规则集合：

```yaml
# Name: Netflix
# Total: 22
payload:
  - DOMAIN-SUFFIX,netflix.com
  - DOMAIN-KEYWORD,dualstack.apiproxy-
  - IP-CIDR,23.246.0.0/18,no-resolve
```

两条约定：
1. 文件头 `# Name:` 和 `# Total:` 必须保留，`Total` 必须等于 `payload:` 实际行数。
2. 规则是"裸"匹配条件，**不带出站目标**，由使用者在 `RULE-SET,<name>,<策略组>` 中指定。

## 📐 排序约定

所有文件统一采用以下排序规则，便于维护和查找：

1. **按类型分组**，顺序为：`PROCESS-NAME` → `DOMAIN` → `DOMAIN-SUFFIX` → `DOMAIN-KEYWORD` → `IP-CIDR` → `IP-CIDR6`
2. **同类型内按值字母序升序**（`IP-CIDR` 按网络地址数值排序）
3. `IP-CIDR` / `IP-CIDR6` 统一追加 `no-resolve` 后缀

> `custome.yaml` 例外：按原 config 的 target 分段保留结构注释，段内同样遵循上述排序。

## 📦 规则来源

本仓库规则集合收集自网络开源项目及个人整理，感谢以下项目的贡献：

- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) — 基础规则集参考
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — 各服务分流规则参考
- [HotKids/Rules](https://github.com/HotKids/Rules) — 流媒体规则参考

## ⚖️ 免责声明

本仓库规则集合收集自互联网开源项目及个人整理，仅供学习交流使用。如有侵权，请联系删除。
