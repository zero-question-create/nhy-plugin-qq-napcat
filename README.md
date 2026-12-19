# QQ（NapCat）

NapCat 反向 WebSocket 接入；QQ 昵称在连接后自动获取；群名称在连接后通过 `get_group_list` / `get_group_info` 自动解析并缓存（也可在 `config/qq_manifest.json` 的 `group_names` 中手动指定或覆盖）。

## 安装

在 NHY 控制面板「插件社区」中检索 `nhy-plugin` topic，或使用「导入本地插件」安装 Release ZIP。

仓库：https://github.com/zero-question-create/nhy-plugin-qq-napcat

## 说明

插件由 NHY 宿主提供 `plugins.base`、`core` 与 `panel_runtime` API；安装到 `plugins/<id>` 后由 NHY 自动发现。
