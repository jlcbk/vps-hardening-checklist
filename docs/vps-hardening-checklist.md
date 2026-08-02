# VPS 基础安全接手清单（Debian / Ubuntu）

> 适用：全新或接近全新的 Debian / Ubuntu VPS  
> 执行者：SSH 上去的 agent 或人工  
> 原则：任何可能断 SSH 的操作，先保证有第二条登录路径（当前会话不关，或厂商 Console 可用）

---

## 参数（开干前填好）

```yaml
user: deploy
ssh_port: 22                 # 不改就保持 22
pubkey: "ssh-ed25519 AAAA... your-key-comment"
timezone: Asia/Shanghai
allow_http: false
allow_https: false
enable_fail2ban: true
unattended_upgrades: true
automatic_reboot: false
lock_root_password: false    # 默认 false；仅当 Console 可用且 sudo 已验证后可改 true
extra_ufw_rules: []          # 例: ["100.64.0.0/10 22/tcp"] 给 Tailscale
```

**规则：** agent 先读参数；缺 `pubkey` 或关键项就停下来问，不瞎猜。

下文用 `{{user}}`、`{{ssh_port}}`、`{{pubkey}}`、`{{timezone}}` 表示参数替换。

---

## 0. 开工前约束（必须遵守）

- [ ] 确认系统：`cat /etc/os-release`（仅 Debian / Ubuntu）
- [ ] 确认权限：当前为 root，或具备可用的 `sudo`
- [ ] 确认有**厂商 Web Console / VNC** 作为保底
- [ ] **不要关闭当前 SSH 会话**；改 SSH / 防火墙后用**新开会话**验证
- [ ] 若机器已有业务、复杂 iptables、或生产 Docker 流量：先停，改为“只审计不改动”

### 红线

1. 未验证密钥登录前，**不关**密码登录  
2. 未放行 SSH 前，**不** `ufw enable`  
3. 未 `sshd -t` 通过前，**不** restart/reload ssh  
4. 不确定时，只报告、不执行破坏性步骤  
5. 检测到非 Debian/Ubuntu，或关键服务会中断且用户未授权 → **abort**

---

## 1. 采集现状（只读）

```bash
hostnamectl
cat /etc/os-release
uname -a
whoami
id
timedatectl
ss -tlnp
ufw status verbose 2>/dev/null || true
systemctl is-active ssh 2>/dev/null || systemctl is-active sshd 2>/dev/null || true
sshd -T 2>/dev/null | egrep '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|permitemptypasswords|maxauthtries|allowusers|x11forwarding) ' || true
dpkg -l | egrep 'fail2ban|unattended-upgrades|ufw' || true
ls /etc/ssh/sshd_config.d 2>/dev/null || true
```

### 记录

- 当前 SSH 端口
- 是否已有非 root 管理用户
- 是否已启用 UFW / fail2ban / 自动更新
- 当前监听端口列表
- 是否已安装 Docker（有则后续防火墙需谨慎）

```bash
command -v docker >/dev/null && docker --version || echo "no docker"
```

---

## 2. 系统更新与基础包

**目标：** 补丁最新，装好后续工具。

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get -y full-upgrade
apt-get -y install \
  sudo ufw fail2ban unattended-upgrades apt-listchanges \
  curl wget ca-certificates gnupg git vim htop \
  systemd-timesyncd
```

### 时区与 NTP

```bash
timedatectl set-timezone "{{timezone}}"
timedatectl set-ntp true
timedatectl status
```

### 验证

- [ ] 基础包已安装：`sudo` `ufw` `fail2ban` `unattended-upgrades`
- [ ] 时区正确，NTP 已启用

---

## 3. 管理员用户 + SSH 公钥

**目标：** 日常不用 root；仅密钥登录 `{{user}}`。

```bash
# 用户不存在则创建
id "{{user}}" 2>/dev/null || adduser --disabled-password --gecos "" "{{user}}"
usermod -aG sudo "{{user}}"

install -d -m 700 -o "{{user}}" -g "{{user}}" "/home/{{user}}/.ssh"
AUTH_KEYS="/home/{{user}}/.ssh/authorized_keys"
touch "$AUTH_KEYS"
chmod 600 "$AUTH_KEYS"
chown "{{user}}:{{user}}" "$AUTH_KEYS"

# 公钥不存在再追加，避免重复
grep -qxF "{{pubkey}}" "$AUTH_KEYS" || echo "{{pubkey}}" >> "$AUTH_KEYS"
chmod 700 "/home/{{user}}/.ssh"
chmod 600 "$AUTH_KEYS"
chown -R "{{user}}:{{user}}" "/home/{{user}}/.ssh"
```

### sudo

默认加入 `sudo` 组即可。个人单机若需免密（可选）：

```bash
echo '{{user}} ALL=(ALL) NOPASSWD:ALL' > "/etc/sudoers.d/{{user}}"
chmod 440 "/etc/sudoers.d/{{user}}"
visudo -cf "/etc/sudoers.d/{{user}}"
```

> 生产或多用户环境更建议保留密码 sudo，或做命令级限制。

### 验证（新开 SSH，勿关旧会话）

```bash
ssh -i <private-key> {{user}}@<ip> 'whoami && id && sudo -n true'
```

- [ ] `{{user}}` 可密钥登录
- [ ] `{{user}}` 可 sudo
- [ ] 旧 root/管理会话仍在，以备回滚

**未通过验证前，禁止进入第 4 节关闭密码登录。**

---

## 4. SSH 加固

**目标：** 仅密钥、禁 root 远程、限制尝试次数。  
**推荐：** 写 drop-in，不直接大改主配置。

### 写入配置

文件：`/etc/ssh/sshd_config.d/99-hardening.conf`

```conf
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowUsers {{user}}
# 若要改端口，取消下一行注释，并同步 UFW
# Port {{ssh_port}}
```

若 `{{ssh_port}} != 22`，则必须显式设置：

```conf
Port {{ssh_port}}
```

### 应用顺序

```bash
# 确保 Include 生效（现代 Ubuntu/Debian 默认有）
grep -E '^\s*Include\s+/etc/ssh/sshd_config\.d/\*\.conf' /etc/ssh/sshd_config

sshd -t
systemctl reload ssh 2>/dev/null || systemctl reload sshd
```

### 验证（新会话）

```bash
sshd -T | egrep '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|permitemptypasswords|maxauthtries|allowusers|x11forwarding) '
ssh {{user}}@<ip> -p {{ssh_port}} 'echo ok'     # 应成功
ssh root@<ip> -p {{ssh_port}} 'echo root'       # 应失败
```

- [ ] 新会话 `{{user}}` 正常
- [ ] root 远程登录被拒
- [ ] 密码登录被拒
- [ ] 旧会话暂不退出

### 关于改端口

可选。能降 bot 噪音，**不提升实质安全**。若改端口，顺序必须是：

1. UFW 先 `allow {{ssh_port}}/tcp`
2. 再改 sshd `Port`
3. 新端口验证成功
4. 再删除旧端口放行规则

---

## 5. 防火墙 UFW

**目标：** 默认拒入，只开必要端口。

### Docker 警告

```bash
if command -v docker >/dev/null; then
  echo "WARNING: Docker detected. Docker may bypass UFW. Do not assume UFW alone protects published container ports."
fi
```

若检测到 Docker 且用户未明确要求，**不要**自作主张改 Docker iptables；在验收报告里标风险。

### 配置

```bash
ufw default deny incoming
ufw default allow outgoing

# 放行 SSH（优先用端口，避免 OpenSSH profile 与自定义端口不一致）
ufw allow {{ssh_port}}/tcp comment 'SSH'

# 按参数开放 Web
# allow_http == true  → ufw allow 80/tcp comment 'HTTP'
# allow_https == true → ufw allow 443/tcp comment 'HTTPS'

# extra_ufw_rules 逐条添加，例如：
# ufw allow from 100.64.0.0/10 to any port {{ssh_port}} proto tcp comment 'Tailscale SSH'

ufw --force enable
ufw status verbose numbered
```

### 验证

- [ ] `Status: active`
- [ ] `{{ssh_port}}/tcp` 在 allow 列表
- [ ] 新 SSH 仍可连接
- [ ] 不需要的端口未对公网开放（对照 `ss -tlnp`）

---

## 6. fail2ban

**条件：** `enable_fail2ban: true`

**目标：** SSH 暴力尝试自动封禁。

文件：`/etc/fail2ban/jail.local`

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd
# 可选白名单（固定出口 IP 时建议加）
# ignoreip = 127.0.0.1/8 ::1 203.0.113.10

[sshd]
enabled = true
port    = {{ssh_port}}
filter  = sshd
```

```bash
systemctl enable --now fail2ban
fail2ban-client status
fail2ban-client status sshd
```

### 验证

- [ ] `sshd` jail 已 enabled
- [ ] 不会明显误 ban 自己常用出口（无固定 IP 可先不设 ignoreip）

---

## 7. 自动安全更新

**条件：** `unattended_upgrades: true`

**目标：** 自动装安全补丁；是否自动重启由 `automatic_reboot` 决定。

```bash
dpkg-reconfigure -f noninteractive unattended-upgrades
```

确保自动更新开关存在，例如 `/etc/apt/apt.conf.d/20auto-upgrades`：

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

在 `/etc/apt/apt.conf.d/50unattended-upgrades` 中建议：

- 启用 security 源自动升级
- `Unattended-Upgrade::Automatic-Reboot` 按参数：
  - `automatic_reboot: false` → `"false"`
  - `automatic_reboot: true` → `"true"`（可再设 `Automatic-Reboot-Time`）

```bash
systemctl enable unattended-upgrades
systemctl start unattended-upgrades || true
systemctl status unattended-upgrades --no-pager || true
unattended-upgrade --dry-run 2>/dev/null || true
```

### 验证

- [ ] unattended-upgrades 已启用
- [ ] auto-reboot 符合参数

---

## 8. 收尾加固（轻量）

按需执行，不要一次上 CIS 全套。

- [ ] 检查 `/home/{{user}}/.ssh/authorized_keys` 无陌生钥
- [ ] 看监听端口：`ss -tlnp`，关掉不明且不需要的服务
- [ ] 设置合理 hostname（若用户提供）
- [ ] 若 `lock_root_password: true` **且** Console 可用 **且** `{{user}}` sudo 已验证：

```bash
passwd -l root
passwd -S root
```

> 默认 `lock_root_password: false`。锁 root 密码前必须确认厂商 Console 可登录。

### 可选：轻量 sysctl 网络基线

仅在用户同意时写入，例如 `/etc/sysctl.d/99-vps-baseline.conf`：

```conf
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
```

```bash
sysctl --system
```

---

## 9. 最终验收报告（必须输出）

跑完后输出下面模板，不要只说“完成”。

```text
[OS]            <distro version>
[Kernel]        <uname -r>
[User]          {{user}} (sudo: yes/no, key: yes/no)
[SSH]           port={{ssh_port}} root=no password=no pubkey=yes
[UFW]           active=yes/no; allows: ...
[fail2ban]      sshd jail=active/inactive/skipped
[Updates]       unattended-upgrades=enabled/disabled; auto-reboot=yes/no
[Timezone]      {{timezone}}
[Listeners]     <ss -tlnp 摘要>
[Docker]        yes/no (if yes: UFW caveat noted)
[Root password] locked/not-locked
[Risks]         <未处理项，如公网多余端口、Docker 绕过 UFW 等>
[Rollback]      old session alive=yes/no; provider console assumed available
```

### 抽查命令

```bash
sshd -T | egrep '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication) '
ufw status verbose
fail2ban-client status sshd 2>/dev/null || echo 'fail2ban skipped or down'
systemctl is-enabled unattended-upgrades 2>/dev/null || true
ss -tlnp
last -a | head
```

### 验收通过标准（最小）

- [ ] 仅密钥可登录 `{{user}}`
- [ ] root 无法 SSH
- [ ] 密码认证关闭
- [ ] UFW active 且 SSH 端口放行
- [ ] 安全更新机制已启用（若参数要求）
- [ ] 报告中的 Risks 已如实列出

---

## 10. 明确不做（除非用户另说）

- 全量 CIS / dev-sec 一次硬刚
- 未确认就改 SSH 端口并关闭 22
- 未验证 sudo 就 `passwd -l root`
- 安装 IDS/审计全家桶（AIDE、auditd 全开等）
- 自动配置复杂 VPN / 面板 / 生产反代
- 在已有大量手工 iptables 规则的机器上强行 `ufw --force enable`
- 为了“好看”而禁用当前仍需要的业务端口
- 把私钥写进仓库、日志或聊天记录

---

## 11. 回滚速查

| 症状 | 处理 |
|------|------|
| 新 SSH 登不上 | 用旧会话或厂商 Console；检查 UFW 是否放行端口、sshd 是否 listen |
| reload ssh 后异常 | Console 登录；`sshd -t`；暂时移走 `99-hardening.conf` 再 reload |
| UFW 误封 | Console：`ufw allow {{ssh_port}}/tcp && ufw reload` 或 `ufw disable`（临时） |
| fail2ban 误 ban | `fail2ban-client set sshd unbanip <ip>` |
| 只剩 root 密码也丢了 | 厂商 Console / 救援模式重置；平时勿关 Console 途径 |

---

## 附录 A. 推荐默认策略（个人 VPS）

```yaml
user: deploy
ssh_port: 22
allow_http: false
allow_https: false
enable_fail2ban: true
unattended_upgrades: true
automatic_reboot: false
lock_root_password: false
```

进阶（可选，不在本清单强制范围）：

- Tailscale / WireGuard 管理面，公网 SSH 仅内网或关掉
- Cloudflare Tunnel / 反代，源站不直接暴露
- Docker 场景单独处理 `DOCKER-USER` 与绑定 `127.0.0.1`

---

## 附录 B. 给 agent 的执行口令（可复制）

```text
严格按本文件执行 VPS 加固。
1. 先读参数；缺失则询问。
2. 按 0→9 节顺序；每节先检查再改再验证。
3. 遵守第 0 节红线与第 10 节禁止项。
4. 改 SSH/UFW 时不退出当前会话，用新会话验证。
5. 结束必须输出第 9 节验收报告。
6. 遇到 Docker、已有业务、非 Debian/Ubuntu：暂停并报告，不要硬刚。
```
