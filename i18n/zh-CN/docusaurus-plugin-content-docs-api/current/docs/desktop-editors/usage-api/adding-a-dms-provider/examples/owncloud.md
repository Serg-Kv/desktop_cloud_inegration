---
sidebar_position: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# ownCloud 集成

[ownCloud](https://owncloud.com/) 是一个自托管文件共享与协作平台。ONLYOFFICE Desktop Editors 中内置的 ownCloud 提供程序允许用户登录 ownCloud 实例，并在本地桌面编辑器中打开由 ONLYOFFICE 应用提供的文件。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 正在运行的 ownCloud 实例。
- 已在 ownCloud 中安装并启用 ONLYOFFICE 应用。
- 已部署 ONLYOFFICE Docs，并且 ownCloud 服务器和用户机器都可以访问它。

## 步骤 1：准备 ownCloud

1. 打开 ownCloud Marketplace，或在服务器上手动安装 ONLYOFFICE 应用。
2. 在 ownCloud 管理设置中启用该应用。
3. 在 ownCloud 的 ONLYOFFICE 设置中配置 ONLYOFFICE Docs 地址和 JWT 设置。

## 步骤 2：将 ONLYOFFICE Desktop Editors 连接到 ownCloud

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **ownCloud**。
3. 输入 ownCloud 服务器 URL。
4. 点击 **Connect now**，并在嵌入式浏览器中完成登录。
5. 登录成功后，ownCloud 文件区域会显示在 **Clouds** 下。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\owncloud\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/owncloud/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/owncloud/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "owncloud",
    "name": "ownCloud",
    "check": {
        "url": "status.php"
    },
    "editorPage": "/apps/onlyoffice/",
    "startPage": "/",
    "cryptoSupport": "true",
    "order": 3,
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
| `check.url` | `status.php` | 确认输入的服务器可访问，并且符合 ownCloud 风格的状态端点。 |
| `editorPage` | `/apps/onlyoffice/` | 标识 ONLYOFFICE 应用路由，使 Desktop Editors 将其视为文档编辑器页面。 |
| `startPage` | `/` | 在接受服务器 URL 后打开 ownCloud 门户的根页面。 |
| `cryptoSupport` | `"true"` | 为该提供程序启用端到端加密支持。 |
| `order` | `3` | 定义该提供程序在连接对话框中的显示顺序。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. Desktop Editors 会通过向 `{server_url}/status.php` 发送 `GET` 请求来验证该门户。
2. 如果响应成功，由于该提供程序定义了 `startPage: "/"`，嵌入式浏览器会打开 ownCloud 的根页面。
3. 认证完成后，ownCloud 的 ONLYOFFICE 应用可以通过 `portal:login` 注册该云连接。
4. 当用户通过 ONLYOFFICE 应用打开文件，且路由包含 `/apps/onlyoffice/` 时，Desktop Editors 会拦截该编辑器路由，或处理 `open:document`，然后启动本地编辑器。
5. 在 ownCloud 中配置的 ONLYOFFICE Docs 实例负责提供编辑会话，而保存回调和版本更新则由 ownCloud 处理。Web 应用可以在文件状态变化时调用 `window.DesktopUpdateFile()`。
6. 断开连接时，ownCloud 应调用 `portal:logout`，以便从 Desktop Editors 中移除该连接。

## 实现 Desktop Editors 支持

请在 ownCloud 的 ONLYOFFICE 应用页面中实现 Desktop Editors 钩子，以便在认证之后完成连接注册和文档接管。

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
    provider: "owncloud",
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

### ownCloud 服务器 URL 无法通过校验

确认 `status.php` 可访问并返回 HTTP 200。有些代理规则会把请求重定向到登录页，从而导致提供程序校验失败。

### 文档在浏览器中打开，而不是在 Desktop Editors 中打开

确认 ONLYOFFICE 应用已启用，并且文件打开路由使用 `/apps/onlyoffice/`，或显式调用 `open:document`。

### 无法将文件保存回 ownCloud

检查 ONLYOFFICE Docs 地址、回调可达性以及 ownCloud 管理页面中的 JWT 设置。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


