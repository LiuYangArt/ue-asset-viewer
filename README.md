# UE Asset Viewer (Antigravity Plugin)

点击 **Antigravity App** 对话中的 `.uasset` / `.umap` 链接，自动在当前运行的 **Unreal Engine** 编辑器 Content Browser 中定位该资产并切到 UE 窗口（热态 ~40 ms）。同时支持 UE 文件夹与任意 UE 内路径跳转。

---

## 核心功能

- **点击 `.uasset` / `.umap` 链接自动 Focus**：通过 Antigravity MCP Apps `file` 入口接管 `.uasset`、`.umap` 文件，打开即通过 UE Python Remote Execution 定位 Content Browser 并切到前台。
- **重名资产自动消歧**：存在同名文件时自动计算文件内容 SHA-256 精确匹配；若文件 > 10 MiB 或存在完全一致的副本，则列出候选列表一键点选。
- **UE 目录与内路径跳转**：支持 `Content\...`、`Game\...`、`/Game/...`、`Plugins/<插件名>/Content/...`、UE 对象引用（如 `StaticMesh'/Game/A/B.B'`）和本地磁盘路径；自动识别资产与文件夹（文件夹调用 `EditorUtilityLibrary.sync_browser_to_folders`）。
  - 侧栏内置**快速跳转输入框**，也可从右侧栏 `+` 菜单直接打开 **UE Content Browser** 面板，或让 AI 调用 `ue_focus_path`。
- **侧栏常用快捷操作**：重新 Focus 并切到 UE、仅后台 Focus、Focus 所在目录、在 UE 中打开编辑（`.umap` 自动保护防误切关卡）、在资源管理器中显示、复制 `/Game/...` 路径。
- **零冲突、零依赖**：
  - 使用动态临时 TCP 端口通信，与 UE `unreal-mcp`（HTTP 8001）及 `remote_execution.py`（TCP 6776）完全互不干扰；
  - 仓库内置单文件构建产物（`dist/server.mjs` + `dist/viewer.html`），克隆即用，无需 `npm install` 或配置 Python 路径。

---

## 前置条件

1. **Antigravity App** `v2.34.0+`（支持 MCP Apps 自定义文件查看器）。
2. **Unreal Engine** 工程已开启 **Python Remote Execution**：
   - 方式 A（编辑器设置）：打开 **Edit → Project Settings → Plugins → Python**，勾选 **Enable Remote Execution**；
   - 方式 B（配置文件）：在项目 `Config/DefaultEngine.ini` 中加入：
     ```ini
     [/Script/PythonScriptPlugin.PythonScriptPluginSettings]
     bRemoteExecution=True
     ```

---

## 快速部署（二选一）

### 方式一：直接克隆到 Antigravity 插件目录（推荐）

后续更新只需在该目录执行 `git pull`，免重装。

- **Windows（PowerShell）**：
  ```powershell
  git clone https://github.com/LiuYangArt/agy-ue-asset-viewer.git "$env:USERPROFILE\.gemini\config\plugins\ue-asset-viewer"
  ```
- **macOS / Linux**：
  ```bash
  git clone https://github.com/LiuYangArt/agy-ue-asset-viewer.git ~/.gemini/config/plugins/ue-asset-viewer
  ```

### 方式二：使用 `agy` CLI 安装

```bash
git clone https://github.com/LiuYangArt/agy-ue-asset-viewer.git
agy plugin install ./agy-ue-asset-viewer
```

### 启用与生效

- 安装后**新开一轮对话**（或重启 Antigravity App）即可自动加载并常驻运行。
- 可在 Antigravity **Customizations → Installed → UE Asset Viewer** 查看状态、启停或重启 MCP 服务。

---

## 更新与卸载

- **更新（方式一）**：
  ```powershell
  cd "$env:USERPROFILE\.gemini\config\plugins\ue-asset-viewer"
  git pull
  ```
  然后在 **Customizations → Installed → UE Asset Viewer → MCP → Restart** 重载服务（或重启 Antigravity）。
- **卸载**：在 Customizations 页面禁用/卸载，或直接删除 `~/.gemini/config/plugins/ue-asset-viewer` 目录。

---

## 使用小贴士 & 常见问题

- **折叠侧栏更流畅**：建议用 `Ctrl+Shift+B`（macOS `Cmd+Shift+B`）折叠/展开右侧栏，不要频繁点标签上的 `X` 关闭，可避免 Antigravity 反复重建沙箱 iframe。
- **提示「未检测到运行中的 Unreal Engine 编辑器」**：
  - 确认 UE 编辑器已打开；
  - 确认项目已勾选 **Enable Remote Execution**（默认监听本地 UDP 组播 `239.0.0.1:6766`）；
  - 打开 UE 后直接点侧栏的 **重新检测 UE** 即可。
- **点击 `.uasset` 链接仍打开默认空白/乱码标签**：
  - 确认 Antigravity App 版本 ≥ `v2.34.0`；
  - 确认插件已启用且 MCP 状态为 Ready；
  - 先关闭之前已打开的同名旧标签页，再重新点击链接。

---

## 二次开发

如需修改源码并重新打包零依赖产物：

```bash
npm install
npm run build
agy plugin validate --strict .
```
