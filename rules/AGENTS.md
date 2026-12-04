## UE 资产与目录链接约定（UE Asset Viewer）

- 提及 Unreal Engine 资产（`.uasset` / `.umap`，无论原文写为 `/Game/...`、`Content/...` 还是资产名）时，始终输出指向本机实际文件的可点击 Markdown 链接（例如 `[/Game/Env/MI_Wood](file:///.../Content/Env/MI_Wood.uasset)` 或 `[MI_Wood.uasset](file:///.../Content/Env/MI_Wood.uasset)`），以便点击后直接触发 UE Asset Viewer 并定位到 Content Browser。
- 当用户要求在 UE Content Browser 中打开或定位某个目录或 UE 内路径（如 `Content\...`、`Game\...`、`/Game/...`）时，可直接调用 `ue_focus_path` 工具完成跳转。
