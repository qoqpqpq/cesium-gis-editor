# Cycle 476 审计（2026-12-03 21:31–21:50）

## 触发
- 用户打断每小时周期，要求「向我提问」→ 对 UC-5 复验提问 → 用户答复「两边都要再改」，并给出两张截图（DevTools + 渲染出错页），说明**应为 bug，先修 bug 再优化**。

## 缺陷（P0，公网应用不可用）
**现象**：`https://129.204.202.173:5175/` 报 `Failed to load resource: net::ERR_CERT_DATE_INVALID`（`:5175/assets/index-CBcFAM_D.js`），连锁 `TypeError: Failed to fetch dynamically imported module` → 错误边界「渲染出错」，页面不可用。

**根因**（已定位）：
- `/etc/caddy/Caddyfile.gis` 用**静态证书文件路径**（`.../letsencrypt.org-directory/129.204.202.173/129.204.202.173.crt`）。
- 该证书已被自动续期为有效窗口 `notBefore=Dec 3 00:21 → notAfter=Dec 9 16:21 (2026)`（磁盘文件已更新）。
- 但 `gis-caddy` 进程（pid 220792）在续证后**未 reload**，仍向客户端下发**已过期**的旧证书 `notBefore=Nov 23 05:25 → notAfter=Nov 29 21:25 (2026)`（`openssl s_client` 实测下发链即为该过期证书）。
- 浏览器按日期拒绝 → JS 模块全部无法加载 → React 无法启动 → 错误边界。
- 既往守卫 `curl -sk` **跳过证书校验**故一直返回 200，掩盖该缺陷（本轮改为不带 `-k` 的严格校验才发现）。

**修复**：`sudo systemctl restart gis-caddy`（加载磁盘上已续发证书），未改 Caddyfile、未改任何源码。

## 验证
| 检查 | 结果 |
|---|---|
| `systemctl is-active gis-caddy gis-node` | active / active |
| 实际下发证书日期 | `notBefore=Dec 3 00:21` / `notAfter=Dec 9 16:21`（含当前 Dec 3 13:47 UTC）✅ |
| 主页面（严格 TLS，**不带 `-k`**） | `HTTP 200` ✅ |
| 主模块 `/assets/index-CPFkXYLm.js` | `HTTP 200`，172775 bytes ✅ |
| 前端节点 `http://127.0.0.1:3001/` | `HTTP 200` ✅ |

## 变更范围
- 主机侧：`gis-caddy` 服务重启（运维操作）。
- 仓库内：仅本审计 + 风险台账 + 状态（无源码改动）。

## 复发隐患（登记 R-5204，待用户决策）
证书有效期仅 6.75 天（shortlived），下次续证后 `gis-caddy` **仍会持有旧证书直到再次 reload**。两个候选修法（均为部署变更，需审批）：
1. 新增 `gis-caddy-reload.timer`（每日 `systemctl reload-or-restart gis-caddy`）——最小侵入。
2. 让 `Caddyfile.gis` 改用 Caddy 内建自动 TLS（去掉静态路径），使续证在进程内自动生效——更彻底但改动站点配置。

## 遗留
- UC-5 复验：用户选择「两边都要再改」；左侧=「交互功能不好用」，右侧=用户先发 bug 截图优先修 bug。**bug 已修**，UI 打磨待用户下一步具体指示。
