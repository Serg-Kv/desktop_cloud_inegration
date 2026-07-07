---
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Nextcloud 集成

[Nextcloud](https://nextcloud.com/) 是一个开源文件托管平台，可在自有基础设施中存储、共享和协作文档。通过 ONLYOFFICE 应用将 ONLYOFFICE Desktop Editors 连接到 Nextcloud 实例后，用户可以直接在本地桌面应用中打开并编辑存储在 Nextcloud 中的文档。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 正在运行的 Nextcloud 实例。
- 已在 Nextcloud 中安装并配置 [ONLYOFFICE 应用](https://apps.nextcloud.com/apps/onlyoffice)。
- 已部署 ONLYOFFICE Docs，并且 Nextcloud 服务器和用户机器都可以访问它。

## 步骤 1：准备 Nextcloud

1. 以管理员身份登录 Nextcloud 实例。
2. 打开应用目录并安装 **ONLYOFFICE** 应用。
3. 如果部署需要，请在 Nextcloud 的 ONLYOFFICE 应用设置页中配置 ONLYOFFICE Docs URL 和 JWT 设置。

## 步骤 2：将 ONLYOFFICE Desktop Editors 连接到 Nextcloud

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **Nextcloud**。
3. 在 **Cloud office URL** 字段中输入 Nextcloud 服务器地址。
4. 点击 **Connect now**。
5. 在嵌入式浏览器中的 Nextcloud 登录页完成登录。
6. 认证完成后，会打开 Nextcloud 文件区域，并且该连接会显示在 **Clouds** 下。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\nextcloud\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/nextcloud/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/nextcloud/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "nextcloud",
    "name": "Nextcloud",
    "check": {
        "url": "status.php"
    },
    "editorPage" : "/apps/onlyoffice/",
    "cryptoSupport" : "true",
    "order": 2,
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
| `check.url` | `status.php` | 在 Desktop Editors 保存连接前，检查目标服务器是否是可访问的 Nextcloud 实例。 |
| `editorPage` | `/apps/onlyoffice/` | 标记 ONLYOFFICE 应用路由，使 Desktop Editors 将其拦截为文档页面。 |
| `cryptoSupport` | `"true"` | 为该提供程序启用端到端加密支持。 |
| `order` | `2` | 定义该提供程序在 **Connect to cloud** 对话框中的显示顺序。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. Desktop Editors 会向 `{server_url}/status.php` 发送 `GET` 请求。若返回 `200 OK` 的 JSON 响应，则说明该服务器符合内置 Nextcloud 提供程序的识别条件。
2. 应用随后会在嵌入式 Chromium 浏览器中打开该服务器 URL。由于配置中没有定义 `startPage`，因此会使用 Nextcloud 的默认登录流程。
3. 用户登录后，Nextcloud 的 ONLYOFFICE 应用可以检测 `window.AscDesktopEditor` 或 Desktop Editors 用户代理，并通过 `portal:login` 注册该云连接。
4. 当用户通过 ONLYOFFICE 应用打开文件，且路由包含 `/apps/onlyoffice/` 时，Desktop Editors 会拦截该导航，或处理显式的 `open:document` 调用，然后在本地启动文档。
5. 实际的编辑会话由 Nextcloud ONLYOFFICE 应用中配置的 ONLYOFFICE Docs 服务器加载。保存回调会返回到 Nextcloud，由 Nextcloud 存储更新后的文件，并可调用 `window.DesktopUpdateFile()` 刷新浏览器面板。
6. 当用户断开云连接时，门户应调用 `portal:logout`，这样连接会被移除，对应会话 Cookie 也会被清理。

## 实现 Desktop Editors 支持

请在 Nextcloud ONLYOFFICE 应用提供的页面中实现 Desktop Editors 的钩子，而不仅仅是在根登录页中实现。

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
    provider: "nextcloud",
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

### Nextcloud URL 无法通过校验

检查实例根目录下的 `status.php` 是否可访问，并确认它没有被反向代理或重定向规则拦截。

### 云连接成功，但文档仍在浏览器中打开

确认已安装 ONLYOFFICE 应用，并且其编辑器页面使用 `/apps/onlyoffice/` 路由，或显式调用 `open:document`。

### 协作或保存失败

确保 ONLYOFFICE Docs 对 Nextcloud 和终端用户机器都可访问，并检查应用配置中的回调和 JWT 设置。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


