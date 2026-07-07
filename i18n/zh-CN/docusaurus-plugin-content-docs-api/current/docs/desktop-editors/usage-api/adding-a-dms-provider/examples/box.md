---
sidebar_position: 9
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Box 集成

[Box](https://www.box.com/) 是一个面向企业文件与协作的云内容管理平台。ONLYOFFICE Desktop Editors 中内置的 Box 提供程序使用固定的 ONLYOFFICE 桥接入口页，并在本地编辑器中打开匹配的 Box office 路由。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 一个 Box 账户。
- 桌面应用能够访问 `box.onlyoffice.com` 以及 Box 登录页面。
- 你这边无需自托管提供程序插件，也无需单独部署 ONLYOFFICE Docs。

## 将 ONLYOFFICE Desktop Editors 连接到 Box

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **Box**。
3. Desktop Editors 会自动打开 Box 桥接页面；该提供程序不需要手动输入服务器 URL。
4. 登录 Box，并在出现提示时授予所需权限。
5. 在嵌入式浏览器中浏览到受支持的文件并打开它。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\box\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/box/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/box/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "box",
    "name": "Box",
    "entryPage": "https://box.onlyoffice.com/app",
    "extraLogout": "https://box.com",
    "editorPage": "regex:execute.*onlyoffice_personal",
    "order": 0,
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
| `entryPage` | `https://box.onlyoffice.com/app` | 用于启动 Box 连接流程的固定 ONLYOFFICE 桥接页面。 |
| `extraLogout` | `https://box.com` | 断开云连接时使用的登出目标。 |
| `editorPage` | `regex:execute.*onlyoffice_personal` | 检测应由本地编辑器处理的 Box 桥接路由。 |
| `order` | `0` | 在当前 Desktop Editors 构建中，Box 位于提供程序列表顶部。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. 由于 Box 使用 `entryPage` 配置，Desktop Editors 会跳过 `check.url` 请求，直接打开 `https://box.onlyoffice.com/app`。
2. 用户会在嵌入式浏览器中完成 Box 登录和授权流程。
3. 认证成功后，桥接页面可以调用 `portal:login`，并在 Desktop Editors 中注册该云连接。
4. 当用户打开文件，且最终路由匹配 `execute.*onlyoffice_personal` 时，Desktop Editors 会将其视为文档编辑器入口，并在本地打开该文件。
5. 保存和同步会继续通过 Box 侧的桥接工作流处理。当需要刷新嵌入式浏览器中的文件列表时，页面可以调用 `window.DesktopUpdateFile()`。
6. 断开连接时，Desktop Editors 会移除该云连接，并可以打开配置中的登出目标 `https://box.com`。

## 实现 Desktop Editors 支持

对于 Box 这种 SaaS 流程，请将 OAuth 完成页保留在嵌入式浏览器中，并在重定向到文档桥接页之前先注册该云连接。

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
    provider: "box",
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

### Box 登录流程失败或循环跳转

检查嵌入式浏览器能否访问 `box.onlyoffice.com` 以及 Box 认证页面。

### 文件不会切换到本地编辑器

确认最终桥接 URL 仍匹配 `execute.*onlyoffice_personal`，或者显式调用 `open:document`。

### 断开连接后 Box Web 会话没有结束

该提供程序使用 `https://box.com` 作为 `extraLogout`。如果会话仍然有效，请在嵌入式页面中手动退出，或清理 Cookie。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


