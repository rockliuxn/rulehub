# Stash Icons

存放 Stash 策略组与常用应用的图标资源，按功能用途分类。源自 [Koolson/Qure](https://github.com/Koolson/Qure) 与 [WHATSINStash](https://github.com/shindgewongxj/WHATSINStash) 图标集。

## 📂 目录结构

```
stash/icons/
├── app/        # 社交/科技/生活/AI/加密货币应用（64 个）
├── apple/      # Apple 全家桶（含 Music/TV/iCloud/Siri 等，31 个）
├── area/       # 地区/国旗图标（56 个）
├── game/       # 游戏平台与电竞（10 个）
├── landmark/   # 地标建筑图标（26 个）
├── media/      # 流媒体/音乐/视频/体育直播（98 个）
├── other/      # 抽象/装饰性图标（25 个）
├── tools/      # 代理功能性图标（91 个）
└── README.md
```

### 📋 分类说明

| 目录 | 用途 | 示例 |
|---|---|---|
| `app/` | 社交、科技、生活类应用 | google, discord, notion, copilot |
| `apple/` | Apple 全家桶应用 | apple, apple-music, apple-tv, siri, find-my |
| `area/` | 国家/地区旗帜与地图 | Hong_Kong, Taiwan, United_States |
| `game/` | 游戏平台与电竞 | steam, xbox, playstation, nintendo |
| `landmark/` | 世界地标建筑 | eiffel-tower, great-wall, big-ben |
| `media/` | 流媒体、音乐、视频、体育 | netflix, youtube, spotify, twitch |
| `other/` | 抽象/装饰性图标（动物/形状，非真实应用） | cat, frog, star, heart, rocket, panda |
| `tools/` | 代理策略组与网络功能性图标 | proxies, direct, final, reject, filter, lock |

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

本仓库图标均收集自网络开源项目，感谢以下作者的辛勤付出：

- [Koolson/Qure](https://github.com/Koolson/Qure) — Qure Color 图标集（299 个）
- [shindgewongxj/WHATSINStash](https://github.com/shindgewongxj/WHATSINStash) — WHATSINStash 图标集（102 个）
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — 部分策略组图标
- [HotKids/Rules](https://github.com/HotKids/Rules) — 部分流媒体图标

## ⚖️ 免责声明

本仓库收集的图标资源均来自互联网开源项目，仅供学习交流使用，版权归原作者所有。如有侵权，请联系删除。
