# cloudy-plugin-bodian

Cloudy 1.5.5 上游兼容 **波点音乐** 音源插件（`bodian`）。

## 功能

- 歌曲搜索（支持关键词分页）
- 音频流获取（支持标准 `128k` / 极高 `320k` / 无损 `FLAC` 及自动降级）
- LRC 歌词获取
- 登录支持：
  - 网页扫码登录（**请使用酷我账号登录或手机号快捷登录**）
  - 手动配置波点音乐 `Cookie`
  - **查看当前登录状态（单击右侧开关获取登录状态）**：弹窗显示当前登录账号、`UID` / `Cookie` 状态及最近一次登录结果（开关会自动回弹）

## 安装

1. 从 [Releases](https://github.com/yanshuoqi/cloudy-plugin-bodian/releases) 下载 `cloudy-plugin-bodian.zip`；
2. 在 Cloudy 的「插件」页面从本地 zip 或 GitHub 仓库 `yanshuoqi/cloudy-plugin-bodian` 安装并启用。

## 权限说明

- `permissions.network`：仅访问波点 / 酷我音乐相关接口域名（`bd-api.kuwo.cn`、`mlyric.kuwo.cn`、`www.kuwo.cn`、`*.kuwo.cn`）。
- `cloudy.services`：`secrets`（隔离保存登录凭据）。

## 许可

[MIT License](LICENSE)
