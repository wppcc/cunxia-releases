# 存匣（CunXia）发布页

> 存匣（CunXia）· 100% 离线本地加密跨银行存单管理应用。

本仓库仅用于分发正式构建的安装包，不包含源代码。

## 下载地址

请前往 [Releases](https://github.com/wppcc/cunxia-releases/releases/latest) 页面下载最新版本：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Android | `cunxia-<version>-arm64-v8a.apk` | 仅支持 `arm64-v8a` 架构，下载后直接安装 |
| iOS | `cunxia-<version>-unsigned.ipa` | 未签名 IPA，需使用 AltStore / SideStore / Sideloadly 等工具自签安装 |
| 校验文件 | `*.sha256` | 用于核对安装包完整性 |

## 校验安装包完整性

```bash
# macOS
shasum -a 256 -c cunxia-<version>-arm64-v8a.apk.sha256

# Linux
sha256sum -c cunxia-<version>-arm64-v8a.apk.sha256
```

## 注意事项

- 存匣采用离线本地加密存储，卸载或更换设备前请务必在应用内导出 `.cunxia` 加密备份。
- 如遇问题或反馈建议，可在本仓库提交 [Issue](https://github.com/wppcc/cunxia-releases/issues)。
