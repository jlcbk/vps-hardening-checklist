# VPS Hardening Checklist

面向 **Debian / Ubuntu** 新 VPS 的基础安全接手清单。  
设计给 **SSH 上去的 agent（或人）逐步执行**：每步都是 **检查 → 执行 → 验证**，并标明会锁死机器的红线。

## 怎么用

1. SSH 到新 VPS  
2. 打开本仓库的 [`docs/vps-hardening-checklist.md`](docs/vps-hardening-checklist.md)  
3. 填好文件顶部的参数  
4. 严格按章节顺序执行；任何可能断开 SSH 的步骤，先用**新会话**验证  
5. 结束后输出第 9 节验收报告

### 给 agent 的最短提示词

```text
SSH 到这台新 VPS，严格按 docs/vps-hardening-checklist.md 执行。
每完成一个大节就验证；任何可能断开 SSH 的步骤先新开会话确认。
不要做清单第 10 节禁止项。结束后输出第 9 节验收报告。

参数：
- user: deploy
- pubkey: <粘贴你的公钥>
- timezone: Asia/Shanghai
- ssh_port: 22
- allow_http: false
- allow_https: false
- lock_root_password: false
```

## 覆盖范围（P0–P1）

- 系统更新与基础包
- 管理员用户 + SSH 公钥
- SSH 加固（禁 root / 禁密码）
- UFW 防火墙
- fail2ban
- unattended-upgrades
- 轻量 sysctl 与最终验收

**不包含：** 全量 CIS、复杂 VPN 拓扑、生产 Docker 网络深改、入侵检测全家桶。

## 安全铁律

1. 未验证密钥登录前，不关密码登录  
2. 未放行 SSH 前，不 `ufw enable`  
3. 未 `sshd -t` 通过前，不重启 / reload ssh  
4. 改 SSH / 防火墙时，保持当前会话不退出，并用新会话验证  
5. 不确定时只报告，不执行破坏性步骤

## License

MIT
