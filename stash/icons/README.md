# Stash Icons

存放 Stash 策略组与常用应用的图标资源。

## 📂 目录结构

扁平结构，所有图标平铺在根目录。文件名使用小写英文 + 连字符，与 `stash/rules/*.yaml` 命名对齐（如 `netflix.png` ↔ `netflix.yaml`）。

## 📋 图标清单

### 策略组图标（26 个）

对应 `stash/sample/clash-config.yaml` 中的 proxy-groups：

| 文件 | 策略组 | 文件 | 策略组 |
|---|---|---|---|
| `proxies.png` | Proxies | `direct.png` | 🎯Direct |
| `ai.png` | AI | `final.png` | ✈️Final |
| `apple.png` | Apple | `reject.png` | ⛔️Reject |
| `google.png` | Google | `area.png` | 地区选择 |
| `github.png` | Github | `crypto.png` | Crypto |
| `microsoft.png` | Microsoft | `paypal.png` | PayPal |
| `linkedin.png` | Linkedin | `steam.png` | Steam |
| `telegram.png` | Telegram | `epic.png` | Epic |
| `youtube.png` | YouTube | `xbox.png` | Xbox |
| `netflix.png` | Netflix | `playstation.png` | PlayStation |
| `hbo.png` | HBO | `tiktok.png` | Tiktok |
| `disneyplus.png` | DisneyPlus | `bahamut.png` | Bahamut |
| `bilibili.png` | Bilibili | `mytvsuper.png` | MyTVSuper |

### 常用应用图标（65 个）

补充的主流应用图标（流媒体/社交/工具等），供扩展配置使用。

## 🎨 图标规范

- **格式**：PNG（RGBA 透明背景）
- **尺寸**：108×108 或 144×144
- **命名**：小写英文 + 连字符（如 `youtube-music.png`、`prime-video.png`）

## 💡 使用方法

自托管后通过仓库 raw URL 引用（或用 jsDelivr CDN 加速）：

```yaml
# GitHub raw
icon: https://raw.githubusercontent.com/<user>/rulehub/main/stash/icons/netflix.png

# jsDelivr CDN（国内加速）
icon: https://cdn.jsdelivr.net/gh/<user>/rulehub@main/stash/icons/netflix.png
```

## 📦 图标来源

- [Koolson/Qure](https://github.com/Koolson/Qure) — Qure Color 图标集
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — iOS 规则脚本图标
- [HotKids/Rules](https://github.com/HotKids/Rules) — Quantumult X 规则图标
