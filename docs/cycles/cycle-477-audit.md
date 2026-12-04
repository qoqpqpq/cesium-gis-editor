# Cycle 477 审计（2026-12-04 09:45）

## 触发
- 用户对 cycle-476 的提问作答：证书复发隐患 → 选「**每日自动 reload（推荐）**」；编辑器 → 「很多功能没有实际意义，然后也不好用」（具体点待定，未在本轮展开）。

## 落地（已获用户批准，部署变更）
- 新增主机侧 systemd unit（非仓库文件，审计记录为准）：
  - `/etc/systemd/system/gis-caddy-reload.service`：oneshot，`ExecStart=/bin/systemctl reload-or-restart gis-caddy.service`。
  - `/etc/systemd/system/gis-caddy-reload.timer`：`OnCalendar=*-*-* 03:00:00`、`Persistent=true`、`WantedBy=timers.target`。
- `systemctl daemon-reload` + `enable --now gis-caddy-reload.timer`。

## 验证
| 检查 | 结果 |
|---|---|
| `gis-caddy-reload.timer` active | ✅（next Dec 5 03:00 CST） |
| 手动 `start gis-caddy-reload.service` | exit=0 ✅ |
| `gis-caddy` / `gis-node` active | ✅ / ✅ |
| 下发证书 | `Dec 3 00:21 → Dec 9 16:21`（有效）✅ |
| 严格 TLS 主页 | `HTTP 200` ✅ |

## 效果
- 每日 03:00 reload gis-caddy → 每次 LE shortlived 续证后 24h 内被加载，杜绝 R-5204 复发。
- 证书当前有效期至 Dec 9；timer 已覆盖 Dec 5–10 连续 reload。

## 遗留
- R-5204 复发隐患 → 已加防护，**closed（防护就位）**；风险台账补记。
- 编辑器 UX：「很多功能没实际意义 + 不好用」——待用户圈定具体功能后再动（禁止凭空造需求）。
