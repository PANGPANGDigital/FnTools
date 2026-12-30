# 更新日志

本项目为基于 [CiaoBye/fntools](https://github.com/CiaoBye/fntools) 二次开发的自维护版本，版本号自 `10.0.1` 起独立递增。此前历史版本变更见上游仓库 [CHANGELOG.md](https://github.com/CiaoBye/fntools/blob/main/CHANGELOG.md)。

## [10.0.2] — 2026-12-30
- **精简更新日志与完善二开标识**：安装/升级向导与更新日志仅保留自维护版本记录（自 `v10.0.1` 起）；飞牛应用中心开发者信息更新为 `PANGPANG`（指向 `PANGPANGDigital`）；README 补充二次开发来源与独立维护说明。

## [10.0.1] — 2026-12-30
- **切换应用更新源至 `PANGPANGDigital/FnTools` 并修复版本检测逻辑**：更新检查与原地升级源改为指向自维护仓库 `PANGPANGDigital/FnTools`（版本号自 `10.0.1` 起独立递增）；隔离并清理旧上游仓库缓存（禁止用跨仓缓存触发升级），遇到 `HTTP 404`（尚无正式 Release）时给出明确提示，检查失败不推进 `checked_ts` 避免压制 12 小时自动重试，当本地版本高于远端最新 Release 或仓库变更时主动重查，并将前端说明区分为「高于远端最新 vX」。
