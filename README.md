# OpenClaw 安全助手

OpenClaw 安全检查、加固与卸载专家 Skill，用于 Claude Code。

## 功能

### 1. 安全检查
- 自动检测 OpenClaw 部署的安全风险
- 运行官方安全审计
- 风险等级评估
- 提供修复建议

### 2. 安全加固
- 修改监听地址（限制为 localhost）
- 配置防火墙规则（指定客户端 IP）
- 清理可疑技能
- 启用沙箱模式
- 配置插件白名单
- 启用详细日志
- 更新到最新版本

### 3. 安全卸载
- 完整卸载 OpenClaw
- 清理配置文件
- 清理日志文件
- 验证卸载完整性

## 支持平台

- macOS
- Linux
- Windows

## 安装

将此 skill 复制到 Claude Code 的 skills 目录：

```bash
cp -r openclaw-security ~/.claude/skills/
```

## 使用

在 Claude Code 中调用：

```
/openclaw-security 检查当前系统的 OpenClaw 安全状态
```

或

```
/openclaw-security 帮我加固 OpenClaw
```

或

```
/openclaw-security 卸载 OpenClaw
```

## 安全指引

### 禁止（违反将按公司制度处罚）

1. 禁止将公司核心高权限密钥配置给 OpenClaw
2. 禁止提交至第三方平台

### 请勿（未经信息安全部门同意）

1. 请勿在生产服务器部署 OpenClaw
2. 请勿在办公电脑上部署
3. 请勿将管理端口暴露公网

### 建议（鼓励探索）

1. 建议仅在隔离测试环境中使用

## 风险案例

- ClawHavoc 供应链攻击（2026-02）
- Vidar 木马感染（2026-02-25）
- 公网暴露实例被控制（2026-01）
- Moltbook 数据库泄露（2026-02）

## 参考资料

- 国家互联网应急中心（CNCERT）：《关于 OpenClaw 安全应用的风险提示》
- OpenClaw 官方文档：https://github.com/openclaw/openclaw

## 许可证

MIT License

## 作者

wa1ki0g

## 更新日期

2026-03-18
