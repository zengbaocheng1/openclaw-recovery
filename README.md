# OpenClaw Recovery Script

交互式维护脚本，支持备份、恢复、模型管理、Gateway 检测等。

## 功能一览

| # | 功能 | 说明 |
|---|------|------|
| 1 | Gateway 检测 | systemctl / 进程 / 端口三级检测 |
| 2 | 备份管理 | A/B/C 三种备份模式，自动清理旧备份 |
| 3 | 恢复修复 | 从备份恢复，支持 doctor 自检 |
| 4 | 模型配置 | 添加/删除 Provider、切换主模型/备用链 |
| 5 | 模型测试 | Provider 连通性测试、延迟测试 |
| 6 | 磁盘清理 | 清理缓存、日志、临时文件 |
| 7 | 状态报告 | 完整系统 + OpenClaw 运行状态 |

## 快速开始

```bash
# 克隆到本地
git clone https://github.com/zengbaocheng1/openclaw-recovery.git

# 直接运行
bash openclaw-recovery.sh
```

## 菜单说明

### A - 自动备份
自动检测配置变化，智能备份，支持保留最近 N 份。

### B - 备份管理
查看、删除、比较备份文件，管理备份目录。

### C - 恢复修复
从备份恢复，支持选择性恢复和 doctor 自检。

### D - 模型管理
添加/删除 Provider、编辑模型配置、切换主模型。

### E - 模型测试
测试 Provider 连通性、单模型延迟、备用链整体延迟。

### F - 磁盘清理
清理 OpenClaw 缓存、日志、临时文件。

### G - 状态报告
输出完整系统状态和 OpenClaw 运行信息。

### X - 退出

## 依赖

- `openclaw` CLI (已在 PATH)
- `jq`、`curl`、`git`
- 备份目录: `~/.openclaw/backups/recovery/`

## 许可证

MIT License