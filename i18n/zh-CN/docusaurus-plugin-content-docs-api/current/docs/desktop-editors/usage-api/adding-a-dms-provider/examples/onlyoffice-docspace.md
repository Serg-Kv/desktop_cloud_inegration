---
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# ONLYOFFICE DocSpace 集成

[ONLYOFFICE DocSpace](https://www.onlyoffice.com/docspace.aspx) 是 ONLYOFFICE 的协作平台，用于房间、文件和文档工作流管理。在当前 Desktop Editors 9.4.0 构建中，内置的 `onlyoffice` 提供程序会连接到 ONLYOFFICE 门户，在嵌入式浏览器中打开 Files 模块，并将匹配的文档页面交给本地编辑器。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 可访问的 ONLYOFFICE 门户 URL，并且启用了 Files 模块。
- 能够登录门户并打开文件的用户账户。
- 如果使用本地部署，请确保桌面应用能够访问 HTTPS 和门户 API。

## 将 ONLYOFFICE Desktop Editors 连接到 ONLYOFFICE DocSpace

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**。
3. 在提供程序列表中选择 **ONLYOFFICE**。
4. 输入门户 URL，然后点击 **Connect now**。
5. 在嵌入式浏览器中登录你的 ONLYOFFICE 账户。
6. 认证完成后，会打开门户的 Files 区域，并且该连接会显示在 **Clouds** 下。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\onlyoffice\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/onlyoffice/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/onlyoffice/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "onlyoffice",
    "name" : "ONLYOFFICE",
    "check" : {
        "url":"/api/2.0/capabilities"
    },
    "editorPage" : "regex:(\/products\/files\/doceditor.aspx)|(\/doceditor)",
    "startPage": "/Products/Files/",
    "cryptoSupport" : "true",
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
| `check.url` | `/api/2.0/capabilities` | 检查输入的 ONLYOFFICE 门户是否可访问，并且是否公开 capabilities API。 |
| `startPage` | `/Products/Files/` | 在解析基础门户 URL 后，立即打开 Files 模块。 |
| `editorPage` | `regex:(\/products\/files\/doceditor.aspx)|(\/doceditor)` | 标记 ONLYOFFICE 编辑器路由，使 Desktop Editors 将其视为本地文档页面。 |
| `cryptoSupport` | `"true"` | 为该提供程序启用端到端加密支持。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. 当用户添加门户时，Desktop Editors 会向 `{portal_url}/api/2.0/capabilities` 发送 `GET` 请求。若返回 `200 OK` 的 JSON 响应，则说明该门户符合内置 ONLYOFFICE 提供程序的识别条件。
2. 随后，Desktop Editors 会在嵌入式浏览器中打开 `{portal_url}/Products/Files/`，这正是当前提供程序配置中的 `startPage`。
3. 用户登录后，门户中的页面会检测 `window.AscDesktopEditor` 或 `AscDesktopEditor {version}` 用户代理，并通过 `portal:login` 注册该云连接。
4. 当用户打开文件且 Web 路由匹配 `products/files/doceditor.aspx` 或 `/doceditor` 时，Desktop Editors 会将其识别为编辑器页面，并在本地编辑器中打开文档。
5. 后续的本地编辑、协作和保存会继续通过该编辑器路由背后的 ONLYOFFICE 门户服务完成。如果门户需要刷新嵌入式浏览器中的文件状态，可以调用 `window.DesktopUpdateFile()`。
6. 断开连接时，门户应调用 `portal:logout`，这样 Desktop Editors 会移除该连接并清理对应域名的 Cookie。

## 实现 Desktop Editors 支持

内置提供程序名称是 `onlyoffice`，因此任何与 Desktop Editors 集成的自定义门户页面，在调用 `execCommand` 时都必须使用这个 provider id。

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
    provider: "onlyoffice",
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

### 输入 URL 后门户无法识别

检查 `/api/2.0/capabilities` 是否可从桌面应用访问，并返回 HTTP 200 的 JSON。反向代理和 SSO 网关经常会拦截或改写该端点。

### 连接已添加，但文档仍在浏览器中打开

确认门户最终会跳转到匹配 `products/files/doceditor.aspx` 或 `/doceditor` 的路由，或者显式调用 `open:document`。

### 保存后文件列表没有刷新

当门户完成文件状态更新后，请调用 `window.DesktopUpdateFile()`，以便嵌入式浏览器刷新文件视图。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


