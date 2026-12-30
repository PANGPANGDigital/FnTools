# 飞牛工具箱（FnTools）

> **二开声明**：本项目是基于 [CiaoBye/fntools](https://github.com/CiaoBye/fntools) 进行二次开发的独立维护版本，由 **PANGPANG** 维护。版本号自 `v10.0.1` 起独立递增，应用内更新检查与安装包均指向 [PANGPANGDigital/FnTools](https://github.com/PANGPANGDigital/FnTools/releases)。原项目历史变更见上游 [CHANGELOG.md](https://github.com/CiaoBye/fntools/blob/main/CHANGELOG.md)。

为飞牛 fnOS 打造的可扩展、**可回滚**的系统补丁框架。每个痛点 = 一个独立补丁，按需启用，随时一键还原。

> 设计目标：让「改系统」变得**安全、可验证、可撤销**。架构约束由 [test_architecture_guards.py](fntools/tests/test_architecture_guards.py) 自动守卫，外部系统实测边界见 [AGENTS.md](AGENTS.md)。

## 核心能力

- **补丁化与干跑（dry-run）**：聚焦飞牛音乐增强的独立补丁按需启停，执行前预演计划改动。
- **内容寻址自动备份与漂移保护**：写前快照 + SHA-256 去重；若文件被外部或系统升级改过，默认跳过不盲覆（需 `--force` 强制），卸载自动延迟判定并回滚。
- **默认管理员令牌鉴权（fail-closed）**：`admin_token`（`0600`）+ HMAC 会话 + 撤销表；支持 `fntools config --set require_admin_token=false` 切至受限可信内网模式。

## 内置功能

> 自 `v10.0.3` 精简起移除原上游「影视」与「图标」模块（升级前请先在旧版本停用并回滚相关补丁），仅保留飞牛音乐增强与核心底座。

| 分组 | 补丁 ID | 能力简介 |
|---|---|---|
| 音乐 | `music-artist-cover` | 歌手本地 `artist.jpg` 导入、多源在线搜图、歌手页换封面按钮 |
| 音乐 | `music-metadata-sync` | 曲目元数据差异检测、扫描后补齐空缺年份、本地歌词待导入与重复专辑整理 |
| 音乐 | `music-auto-refresh` | 文件变更自动刷新元数据与歌词，并在末尾自动收口重复专辑与增量净化 |
| 音乐 | `music-artist-align` | 合唱/客串歌手列表持续净化（可逐行回滚） |
| 音乐 | `music-year-review` | 零侵入只读采集播放记录、四套原创风格 8 幕年度听歌总结与本地海报导出 |

## 安装与使用

1. 前往 [GitHub Releases](https://github.com/PANGPANGDigital/FnTools/releases/latest) 下载 `fntools.fpk`
2. 飞牛 **应用中心 → 左下角「手动安装」** 选择该文件（声明 `install_type = root`）
3. 访问 `http://<NAS_IP>:18080`（或在终端查看 `<数据目录>/admin_token` 登录）

### 常用命令

```bash
fntools doctor                      # 环境/鉴权/补丁状态自检
fntools status / list               # 查看环境与补丁状态
fntools enable <id> [--dry-run]     # 启用或预演补丁
fntools disable <id>                # 停用并回滚
fntools backups / rollback <id>     # 查看或回滚指定备份
fntools rollback-all [--force]      # 一键回滚全部补丁
fntools config --set key=value      # 修改配置
fntools logs --type audit -n 100    # 查看审计日志
fntools music-diagnose [--json]     # 音乐补丁环境体检
```

## 开发、测试与部署

```bash
# 从 fntools/ 目录运行本地全套验证（含领域套件、属性测试、形式化不变量与架构守卫）
TZ=Asia/Shanghai python3 tools/test_local.py
python3 tests/test_architecture_guards.py
bash tests/test_lifecycle.sh
python3 tools/benchmark.py             # 核心热路径性能基准

# 同步 CHANGELOG → 向导并部署打包
python3 tools/sync_wizard_changelog.py --check
bash tools/deploy.sh --verify          # 构建并校验 .fpk
bash tools/deploy.sh --install         # 自动在 NAS 上原地升级并验证
```

> 变更日志见 [CHANGELOG.md](CHANGELOG.md)。
