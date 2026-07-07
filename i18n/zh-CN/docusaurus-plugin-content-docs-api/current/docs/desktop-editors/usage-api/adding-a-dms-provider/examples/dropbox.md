---
sidebar_position: 8
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Dropbox 集成

[Dropbox](https://www.dropbox.com/) 是一个托管式文件存储与共享服务。在 ONLYOFFICE Desktop Editors 中，内置的 Dropbox 提供程序使用固定的 ONLYOFFICE 桥接入口页，因此用户可以直接在应用中登录 Dropbox，并在本地编辑器中打开受支持的文件。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 一个 Dropbox 账户。
- 桌面应用能够访问 `dropbox.onlyoffice.com` 以及 Dropbox 登录页面。
- 你这边无需自托管提供程序插件，也无需单独部署 ONLYOFFICE Docs。

## 将 ONLYOFFICE Desktop Editors 连接到 Dropbox

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **Dropbox**。
3. Desktop Editors 会自动打开 Dropbox 连接流程；该提供程序不需要手动输入服务器 URL。
4. 登录 Dropbox，并在出现提示时授权访问。
5. 云连接注册完成后，在嵌入式浏览器中浏览文件并打开受支持的文档。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\dropbox\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/dropbox/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/dropbox/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "dropbox",
    "name": "Dropbox",
    "entryPage": "https://dropbox.onlyoffice.com/app",
    "extraLogout": "https://www.dropbox.com",
    "editorPage": "regex:\/(convert|editor)",
    "order": 1,
    "icons": {
        "themeLight":{
            "connectionsList": "./assets/listicon.svg",
            "buttonLogo": "./assets/buttonlogo.svg"
        },
        "themeDark": {
            "connectionsList": "./assets/listicon_dark.svg",
            "buttonLogo": "./assets/buttonlogo_dark.svg"
        }
    }
}
```

| Parameter | Value | Description |
|---|---|---|
| `entryPage` | `https://dropbox.onlyoffice.com/app` | 用于启动 Dropbox 连接流程的固定 ONLYOFFICE 桥接页面。 |
| `extraLogout` | `https://www.dropbox.com` | 断开云连接时使用的登出目标。 |
| `editorPage` | `regex:/(convert|editor)` | 检测应在本地编辑器中打开的 Dropbox 桥接路由。 |
| `order` | `1` | 定义该提供程序在连接对话框中的显示顺序。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. 由于 Dropbox 使用 `entryPage` 配置，Desktop Editors 会跳过服务器可用性检测，直接打开 `https://dropbox.onlyoffice.com/app`。
2. 用户会在嵌入式浏览器中完成 Dropbox 登录和授权流程。
3. 认证成功后，桥接页面可以通过 `portal:login` 注册该云连接。
4. 当用户打开文件，且桥接页跳转到匹配 `/convert` 或 `/editor` 的路由时，Desktop Editors 会将该页面解释为本地文档入口，并在本地打开文件。
5. 保存和文件同步会继续通过 Dropbox 侧的桥接工作流进行处理。当需要刷新文件列表时，页面可以调用 `window.DesktopUpdateFile()`。
6. 断开连接时，Desktop Editors 会移除该云连接，并将 `https://www.dropbox.com` 用作附加登出目标。

## 实现 Desktop Editors 支持

对于 Dropbox 这种 SaaS 风格的提供程序，请在桥接页或 OAuth 完成页中调用 `portal:login`，并确保返回的编辑器 URL 保持在当前发版正则允许的范围内。

如果你要实现或定制这个提供程序，请把 Desktop Editors 的钩子加到用户认证后可访问的页面中。

可以通过以下三种方式识别 Desktop Editors 环境：

- 请求 URL 中会附加 `?desktop=true`。
- `navigator.userAgent` 包含 `AscDesktopEditor {version}`。
- JavaScript 中存在 `window.AscDesktopEditor` 对象。

推荐的检测模式如下：

```ts
if (window.AscDesktopEditor) {
  window.AscDesktopEditor.execCommand("portal:login", JSON.stringify({
    displayName: "John Smith",
    email: "john@example.com",
    domain: "https://example.com",
    provider: "dropbox",
    uiTheme: "theme-dark",
    userId: "78e1e841",
  }));
}
```

| 集成点 | 调用时机 | 作用 |
|---|---|---|
| `portal:login` | 用户认证后可访问的每个页面 | 在 Desktop Editors 中注册云连接 |
| `open:document` | 用户从 Web 界面打开文件时 | 在本地桌面编辑器中打开文件 |
| `window.DesktopUpdateFile()` | 提供程序将更新后的文件保存回存储后 | 刷新 Desktop Editors 中的文件列表 |
| `portal:logout` | 断开连接或会话结束时 | 移除云连接并清理该域的 Cookie |
| `portal:uitheme` | 门户主题发生变化时 | 同步 Desktop Editors 标签页主题 |

有关各个命令的详细说明，请参阅 [execCommand method](../execcommand.md)。

## 故障排查

### Dropbox 登录流程无法完成

检查嵌入式浏览器能否访问 `dropbox.onlyoffice.com` 以及 Dropbox 认证页面。

### 文档仍在浏览器中打开，而不是在 Desktop Editors 中打开

确认桥接路由仍匹配 `/convert` 或 `/editor`，或者显式调用 `open:document`。

### 断开连接后没有完全退出登录

该提供程序使用 `https://www.dropbox.com` 作为 `extraLogout`。如果 Dropbox Web 会话仍然有效，请在嵌入式页面中手动退出，或清理 Cookie。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


