# Stash Overrides

存放 Stash 覆盖配置文件

## 📋 配置类型

- **全局覆盖** - 适用于所有场景的通用配置
- **场景覆盖** - 针对特定场景的配置（如家庭、办公室、旅行等）
- **域名覆盖** - 针对特定域名的配置

## 📝 文件格式

支持的格式：
- `.stoverride` - Stash 覆盖配置格式
- `.yaml` - YAML 格式配置

## 💡 使用建议

1. 为每个覆盖配置添加清晰的注释
2. 使用描述性的文件名
3. 定期检查和更新配置
4. 保持配置的模块化和可复用性

## 🔧 示例结构

```
overrides/
├── global.stoverride
├── home.stoverride
├── office.stoverride
└── templates/
    └── template.stoverride
```
