# Stash Scripts

自动化脚本和工具集

## 📋 脚本功能

### 推荐脚本类型

1. **sync.sh** - 同步配置到设备
2. **validate.sh** - 验证配置文件语法
3. **backup.sh** - 备份当前配置
4. **deploy.sh** - 部署配置到服务器
5. **update-icons.sh** - 批量更新图标

## 🛠️ 使用方法

### 赋予执行权限
```bash
chmod +x script-name.sh
```

### 运行脚本
```bash
./script-name.sh
```

## 💡 脚本示例

### 验证配置
```bash
#!/bin/bash
# validate.sh - 验证 YAML 配置文件

for file in ../rules/*.yaml; do
  echo "验证: $file"
  # 添加你的验证逻辑
done
```

### 同步配置
```bash
#!/bin/bash
# sync.sh - 同步配置到远程仓库

git add .
git commit -m "Update: $(date '+%Y-%m-%d %H:%M:%S')"
git push
```

## ⚠️ 注意事项

- 运行前请仔细阅读脚本内容
- 建议先在测试环境验证
- 定期更新和维护脚本
