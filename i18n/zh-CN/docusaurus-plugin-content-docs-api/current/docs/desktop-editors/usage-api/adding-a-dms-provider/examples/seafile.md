---
sidebar_position: 7
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Seafile 集成

[Seafile](https://www.seafile.com/) 是一个文件同步与协作平台。Desktop Editors 中的内置 Seafile 提供程序会检查 Seafile 服务器 API，识别 ONLYOFFICE 兼容的文件路由，并在本地编辑器中打开受支持的 Office 文档。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 正在运行的 Seafile 实例。
- 在 Seafile 中启用了 ONLYOFFICE 集成，并支持你要打开的文档类型。
- 已部署 ONLYOFFICE Docs，并且 Seafile 和终端用户浏览器都可以访问它。
- 拥有目标资料库和文档访问权限的用户账户。

## 步骤 1：准备 Seafile

1. 启用 Seafile 端的 ONLYOFFICE 集成，并将其指向你的 ONLYOFFICE Docs 服务器。
2. 在浏览器中验证受支持的文档是否可以通过 Seafile 的 office 集成打开。
3. 确认 Seafile 生成的文档 URL 与内置提供程序配置中使用的路由模式一致。

## 步骤 2：将 ONLYOFFICE Desktop Editors 连接到 Seafile

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **Seafile**。
3. 输入 Seafile 门户 URL，然后点击 **Connect now**。
4. 在嵌入式浏览器中登录 Seafile。
5. 进入资料库并打开受支持的文档。
6. 如果路由匹配内置 Seafile 编辑器模式，Desktop Editors 会在本地打开该文件。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\seafile\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/seafile/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/seafile/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
  "provider": "seafile",
  "name": "Seafile",
  "check": {
    "url": "/api2/server-info/"
  },
  "editorPage": "regex:\/lib\/(?:[\w-]&#123;32,&#125;)\/file\/.*\.(docx|pptx|xlsx|doc|ppt|xls|odt|fodt|odp|fodp|fods)",
  "editorFrameSize": "finite",
  "cryptoSupport": "true",
  "order": 7,
  "icons": {
    "themeLight": {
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
| `check.url` | `/api2/server-info/` | 检查目标 Seafile 实例是否可访问，并且响应符合 Seafile 服务器特征。 |
| `editorPage` | 参见上方 `config.json` 示例。 | 匹配应由本地编辑器处理的 Seafile 文件路由。 |
| `editorFrameSize` | `"finite"` | 限制编辑器框架的尺寸，而不是让其扩展并填满整个窗口。 |
| `cryptoSupport` | `"true"` | 为该提供程序启用端到端加密支持。 |
| `order` | `7` | 定义该提供程序在连接对话框中的显示顺序。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. Desktop Editors 通过请求 `{server_url}/api2/server-info/` 来验证服务器。
2. 如果该端点响应成功，Seafile 门户会在嵌入式浏览器中打开，用户按正常流程登录。
3. 认证完成后，Seafile 集成页面可以调用 `portal:login` 来注册该云连接。
4. 当用户打开受支持的文件，且生成的路由匹配内置 Seafile `editorPage` 正则表达式时，Desktop Editors 会将其识别为文档页面，并在本地启动编辑器；如果 Web 应用显式调用 `open:document`，Desktop Editors 也会处理该调用。
5. 文档编辑随后由 Seafile 中配置的 ONLYOFFICE Docs 实例提供。Seafile 在保存后更新文件状态时，可以调用 `window.DesktopUpdateFile()` 来刷新嵌入式浏览器面板。
6. 断开连接时，应调用 `portal:logout`，这样 Desktop Editors 会从已连接云列表中移除 Seafile 门户。

## 实现 Desktop Editors 支持

内置 Seafile 提供程序高度依赖生成的文件 URL 模式，因此请保持 office 路由稳定，或在 Web 应用中显式调用 `open:document`。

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
    provider: "seafile",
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

### Seafile 门户无法通过校验

检查 `/api2/server-info/` 是否可从桌面应用访问，并返回 HTTP 200。

### 只有部分文档会切换到本地编辑器

将 Seafile 生成的文件 URL 与内置 `editorPage` 正则表达式进行比较。不受支持的扩展名或自定义路由会继续在浏览器中打开，除非显式调用 `open:document`。

### 保存后文件浏览器没有刷新

请确保 Seafile 集成在存储更新后的文件版本后调用 `window.DesktopUpdateFile()`。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。

