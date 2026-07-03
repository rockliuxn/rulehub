# Stash Icons

存放 Stash 策略组与常用应用的图标资源，按功能用途分类。

## 📂 目录结构

```
stash/icons/
├── app/       # 社交/科技/生活/AI/加密货币应用（37 个）
├── game/      # 游戏平台（6 个）
├── media/     # 流媒体/音乐/视频/体育直播（42 个）
├── tool/      # 代理功能性图标（7 个）
└── README.md
```

### 📋 分类说明

| 目录 | 用途 | 示例 |
|---|---|---|
| `app/` | 社交、科技、生活类应用 | apple, google, discord, notion, copilot |
| `game/` | 游戏平台与电竞 | steam, xbox, playstation, nintendo |
| `media/` | 流媒体、音乐、视频、体育 | netflix, youtube, spotify, twitch |
| `tool/` | 代理策略组功能性图标 | proxies, direct, final, reject, area |

### 新增图标流程

1. 下载到 `icons/tmp/`
2. 按用途移入对应分类目录
3. 删除 `tmp/`

## 🎨 图标规范

- **格式**：PNG（RGBA 透明背景）
- **尺寸**：108×108 或 144×144
- **命名**：小写英文 + 连字符（如 `prime-video.png`、`youtube-music.png`）

## 💡 使用方法

自托管后通过仓库 raw URL 引用（或用 jsDelivr CDN 加速）：

```yaml
# GitHub raw
icon: https://raw.githubusercontent.com/<user>/rulehub/main/stash/icons/media/netflix.png

# jsDelivr CDN（国内加速）
icon: https://cdn.jsdelivr.net/gh/<user>/rulehub@main/stash/icons/media/netflix.png
```

## 📦 图标来源

- [Koolson/Qure](https://github.com/Koolson/Qure) — Qure Color 图标集
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — iOS 规则脚本图标
- [HotKids/Rules](https://github.com/HotKids/Rules) — Quantumult X 规则图标
