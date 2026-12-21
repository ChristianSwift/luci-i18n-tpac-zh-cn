# luci-i18n-tpac-zh-cn

[TPAC](https://github.com/ChristianSwift/luci-app-tpac) 的独立简体中文语言包。适配 OpenWrt 24.10.8，支持无线高级设置、企业认证、限速、自动绑定所有 AP、双频合一、分频编辑和按 DHCP 客户端标签下发控制器发现参数，支持按 SSID 和 AP 前面板网口绑定 VLAN，覆盖概览、无线配置、接入点、客户端和设置。保留 TPAC、AP、IP、ISAPI、MAC、SSID 等缩写。

## 构建

需要 Python 3 和 LuCI 的 po2lmo。可将 OpenWrt SDK 的 staging_dir/host/bin 添加到 PATH，或通过 PO2LMO 指定工具路径。

```sh
python3 build.py
```

## 安装

先安装 luci-app-tpac 和 luci-i18n-base-zh-cn。将生成的 IPK 上传到路由器的 /tmp 后执行

```sh
opkg install /tmp/luci-i18n-tpac-zh-cn_0.1.0-14_all.ipk
rm -f /tmp/luci-indexcache*
/etc/init.d/uhttpd reload
```

在 LuCI 选择简体中文并强制刷新浏览器。卸载时执行 `opkg remove luci-i18n-tpac-zh-cn`，再刷新缓存。

## 维护

编辑 po/zh_Hans/tpac.po 时保留 %s 等占位符及其顺序。LuCI 共用翻译目录，通用词条应与基础语言包保持一致。状态、事件和控制器错误由插件的 tpac_i18n.js 统一翻译。新增动态提示需同时维护消息模板和 PO 词条。

## 许可证

GPL-3.0-only，见 [LICENSE](LICENSE)。
