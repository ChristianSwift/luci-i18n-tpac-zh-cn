# luci-i18n-tpac-zh-cn

[![GitHub Actions](https://github.com/ChristianSwift/luci-i18n-tpac-zh-cn/actions/workflows/ci.yml/badge.svg)](https://github.com/ChristianSwift/luci-i18n-tpac-zh-cn/actions/workflows/ci.yml) · [下载发布版](https://github.com/ChristianSwift/luci-i18n-tpac-zh-cn/releases)

[TPAC](https://github.com/ChristianSwift/luci-app-tpac) 的独立简体中文语言包。适配 OpenWrt 24.10.8，支持无线高级设置、企业认证、限速、自动绑定所有 AP、双频合一、分频编辑和按 DHCP 客户端标签下发控制器发现参数，支持按 SSID 和 AP 前面板网口绑定 VLAN，覆盖概览、无线配置、接入点、客户端和设置。保留 TPAC、AP、IP、ISAPI、MAC、SSID 等缩写。

0.4 开发版覆盖 AP 分组、无线调优、户型规划、指示灯计划、客户端诊断和日志中的任务记录。请优先使用同一次主仓构建中的中文包。

0.3.0-1 新增双频射频设置、AP 运行回报、SSID 缺失排查、限时回退和单 AP 模板的简体中文翻译。请与同版 `luci-app-tpac` 一起升级。

0.2.1-1 新增私有无线局域网地址提示，支持一键固定、更新和取消固定 IP，更新客户端识别、历史、AP 能力档案和设备分布界面。识别引擎由独立的 `tpac-device-identification` 软件包提供。

## 构建

需要 Python 3 和 LuCI 的 po2lmo。可将 OpenWrt SDK 的 staging_dir/host/bin 添加到 PATH，或通过 PO2LMO 指定工具路径。

```sh
python3 build.py
```

## 安装

先安装对应版本的 `luci-app-tpac` 和 `luci-i18n-base-zh-cn`。语言包可单独安装，识别扩展为可选项。将本语言包仓库生成的 IPK 和 `SHA256SUMS` 放到路由器的 `/tmp` 目录后执行以下命令。

```sh
cd /tmp
sha256sum -c SHA256SUMS && opkg install ./luci-i18n-tpac-zh-cn_0.3.0-1_all.ipk
rm -f /tmp/luci-indexcache*
/etc/init.d/uhttpd reload
```

在 LuCI 选择简体中文并强制刷新浏览器。卸载时执行 `opkg remove luci-i18n-tpac-zh-cn`，再刷新缓存。

## 维护

编辑 po/zh_Hans/tpac.po 时保留 %s 等占位符及其顺序。LuCI 共用翻译目录，通用词条应与基础语言包保持一致。状态、事件和控制器错误由插件的 tpac_i18n.js 统一翻译。新增动态提示需同时维护消息模板和 PO 词条。

## 许可证

GPL-3.0-only，见 [LICENSE](LICENSE)。

## 自动构建与发布

运行 `sh ci/build.sh` 使用仓库内固定版本的 LuCI 编译工具源码，依赖 Python 3、C 编译器和 gettext。输出在 `artifacts/`。GitHub Actions 与 GitLab CI 在分支推送和合并请求中调用同一脚本。推送版本标签（例如 `v0.1.0-beta.1`）后发布 IPK 和 SHA256SUMS。带连字符的标签为预发布版本。
