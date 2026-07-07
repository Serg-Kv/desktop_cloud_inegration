---
sidebar_position: 6
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Liferay 集成

[Liferay](https://www.liferay.com/) 是一个企业门户和数字体验平台。Desktop Editors 中内置的 Liferay 提供程序可以登录到 Liferay 门户、识别 ONLYOFFICE 文档编辑器路由，并在本地桌面编辑器中打开匹配的文件。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 正在运行的 Liferay 实例。
- 已安装并配置 [Liferay 的 ONLYOFFICE 应用](https://github.com/ONLYOFFICE/onlyoffice-liferay)。
- 已部署 ONLYOFFICE Docs，并且 Liferay 以及终端用户浏览器都可以访问它。
- 拥有所需文档访问权限的 Liferay 账户。

## 步骤 1：准备 Liferay

1. 从 Liferay Marketplace 安装 ONLYOFFICE 应用，或将编译后的应用部署到你的 Liferay 服务器。
2. 在 Liferay 系统设置中配置 ONLYOFFICE Docs URL 和 JWT 密钥。
3. 在测试 Desktop Editors 之前，请先确认浏览器中的 **Edit in ONLYOFFICE** 操作可正常使用。

## 步骤 2：将 ONLYOFFICE Desktop Editors 连接到 Liferay

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **Liferay**。
3. 输入门户 URL，然后点击 **Connect now**。
4. Desktop Editors 会在该提供程序的 `startPage` 上打开 Liferay 登录流程。
5. 登录后，导航到文档库或其他提供 ONLYOFFICE 编辑操作的页面。
6. 当文档通过 ONLYOFFICE 集成打开时，Desktop Editors 就可以在本地启动该文件。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\liferay\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/liferay/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/liferay/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "liferay",
    "name": "Liferay",
    "check": {
        "url": "/o/onlyoffice/status",
    },
    "editorPage" : "regex:[?&]p_p_id=com_onlyoffice_liferay_docs_portlet_editorportlet.*",
    "cryptoSupport" : "true",
    "order": 6,
    "icons": {
        "themeLight":{
            "connectionsList": "./assets/listicon.svg",
            "buttonLogo": "./assets/buttonlogo.svg"
        },
        "themeDark": {
            "connectionsList": "./assets/listicon_dark.svg",
            "buttonLogo": "./assets/buttonlogo_dark.svg"
        }
    },
    "startPage": "/o/onlyoffice/desktop/login"
}
```

| Parameter | Value | Description |
|---|---|---|
| `check.url` | `/o/onlyoffice/status` | 检查该 Liferay 门户是否公开 ONLYOFFICE 集成状态端点。 |
| `startPage` | `/o/onlyoffice/desktop/login` | 在接受基础门户 URL 后，打开专用于 Desktop Editors 的登录入口。 |
| `editorPage` | `regex:[?&]p_p_id=com_onlyoffice_liferay_docs_portlet_editorportlet.*` | 检测 Liferay 的 ONLYOFFICE 编辑器 portlet URL。 |
| `cryptoSupport` | `"true"` | 为该提供程序启用端到端加密支持。 |
| `order` | `6` | 定义该提供程序在连接对话框中的显示顺序。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. Desktop Editors 会向 `{server_url}/o/onlyoffice/status` 发送 `GET` 请求，以验证 Liferay 集成端点。
2. 如果检测成功，应用会打开 `{server_url}/o/onlyoffice/desktop/login`，这正是 Desktop Editors 9.4.0 中该提供程序配置的 `startPage`。
3. 用户登录后，Liferay 集成可以调用 `portal:login`，并使用 `liferay` 这个 provider id 注册该云连接。
4. 当用户进入匹配 `p_p_id=com_onlyoffice_liferay_docs_portlet_editorportlet` 模式的 ONLYOFFICE 编辑器 portlet URL 时，Desktop Editors 会将其视为文档页面，并在本地打开文件。
5. 文档会话本身由 Liferay 中配置的 ONLYOFFICE Docs 提供。若保存后的版本需要反映到嵌入式浏览器中，门户可以调用 `window.DesktopUpdateFile()`。
6. 断开连接时，Liferay 应调用 `portal:logout`，以便从 Desktop Editors 中移除该门户连接。

## 实现 Desktop Editors 支持

Liferay 使用专用的 `startPage`，因此请将 Desktop Editors 的登录页和登录后的页面保持在同一集成流程内，并在认证成功后注册该云连接。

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
    provider: "liferay",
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

### Liferay URL 无法识别

检查桌面应用能否访问 `/o/onlyoffice/status` 并获得 HTTP 200，同时确认该端点没有被门户路由规则拦截。

### 门户可以打开，但文件不会切换到本地编辑器

确认 ONLYOFFICE 编辑器 portlet URL 仍包含 `p_p_id=com_onlyoffice_liferay_docs_portlet_editorportlet`，或者应用显式调用了 `open:document`。

### 保存更改后浏览器面板没有刷新

当保存后的文档版本写回 Liferay 后，请调用 `window.DesktopUpdateFile()`。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


