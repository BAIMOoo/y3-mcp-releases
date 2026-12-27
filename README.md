<div align="center">

<img src="assets/icons/y3-mcp-social-preview.png" alt="Y3-MCP — 让 AI 不止会写 Y3 代码" width="100%">

[![Release](https://img.shields.io/github/v/release/BAIMOoo/y3-mcp-releases?label=Release&color=2563eb)](https://github.com/BAIMOoo/y3-mcp-releases/releases/latest) [![Windows x64](https://img.shields.io/badge/Windows%20x64-0284c7)](https://github.com/BAIMOoo/y3-mcp-releases/releases/latest) [![Clients](https://img.shields.io/badge/Claude%20%C2%B7%20Codex%20%C2%B7%20Antigravity%20%C2%B7%20Cursor-db2777)](https://github.com/BAIMOoo/y3-mcp-releases/releases/latest) [![License: Free Use](https://img.shields.io/badge/Free%20Use-16a34a)](LICENSE.txt)

**让 AI 不止会写 Y3 代码——直接改工程、后台跑实机、出错秒定位。**

[下载安装包](https://github.com/BAIMOoo/y3-mcp-releases/releases/latest) · [核心能力](#capabilities) · [快速上手](#quick-start) · [本机控制面板](#control-panel) · [日常更新](#update) · [问题反馈](#feedback)

</div>

<a id="capabilities"></a>

## 核心能力

| 能力 | 做什么 |
| :--- | :--- |
| 工程直改 | 物编、UI、资源与配置离线直改（`project_config` 支持离线配置项目平台道具与本地测试模拟库存），改完重建 `.gmp` 生效；外放 v73/V1 工程的原生单特效 ZIP 可离线批量导入与更新，直接写入工程根散表生效、不改 `.gmp`（活动 V2 布局直接拒绝） |
| 后台实机自测 | 默认隐藏桌面零抢焦启动且进程默认自动静音（不影响系统主音量），执行 Lua、点击交互、截图与日志一次完成 |
| 秒级诊断与隔离 | 离线 LuaLS 体检与工程校验，多 Worktree 隔离互不干扰 |
| KK 测试版发布辅助 | `y3-mcp publish` 可独立预检，在用户确认后配合本机外放版编辑器上传测试版本，默认不自动提审上架。`y3-mcp publish browser` 可检测独立浏览器环境、辅助登录 KK 作者之家。`y3-mcp setup` 自动安装和更新 `y3-kk-publish` 指南（`SKILL.md` + 7 本参考分册，覆盖 `maptest`/测试大厅/正式上线三阶段可用性与 25 条不可逆红线） |
| 托盘与免登录反馈 | 常驻托盘与本机控制面板（`/ui`），反馈页免 GitHub 账号 |

<a id="control-panel"></a>

## 本机控制面板

服务启动后双击系统托盘的 Y3-MCP 图标（或打开 `http://127.0.0.1:18770/ui`）进入控制面板：查看状态、确认编辑器自检、检查更新。右键托盘图标可查看端口与活跃游戏数、检查更新、重启或退出服务。像素风格经 `/ui?style=pixel` 直达，反馈页经 `/ui#feedback` 直达。

| 现代深色（默认跟随系统） | 像素模式（`/ui?style=pixel`） |
| :---: | :---: |
| <img src="assets/previews/ui-modern-dark.png" alt="Y3-MCP 控制面板现代深色模式" width="100%"> | <img src="assets/previews/ui-pixel-light.png" alt="Y3-MCP 控制面板像素模式" width="100%"> |

<a id="quick-start"></a>

## 快速上手

1. **安装**：从[发布页](https://github.com/BAIMOoo/y3-mcp-releases/releases/latest)下载最新版 `y3-mcp-setup-<version>-win64.exe` 并双击安装。仅支持 Windows x64（Windows 10 22H2 / Windows 11 及以上）、本机单人开发；免管理员权限，装至 `%LOCALAPPDATA%\y3-mcp` 并将 `%LOCALAPPDATA%\y3-mcp\bin` 登记到用户 `PATH`，覆盖同一版本或升级到新版时直接双击安装器，保留已有配置与接入设置。**新开终端**执行 `y3-mcp --version --json` 验证。
2. **接入 AI 助手**：运行 `y3-mcp setup`，自动检测并配置本机已安装的 Claude Code、Codex、Antigravity；也可显式指定目标（逗号分隔）。完成后**重启对应的 AI 助手客户端**生效。

   ```powershell
   y3-mcp setup
   y3-mcp setup --targets claude,codex,antigravity
   ```

3. **确认编辑器**：双击托盘图标打开控制面板，确认 Y3 编辑器自检通过。绿色解压版或装有多个版本、自动探测不对时，在 `http://127.0.0.1:18770/ui` 填写 `Editor.exe` 的完整路径并保存（详见下方「进阶配置」）。

> [!TIP]
> 安装器为未签名程序，首次运行被 Windows SmartScreen 拦截时，点「更多信息」→「仍要运行」即可。安装向导中的「开机自动启动」默认未勾选，也可在控制面板中设置。

<a id="update"></a>

## 日常更新

```powershell
y3-mcp update --check   # 仅检查是否有新版本（不下载、不改动任何文件）
y3-mcp update           # 下载新版本并完成替换
```

从 v0.7.4 起，`y3-mcp update` 和安装器在标准安装升级成功后，会尝试为已登记且仍启用的 AI 助手自动刷新受管 Skill，不切换 MCP / CLI 模式，也不覆盖自建 Skill。更新会停止当前后台服务；也可下载新版安装器双击覆盖安装。托盘提示有新版本时不会静默安装。

**从旧版首次升级？** 打开新版控制面板 `/ui`，看到缺失或版本落后的提示时点「一键修复」，或执行 `y3-mcp setup --refresh-skills`，然后**重启 AI 助手客户端**。Skill 刷新告警不表示程序升级失败。

<a id="feedback"></a>

### 问题反馈

在托盘菜单里选「问题反馈」，或打开 `/ui#feedback`。提交前可先预览脱敏后的标题和正文；匿名反馈无需 GitHub 账号，提交后可在同一页面按单号查看状态和回复。

> [!WARNING]
> 核心边界：
> - 仅限 Windows x64、本机回环 `127.0.0.1:18770`，不支持局域网或跨机远程调用，也不支持其他操作系统。
> - 游戏默认在隐藏桌面启动、不会抢占焦点，进程声音默认自动静音（不影响系统主音量）；需要肉眼查看窗口调试时显式开启可见模式（工具参数 `visible: true`，命令行 `--visible`），可见模式默认不静音。
> - 离线修改物编/配置后，必须用 `generate_gmp`（或启动时开启自动重建）重新生成 `.gmp` 才能生效；无法从零离线生成初始 `.gmp`，新地图请先在 Y3 编辑器中保存一次。
> - 仅导入/更新特效包（限外放 v73/V1 工程的原生单特效 ZIP）直接写入工程根散表生效、不改 `.gmp`，活动 V2 布局在导入阶段直接拒绝；仅当改动涉及地图/物编引用时，才按上一条离线物编/配置规则重建对应 `.gmp`。
> - 批量离线编辑前请先关闭打开同一工程的 Y3 编辑器，避免并发写盘互相覆盖（离线编辑不会与编辑器自动热同步）；或编辑后重新打开工程。
> - `y3-mcp publish` / `y3-mcp publish browser` 仅限命令行在用户确认后调用，配合本机前台外放版编辑器上传测试版本及独立浏览器配置 KK 作者之家，默认不自动提审上架，且不影响常驻服务与游戏自动化的后台零抢焦隔离边界。
> - 超大型工程首次扫描与索引较慢，建议按下方忽略清单保持工程目录精简。

<a id="advanced"></a>

## 进阶配置与注意事项

<details>
<summary><strong>其他 MCP 客户端（Cursor / Windsurf 等）</strong></summary>

打开控制面板「AI 工具接入」，在 Cursor / Windsurf 卡片点「Prompt 复制」，将接入说明直接粘贴给客户端 Agent。也可点「复制 MCP 配置」或「复制只读命令」手动接入。控制面板不会自动修改这些客户端的设置。

在客户端的 MCP 配置中加入以下 Stdio 配置（可直接使用 `%LOCALAPPDATA%` 写法；若客户端不支持该占位符，请换成实际绝对路径）：

```json
{
  "mcpServers": {
    "y3-mcp": {
      "command": "%LOCALAPPDATA%\\y3-mcp\\bin\\y3-mcp.exe",
      "args": ["mcp"]
    }
  }
}
```

发布和反馈是 CLI 能力，不是 MCP 工具。即使客户端不支持安装 Skill，也能直接在终端读取和程序同版本的规则（仅输出文本，不写入文件；可加 `--json`）：

```powershell
y3-mcp skills show publish
y3-mcp skills show publish --ref 01   # 分册 01 至 07
y3-mcp skills show feedback
```

也可以使用 Streamable HTTP 方式（服务运行期间可用）：`http://127.0.0.1:18770/mcp`。

</details>

<details>
<summary><strong>KK 发布预检与新建作品对账</strong></summary>

发布前运行 `y3-mcp publish status --project <dir>` 做独立预检。它会检查编辑器连接与版本、是否仅有一个实例且打开了目标工程、KK 登录与账号关联、编辑器空闲状态、未保存编辑、存档槽及所有关卡的 `.gmp` 是否最新。编辑器离线或探测超时也算未通过。若 `data.preflightReady` 为 `false`，按 `data.blockingIssues` 逐项处理。

扫码登录窗口和编辑器原生弹窗需人工操作。`profileInitialized` 仅表示本地浏览器配置文件存在，不代表 KK 登录仍有效。

**新建作品（`--target new`）不要直接重传。** 上传中断、未取得数字地图 ID 或收尾失败（`UPLOAD_FINALIZATION_FAILED`）后，当前发布档案会阻止再次上传。请先到 KK 作者之家对账，使用命名档案时保留原 `--profile`：

- 已创建作品：用 `y3-mcp publish init --project <dir> --target update --map-id <ID>` 补录数字 ID，后续按更新处理。
- 仅在确认未创建作品后，才用 `y3-mcp publish init --project <dir> --clear-reconciliation-block` 解除阻断。

</details>

<details>
<summary><strong>环境变量：编辑器路径与国内镜像更新</strong></summary>

自动探测通常能找到已安装的 Y3 编辑器。绿色解压版、装有多个版本或探测结果不对时，除在 `/ui` 页面填写 `Editor.exe` 完整路径并保存（保存后重启 AI 助手客户端或后台服务生效）外，也可设置环境变量 `Y3_MCP_EDITOR_PATH`：

```powershell
[Environment]::SetEnvironmentVariable('Y3_MCP_EDITOR_PATH', 'C:\Y3\games\2.0\game\Editor.exe', 'User')
```

或在系统「环境变量」设置中添加，然后重启终端与 AI 助手客户端。

如访问下载源受限，可设置环境变量 `Y3_MCP_UPDATE_MANIFEST_URL` 指向可用的国内镜像清单（`latest.json`）地址，再运行 `y3-mcp update`。

</details>

<details>
<summary><strong>SVN / Git 建议忽略清单与 y3-lualib 镜像</strong></summary>

y3-mcp 不会自动修改你的 SVN 忽略列表或 Git 配置。请按需把以下 10 类本地运行产物加入 `svn:ignore`（或 Git 的 `.gitignore` / 全局忽略），避免误提交：

1. `maps/*/script/log/helper_port.lua`
2. `**/log/helper_port.lua`
3. `.log/`（含默认截图目录）
4. `archive/archive_storage.json`
5. `code.zip`
6. `*.gmp.bak`
7. `*.gmp.bak.*`
8. `.deleted_object_backup/`
9. `.y3-mcp-assets.y3lock`、`.y3lualib-write.y3lock`
10. `.y3lualib-backup/`

- 纯 SVN 工程无需安装 Git 即可正常使用 y3-mcp 的离线与实机功能；Git 仅在通过 y3-lualib 安装/同步（`manage_lualib` 的 `init`/`sync`）时才需要。
- 国内网络访问 GitHub 受限时，初始化 y3-lualib 时优先使用 Gitee 镜像：在 AI 助手中调用 `manage_lualib` 时指定镜像为 `gitee`（界面会以 `manage_lualib --action init --mirror gitee` 的形式呈现），或直接通过 Y3 编辑器自带的方式初始化。

</details>

<details>
<summary><strong>完整卸载</strong></summary>

1. 打开 Windows「设置 → 应用 → 已安装的应用」（或控制面板「程序和功能」），找到 **y3-mcp**，点击卸载并确认。卸载器会自动停止后台服务，移除 Claude Code / Codex / Antigravity 的接入配置，并将安装时登记的 `PATH` 段移除。
2. （可选）如需清理全部本地数据，手动删除 `%LOCALAPPDATA%\y3-mcp` 目录（其中包含配置、日志与缓存，删除后不可恢复）。如保留该目录，配置与缓存不会被卸载器删除，重新安装后可继续使用。

</details>

---

下载与更新统一从发布页获取：<https://github.com/BAIMOoo/y3-mcp-releases>
