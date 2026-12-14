# y3-mcp 安装与使用指南

<img src="assets/icons/y3-mcp-128.png" width="64" alt="y3-mcp">

y3-mcp 是面向 Y3 游戏开发的 AI 助手工具包：它通过 MCP 协议把 Y3 编辑器工程的离线改表、资源导入、界面编辑和实机启动调试能力开放给 AI 编程助手（Claude Code / Codex / Antigravity 等）使用。

- 仅支持 **Windows x64**（Windows 10 22H2 / Windows 11 及以上），仅限本机单人开发使用。
- 下载与更新统一从发布页获取：<https://github.com/BAIMOoo/y3-mcp-releases>

## 1. 一键安装

1. 打开发布页 <https://github.com/BAIMOoo/y3-mcp-releases>，下载最新版本的 `y3-mcp-setup-<version>-win64.exe`。
2. 双击运行安装器，按向导完成安装（无需管理员权限）。
   - 安装器为未签名程序，首次运行时 Windows SmartScreen 可能拦截：点击“更多信息” → “仍要运行”即可继续。
3. 安装器会把程序固定安装到 `%LOCALAPPDATA%\y3-mcp`，并登记用户 `PATH` 环境变量（`%LOCALAPPDATA%\y3-mcp\bin`）。
4. 安装完成后请**新开一个终端窗口**（或重启 AI 助手客户端），使新的 `PATH` 生效，然后在任意目录执行 `y3-mcp --version --json` 验证安装。

覆盖同一版本或升级到新版时，直接双击新版安装器即可；用户已有的配置与 AI 助手接入设置会被保留。

v0.6.0 启动服务后会在 Windows 通知区域显示 Y3-MCP 图标。双击图标可打开本机控制面板，右键可查看端口和活跃游戏数、检查更新、重启或退出服务。安装向导中的「开机自动启动」默认未勾选，也可在控制面板中设置。

在托盘菜单里选「问题反馈」，或在控制面板地址后加上 `#feedback`（`/ui#feedback`）。提交前可先预览脱敏后的标题和正文。匿名反馈无需 GitHub 账号，提交后可在同一页面按单号查看状态和回复。

## 2. 快速接入 AI 助手

安装后运行一次接入命令，按提示自动检测并配置本机已安装的 AI 助手（Claude Code、Codex、Antigravity）：

```powershell
y3-mcp setup
```

也可以显式指定目标助手（逗号分隔）：

```powershell
y3-mcp setup --targets claude,codex,antigravity
```

接入完成后重启对应的 AI 助手客户端，即可在对话中使用 y3-mcp 的工具。

### 其他 MCP 客户端（Cursor / Windsurf 等）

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

也可以使用 Streamable HTTP 方式（服务运行期间可用）：`http://127.0.0.1:18770/mcp`。

## 3. Y3 编辑器路径配置

自动探测通常能找到已安装的 Y3 编辑器。如果你使用**绿色解压版**或装过多个版本、探测结果不对，请手动指定 `Editor.exe` 的绝对路径（任选其一）：

- **方式一（推荐）**：在浏览器打开 `http://127.0.0.1:18770/ui`，在页面中填写 `Editor.exe` 的完整路径并保存。例如 `C:\Y3\games\2.0\game\Editor.exe`。保存后重新启动 AI 助手客户端（或后台服务）生效。
- **方式二**：设置环境变量 `Y3_MCP_EDITOR_PATH` 为 `Editor.exe` 的完整路径（例如在 PowerShell 中执行 `[Environment]::SetEnvironmentVariable('Y3_MCP_EDITOR_PATH', 'C:\Y3\games\2.0\game\Editor.exe', 'User')`，或在系统“环境变量”设置中添加），然后重启终端与 AI 助手客户端。

## 4. 日常更新

```powershell
y3-mcp update --check   # 仅检查是否有新版本（不下载、不改动任何文件）
y3-mcp update           # 下载新版本并完成替换
```

- 如访问下载源受限，可设置环境变量 `Y3_MCP_UPDATE_MANIFEST_URL` 指向可用的国内镜像清单（`latest.json`）地址，再运行 `y3-mcp update`。
- 也可以随时从发布页 <https://github.com/BAIMOoo/y3-mcp-releases> 下载新版安装器，双击覆盖安装完成升级。

更新会停止当前后台服务并替换程序文件；更新完成后重新启动 AI 助手客户端即可继续使用。

## 5. SVN / Git 工程注意事项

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

补充说明：

- 纯 SVN 工程无需安装 Git 即可正常使用 y3-mcp 的离线与实机功能；Git 仅在通过 y3-lualib 安装/同步（`manage_lualib` 的 `init`/`sync`）时才需要。
- 国内网络访问 GitHub 受限时，初始化 y3-lualib 时优先使用 Gitee 镜像：在 AI 助手中调用 `manage_lualib` 时指定镜像为 `gitee`（界面会以 `manage_lualib --action init --mirror gitee` 的形式呈现），或直接通过 Y3 编辑器自带的方式初始化。

## 6. 已知限制与安全边界

- **仅限 Windows x64、本机使用**：后台服务只监听本机回环地址 `127.0.0.1:18770`，不支持局域网或跨机远程调用，也不支持其他操作系统。
- **默认隐藏桌面启动游戏**：通过 y3-mcp 启动的游戏默认在隐藏桌面运行，不会抢占你的焦点窗口。需要肉眼查看窗口调试时，启动时显式开启可见模式（工具参数 `visible: true`，命令行 `--visible`）。
- **离线改表需重建 `.gmp`**：离线修改物编/配置后，必须重新生成 `.gmp`（`generate_gmp`，或启动时开启自动重建）实机才能生效；无法从零离线生成初始 `.gmp`，新地图请先在 Y3 编辑器中保存一次。
- **不要与已打开的 Y3 编辑器并发写盘**：y3-mcp 的离线编辑不会与正在打开同一工程的 Y3 编辑器自动热同步。批量离线编辑前请先关闭编辑器，或编辑后重新打开工程，避免互相覆盖写盘。
- **超大型工程提示**：工程目录过大时，首次扫描与索引会比较慢；建议遵循第 5 节忽略清单保持工程目录精简。

## 7. 完整卸载

1. 打开 Windows“设置 → 应用 → 已安装的应用”（或控制面板“程序和功能”），找到 **y3-mcp**，点击卸载并确认。
   - 卸载器会自动停止后台服务、移除 Claude Code / Codex / Antigravity 的接入配置，并将安装时登记的 `PATH` 段移除。
2. （可选）如需清理全部本地数据，手动删除 `%LOCALAPPDATA%\y3-mcp` 目录（其中包含你的配置、日志与缓存，删除后不可恢复）。如保留该目录，配置与缓存不会被卸载器删除，重新安装后可继续使用。
