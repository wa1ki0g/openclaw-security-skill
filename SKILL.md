# OpenClaw 安全助手

公司 OpenClaw 安全检查、加固与卸载专家

## 核心功能

### 1. 安全检查
自动检测 OpenClaw 部署的安全风险，运行官方审计

### 2. 安全加固
提供具体的加固命令和配置（敏感操作需用户确认）

### 3. 安全卸载
完整卸载 OpenClaw 及相关配置

### 支持平台
- macOS
- Linux  
- Windows

## 功能一：安全检查

### 自动检查流程

当用户请求"检查 OpenClaw 安全"时，自动执行：

#### 步骤 1：基础检查（自动执行）

```bash
# 检查是否安装
which openclaw  # macOS/Linux
where openclaw  # Windows

# 检查是否运行
ps aux | grep openclaw  # macOS/Linux
tasklist | findstr openclaw  # Windows

# 检查端口监听
lsof -i :18789  # macOS/Linux
netstat -ano | findstr :18789  # Windows

# 检查配置文件
cat ~/.openclaw/openclaw.json | grep bind  # macOS/Linux
type %USERPROFILE%\.openclaw\openclaw.json | findstr bind  # Windows

# 检查已安装技能
ls ~/.openclaw/skills/  # macOS/Linux
dir %USERPROFILE%\.openclaw\skills\  # Windows
```

#### 步骤 2：官方审计（征求用户确认）

在执行前会说明：
- 这个操作会做什么：运行 OpenClaw 官方安全审计工具
- 影响范围：只读操作，不会修改任何配置
- 预计耗时：约 10-30 秒

用户确认后执行：

```bash
# 检查版本
openclaw --version

# 运行安全审计
openclaw security audit

# 可选：更新到最新版本
openclaw update
```

#### 步骤 3：结果分析

自动分析审计结果，按风险等级分类：

- **CRITICAL（严重）**：立即需要修复的问题
- **WARN（警告）**：建议修复的问题  
- **INFO（信息）**：一般性提示

#### 步骤 4：提供修复建议

针对发现的问题，提供具体的修复命令和步骤。

### 检查结果判断标准

| 检查项 | 安全 | 危险 |
|--------|------|------|
| 监听地址 | 127.0.0.1 或 loopback | 0.0.0.0 或公网 IP |
| 公网访问 | 无法访问 | 可以访问 |
| 认证状态 | 已启用强密码 | 无认证或弱密码 |
| 部署环境 | 测试/隔离环境 | 生产服务器/办公电脑 |
| 技能来源 | 官方 55 个内置技能 | 第三方/可疑技能 |

### 风险等级评估

#### [严重] 高危 - 立即停止使用
- 在生产服务器上部署
- 暴露在公网且无认证
- 配置了公司核心密钥
- 安装了恶意技能

**处理**：立即停止服务，联系信息安全团队

#### [警告] 中危 - 需要整改
- 在办公电脑上运行
- 使用弱密码或默认配置
- 安装了未审查的第三方技能
- 未定期更新版本

**处理**：按照加固方案进行整改

#### [提示] 低危 - 建议优化
- 日志记录不完整
- 未定期审计
- 权限配置不够精细

**处理**：参考最佳实践优化

#### [安全] 符合规范
- 仅在隔离测试环境运行
- 监听 localhost
- 启用强认证
- 仅使用官方技能
- 定期更新和审计

## 功能二：安全加固

### 加固方案总览

1. 修改监听地址（限制为 localhost）- 适合 PC
2. 配置防火墙规则（指定客户端 IP）- 适合测试服务器
3. 清理可疑技能
4. 启用沙箱模式
5. 配置插件白名单
6. 启用详细日志
7. 更新到最新版本（修复已知漏洞）

### 加固操作详解

#### 操作 1：修改监听地址（适合 PC 部署）

**操作说明**：
将 OpenClaw 的监听地址从 0.0.0.0（所有网络接口）改为 loopback（仅本机）

**影响范围**：
- 修改后，OpenClaw 只能从本机访问
- 如果你之前通过局域网或公网访问，修改后将无法访问
- 需要重启 OpenClaw 服务才能生效

**适用场景**：
- **个人电脑（PC）部署**：最推荐的方案
- 不需要远程访问
- 提高安全性，防止公网暴露

**不适用场景**：
- 测试服务器（需要其他设备访问）
- 使用反向代理的情况（需要额外配置）

**执行前确认**：
是否继续？修改后 OpenClaw 将只能从本机访问。

**macOS/Linux 命令**：
```bash
# 备份配置
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup

# 修改监听地址
sed -i 's/"bind": "0.0.0.0"/"bind": "loopback"/g' ~/.openclaw/openclaw.json

# 重启服务
pkill -f openclaw
openclaw gateway &
```

**Windows 命令**：
```powershell
# 备份配置
Copy-Item $env:USERPROFILE\.openclaw\openclaw.json $env:USERPROFILE\.openclaw\openclaw.json.backup

# 修改监听地址（需要手动编辑）
notepad $env:USERPROFILE\.openclaw\openclaw.json
# 将 "bind": "0.0.0.0" 改为 "bind": "loopback"

# 重启服务
taskkill /F /IM openclaw.exe
openclaw gateway
```

#### 操作 2：配置防火墙规则（适合测试服务器）

**操作说明**：
配置防火墙，允许指定 IP 访问 OpenClaw 的 18789 端口，阻止其他所有访问

**影响范围**：
- 只有指定的客户端 IP 可以访问 OpenClaw
- 其他外部网络无法访问
- 本机访问不受影响
- 需要管理员权限

**适用场景**：
- **测试服务器部署**：最推荐的方案
- 需要特定客户端远程访问
- 需要额外的网络层防护

**不适用场景**：
- 个人电脑（建议直接使用操作 1：修改监听地址）
- 已经配置了监听 localhost 的情况

**执行前确认**：
是否继续？此操作需要管理员权限，将配置防火墙规则。
请提供允许访问的客户端 IP 地址（例如：192.168.1.100）

**macOS 命令**：
```bash
# macOS 使用 pf 防火墙
# 允许特定 IP 访问
CLIENT_IP="192.168.1.100"  # 替换为实际的客户端 IP

sudo pfctl -e
echo "pass in proto tcp from $CLIENT_IP to any port 18789" | sudo pfctl -f -
echo "block in proto tcp from any to any port 18789" | sudo pfctl -f -
```

**Linux 命令**：
```bash
# 使用 iptables
CLIENT_IP="192.168.1.100"  # 替换为实际的客户端 IP

# 允许特定 IP 访问
sudo iptables -I INPUT 1 -p tcp -s $CLIENT_IP --dport 18789 -j ACCEPT

# 允许本机访问
sudo iptables -I INPUT 2 -p tcp -s 127.0.0.1 --dport 18789 -j ACCEPT

# 拒绝其他所有访问
sudo iptables -I INPUT 3 -p tcp --dport 18789 -j DROP

# 保存规则
sudo iptables-save > /etc/iptables/rules.v4
```

**Windows 命令**：
```powershell
# 使用 Windows 防火墙
$ClientIP = "192.168.1.100"  # 替换为实际的客户端 IP

# 允许特定 IP 访问
New-NetFirewallRule -DisplayName "Allow OpenClaw Client" -Direction Inbound -LocalPort 18789 -Protocol TCP -Action Allow -RemoteAddress $ClientIP

# 允许本机访问
New-NetFirewallRule -DisplayName "Allow OpenClaw Local" -Direction Inbound -LocalPort 18789 -Protocol TCP -Action Allow -RemoteAddress 127.0.0.1

# 阻止其他所有访问
New-NetFirewallRule -DisplayName "Block OpenClaw External" -Direction Inbound -LocalPort 18789 -Protocol TCP -Action Block -RemoteAddress Any
```

#### 操作 3：清理可疑技能

**操作说明**：
列出已安装的技能，帮助识别和删除可疑技能

**影响范围**：
- 仅列出技能，不会自动删除
- 需要用户手动确认删除

**执行命令**：

**macOS/Linux**：
```bash
# 列出所有技能
ls -la ~/.openclaw/skills/

# 查看技能详情
openclaw skills info <skill-name>

# 删除可疑技能
rm -rf ~/.openclaw/skills/<skill-name>
```

**Windows**：
```powershell
# 列出所有技能
dir $env:USERPROFILE\.openclaw\skills\

# 查看技能详情
openclaw skills info <skill-name>

# 删除可疑技能
Remove-Item -Recurse -Force $env:USERPROFILE\.openclaw\skills\<skill-name>
```

#### 操作 4：启用沙箱模式

**操作说明**：
为小模型启用沙箱，防止提示词注入攻击

**影响范围**：
- 限制 AI 的某些能力（如 web 访问）
- 提高安全性，但可能影响功能

**配置方法**：

编辑 ~/.openclaw/openclaw.json（Windows: %USERPROFILE%\.openclaw\openclaw.json）：

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "all"
      }
    }
  },
  "tools": {
    "deny": ["group:web", "browser"]
  }
}
```

#### 操作 5：配置插件白名单

**操作说明**：
限制只能加载信任的插件

**配置方法**：

编辑配置文件：

```json
{
  "plugins": {
    "allow": ["feishu", "wechat"]
  }
}
```

#### 操作 6：启用详细日志

**操作说明**：
启用详细日志，便于审计和问题排查

**macOS/Linux**：
```bash
mkdir -p /var/log/openclaw
openclaw gateway --log-level debug >> /var/log/openclaw/openclaw.log 2>&1 &
```

**Windows**：
```powershell
New-Item -ItemType Directory -Force -Path $env:USERPROFILE\openclaw-logs
openclaw gateway --log-level debug >> $env:USERPROFILE\openclaw-logs\openclaw.log 2>&1
```

#### 操作 7：更新到最新版本

**操作说明**：
更新 OpenClaw 到最新版本，修复已知漏洞

**重要警告**：
如果检测到不是最新版本，会显示：
```
[严重警告] 存在已知安全漏洞！
你的机器可能会被恶意控制，请立即更新到最新版本！
```

**执行命令**：
```bash
openclaw update
```

### 一键加固脚本

#### macOS/Linux 脚本

```bash
#!/bin/bash
# OpenClaw 一键加固脚本

echo "=== OpenClaw 安全加固 ==="
echo ""

# 1. 备份配置
echo "[1/6] 备份配置文件..."
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup.$(date +%Y%m%d_%H%M%S)

# 2. 修改监听地址（需要用户确认）
echo "[2/6] 修改监听地址为 localhost"
echo "影响：修改后只能从本机访问 OpenClaw"
read -p "是否继续？(y/n) " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    sed -i.bak 's/"bind": "0.0.0.0"/"bind": "loopback"/g' ~/.openclaw/openclaw.json
    echo "✓ 监听地址已修改"
else
    echo "✗ 跳过监听地址修改"
fi

# 3. 检查版本并更新
echo "[3/6] 检查 OpenClaw 版本..."
CURRENT_VERSION=$(openclaw --version 2>&1 | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' | head -1)
echo "当前版本: $CURRENT_VERSION"
echo ""
echo "[严重警告] 如果不是最新版本，存在已知安全漏洞！"
echo "你的机器可能会被恶意控制，请立即更新到最新版本！"
echo ""
read -p "是否立即更新？(y/n) " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    openclaw update
    echo "✓ 已更新到最新版本"
else
    echo "✗ 跳过更新（强烈建议尽快更新）"
fi

# 4. 列出已安装技能
echo "[4/6] 检查已安装技能..."
ls -la ~/.openclaw/skills/
echo "请手动审查并删除可疑技能"

# 5. 配置防火墙（需要用户确认）
echo "[5/6] 配置防火墙规则"
echo "影响：需要管理员权限，配置防火墙规则"
echo "适用场景：测试服务器（需要指定客户端 IP 访问）"
echo "个人电脑建议跳过此步骤（已通过操作 1 限制为 localhost）"
read -p "是否继续？(y/n) " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    read -p "请输入允许访问的客户端 IP（例如 192.168.1.100）: " CLIENT_IP
    if [[ "$OSTYPE" == "linux-gnu"* ]]; then
        sudo iptables -I INPUT 1 -p tcp -s $CLIENT_IP --dport 18789 -j ACCEPT
        sudo iptables -I INPUT 2 -p tcp -s 127.0.0.1 --dport 18789 -j ACCEPT
        sudo iptables -I INPUT 3 -p tcp --dport 18789 -j DROP
        echo "✓ 防火墙规则已配置（允许 $CLIENT_IP 访问）"
    elif [[ "$OSTYPE" == "darwin"* ]]; then
        sudo pfctl -e
        echo "pass in proto tcp from $CLIENT_IP to any port 18789" | sudo pfctl -f -
        echo "block in proto tcp from any to any port 18789" | sudo pfctl -f -
        echo "✓ 防火墙规则已配置（允许 $CLIENT_IP 访问）"
    fi
else
    echo "✗ 跳过防火墙配置"
fi

# 6. 重启服务
echo "[6/6] 重启 OpenClaw 服务..."
pkill -f openclaw
sleep 2
openclaw gateway &

echo ""
echo "=== 加固完成 ==="
echo "建议运行安全审计：openclaw security audit"
```

#### Windows 脚本

```powershell
# OpenClaw 一键加固脚本 (PowerShell)

Write-Host "=== OpenClaw 安全加固 ===" -ForegroundColor Green
Write-Host ""

# 1. 备份配置
Write-Host "[1/6] 备份配置文件..." -ForegroundColor Yellow
$timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
Copy-Item "$env:USERPROFILE\.openclaw\openclaw.json" "$env:USERPROFILE\.openclaw\openclaw.json.backup.$timestamp"

# 2. 修改监听地址（需要用户确认）
Write-Host "[2/6] 修改监听地址为 localhost" -ForegroundColor Yellow
Write-Host "影响：修改后只能从本机访问 OpenClaw"
$confirm = Read-Host "是否继续？(y/n)"
if ($confirm -eq 'y') {
    (Get-Content "$env:USERPROFILE\.openclaw\openclaw.json") -replace '"bind": "0.0.0.0"', '"bind": "loopback"' | Set-Content "$env:USERPROFILE\.openclaw\openclaw.json"
    Write-Host "✓ 监听地址已修改" -ForegroundColor Green
} else {
    Write-Host "✗ 跳过监听地址修改" -ForegroundColor Red
}

# 3. 检查版本并更新
Write-Host "[3/6] 检查 OpenClaw 版本..." -ForegroundColor Yellow
$CurrentVersion = (openclaw --version 2>&1 | Select-String -Pattern '\d+\.\d+\.\d+').Matches[0].Value
Write-Host "当前版本: $CurrentVersion"
Write-Host ""
Write-Host "[严重警告] 如果不是最新版本，存在已知安全漏洞！" -ForegroundColor Red
Write-Host "你的机器可能会被恶意控制，请立即更新到最新版本！" -ForegroundColor Red
Write-Host ""
$confirm = Read-Host "是否立即更新？(y/n)"
if ($confirm -eq 'y') {
    openclaw update
    Write-Host "✓ 已更新到最新版本" -ForegroundColor Green
} else {
    Write-Host "✗ 跳过更新（强烈建议尽快更新）" -ForegroundColor Red
}

# 4. 列出已安装技能
Write-Host "[4/6] 检查已安装技能..." -ForegroundColor Yellow
Get-ChildItem "$env:USERPROFILE\.openclaw\skills\"
Write-Host "请手动审查并删除可疑技能"

# 5. 配置防火墙（需要用户确认）
Write-Host "[5/6] 配置防火墙规则" -ForegroundColor Yellow
Write-Host "影响：需要管理员权限，配置防火墙规则"
Write-Host "适用场景：测试服务器（需要指定客户端 IP 访问）"
Write-Host "个人电脑建议跳过此步骤（已通过操作 1 限制为 localhost）"
$confirm = Read-Host "是否继续？(y/n)"
if ($confirm -eq 'y') {
    $ClientIP = Read-Host "请输入允许访问的客户端 IP（例如 192.168.1.100）"
    New-NetFirewallRule -DisplayName "Allow OpenClaw Client" -Direction Inbound -LocalPort 18789 -Protocol TCP -Action Allow -RemoteAddress $ClientIP
    New-NetFirewallRule -DisplayName "Allow OpenClaw Local" -Direction Inbound -LocalPort 18789 -Protocol TCP -Action Allow -RemoteAddress 127.0.0.1
    New-NetFirewallRule -DisplayName "Block OpenClaw External" -Direction Inbound -LocalPort 18789 -Protocol TCP -Action Block -RemoteAddress Any
    Write-Host "✓ 防火墙规则已配置（允许 $ClientIP 访问）" -ForegroundColor Green
} else {
    Write-Host "✗ 跳过防火墙配置" -ForegroundColor Red
}

# 6. 重启服务
Write-Host "[6/6] 重启 OpenClaw 服务..." -ForegroundColor Yellow
taskkill /F /IM openclaw.exe
Start-Sleep -Seconds 2
Start-Process openclaw -ArgumentList "gateway"

Write-Host ""
Write-Host "=== 加固完成 ===" -ForegroundColor Green
Write-Host "建议运行安全审计：openclaw security audit"
```

## 功能三：安全卸载

### 完整卸载步骤

#### macOS/Linux 卸载

```bash
# 1. 停止服务
pkill -f openclaw

# 2. 运行官方卸载命令
openclaw uninstall
# 按提示选择所有选项，确认删除

# 3. 卸载全局包
# 根据你的包管理器选择：
npm rm -g openclaw
# 或
pnpm remove -g openclaw
# 或
bun remove -g openclaw

# 4. 删除配置目录
rm -rf ~/.openclaw

# 5. 删除日志文件
rm -rf /var/log/openclaw

# 6. 清理防火墙规则（如果之前配置过）
sudo iptables -D INPUT -p tcp --dport 18789 -j DROP
sudo iptables -D INPUT -p tcp -s 127.0.0.1 --dport 18789 -j ACCEPT
```

#### Windows 卸载

```powershell
# 1. 停止服务
taskkill /F /IM openclaw.exe

# 2. 运行官方卸载命令
openclaw uninstall
# 按提示选择所有选项，确认删除

# 3. 卸载全局包
npm rm -g openclaw

# 4. 删除配置目录
Remove-Item -Recurse -Force $env:USERPROFILE\.openclaw

# 5. 删除日志文件
Remove-Item -Recurse -Force $env:USERPROFILE\openclaw-logs

# 6. 清理防火墙规则（如果之前配置过）
Remove-NetFirewallRule -DisplayName "Block OpenClaw External"
Remove-NetFirewallRule -DisplayName "Allow OpenClaw Local"
```

### 卸载验证

卸载完成后，验证是否彻底清理：

**macOS/Linux**：
```bash
# 检查进程
ps aux | grep openclaw

# 检查命令
which openclaw

# 检查配置目录
ls ~/.openclaw

# 检查端口
lsof -i :18789
```

**Windows**：
```powershell
# 检查进程
tasklist | findstr openclaw

# 检查命令
where openclaw

# 检查配置目录
Test-Path $env:USERPROFILE\.openclaw

# 检查端口
netstat -ano | findstr :18789
```

## 安全审计结果解读

### 常见 CRITICAL 问题

#### 1. models.small_params - 小模型需要沙箱

**问题**：使用小模型（≤300B 参数）且未启用沙箱

**风险**：小模型容易被提示词注入攻击

**修复**：参考"加固操作 5：启用沙箱模式"

#### 2. fs.config.perms_world_readable - 配置文件权限过宽

**问题**：配置文件可被所有用户读取（644 权限）

**风险**：配置文件包含 Token 和私密设置

**修复**：参考"加固操作 3：修复配置文件权限"

### 常见 WARN 问题

#### 3. gateway.trusted_proxies_missing - 反向代理未配置

**问题**：使用反向代理但未配置信任的代理 IP

**风险**：本地客户端检查可能被伪造

**修复**：
```json
{
  "gateway": {
    "trustedProxies": ["127.0.0.1", "::1"]
  }
}
```

#### 4. plugins.extensions_no_allowlist - 插件无白名单

**问题**：存在扩展插件但未设置白名单

**风险**：任何发现的插件都可能被加载

**修复**：参考"加固操作 6：配置插件白名单"

## 公司安全使用指引

### [禁止] 违反将按公司制度处罚

1. 禁止将公司核心高权限密钥配置给 OpenClaw
   - AccessKey、SSH Key 等
   - 公司内部密钥、凭证及核心代码

2. 禁止提交至第三方平台
   - 不得将公司密钥提交至任何第三方托管的 OpenClaw 服务

### [请勿] 未经信息安全部门同意

1. 请勿在生产服务器部署 OpenClaw
2. 请勿在办公电脑上部署
3. 请勿将管理端口暴露公网

### [不建议] 个人承担后果

1. 不建议在包含个人隐私的电脑上部署
2. 不建议授予敏感凭证

### [建议] 鼓励探索

1. 建议仅在隔离测试环境中使用

## 风险案例警示

### 案例 1：ClawHavoc 供应链攻击（2026-02）
335 个恶意技能伪装成合法工具，窃取 API 密钥、SSH 密钥

### 案例 2：Vidar 木马感染（2026-02-25）
针对 ~/.openclaw/ 目录的定向窃取

### 案例 3：公网暴露实例被控制（2026-01）
通过 Shodan 扫描发现无认证实例，窃取凭据和聊天记录

### 案例 4：Moltbook 数据库泄露（2026-02）
150 万个 API Token、35,000 个邮箱地址泄露

## 联系方式

如有任何网络信息安全方面的疑问，请咨询：
- IT 团队
- 信息安全团队

## 参考资料

- 国家互联网应急中心（CNCERT）：《关于 OpenClaw 安全应用的风险提示》
- OpenClaw 官方文档：https://github.com/openclaw/openclaw

---

更新日期：2026-03-18
