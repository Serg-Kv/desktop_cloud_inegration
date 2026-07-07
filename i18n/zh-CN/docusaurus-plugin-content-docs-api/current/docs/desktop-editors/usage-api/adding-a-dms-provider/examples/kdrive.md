---
sidebar_position: 5
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# kDrive 集成

[Infomaniak kDrive](https://www.infomaniak.com/en/kdrive) 是一个托管式文件存储与协作服务。在 ONLYOFFICE Desktop Editors 中，内置的 kDrive 提供程序使用固定的 SaaS 入口页，用户可以直接在桌面应用中登录，并在本地编辑器中打开 kDrive 的 office 页面。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 拥有 kDrive 工作区访问权限的 Infomaniak 账户。
- 桌面应用能够访问 `drive.infomaniak.com`。
- 你这边无需自托管提供程序插件，也无需单独部署 ONLYOFFICE Docs。

## 将 ONLYOFFICE Desktop Editors 连接到 Infomaniak kDrive

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **infomaniak kDrive**。
3. Desktop Editors 会自动打开 kDrive 登录流程；不需要手动输入服务器 URL。
4. 在嵌入式浏览器中登录你的 Infomaniak 账户。
5. 打开你的 kDrive 工作区并选择受支持的文档。
6. 当 kDrive 打开 office 页面时，Desktop Editors 就可以把文件交给本地编辑器。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\kdrive\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/kdrive/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/kdrive/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "kdrive",
    "name": "infomaniak kDrive",
    "entryPage": "https://drive.infomaniak.com/app/drive",
    "extraLogout": "https://infomaniak.com/",
    "editorPage": "/app/office/",
    "cryptoSupport": "true",
    "order": 5,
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
| `entryPage` | `https://drive.infomaniak.com/app/drive` | 固定的 SaaS 入口点，用来替代用户手动输入的服务器 URL。 |
| `extraLogout` | `https://infomaniak.com/` | 用户断开连接时使用的附加登出目标。 |
| `editorPage` | `/app/office/` | 标识 kDrive 的 office 路由，使其在本地编辑器中打开。 |
| `cryptoSupport` | `"true"` | 为该提供程序启用端到端加密支持。 |
| `order` | `5` | 定义该提供程序在连接对话框中的显示顺序。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. 由于 kDrive 使用 `entryPage` 配置，Desktop Editors 会跳过 `check.url` 探测，直接打开 `https://drive.infomaniak.com/app/drive`。
2. 用户会在嵌入式浏览器中通过标准 Infomaniak Web 流程完成认证。
3. 登录后，集成页面可以使用 `kdrive` 这个 provider id，通过 `portal:login` 注册该云连接。
4. 当用户打开文档，且浏览器跳转到包含 `/app/office/` 的路由时，Desktop Editors 会拦截该页面，或处理 `open:document`，然后在本地启动文件。
5. 保存过程会继续通过 kDrive 的服务端流程处理。如果保存后需要刷新嵌入式文件浏览器，集成可以调用 `window.DesktopUpdateFile()`。
6. 断开连接时，Desktop Editors 会移除已注册的云连接，并可以打开配置中的 `extraLogout` 地址，以结束 Web 会话。

## 实现 Desktop Editors 支持

kDrive 属于 SaaS 风格的提供程序。请在 OAuth/登录完成页中调用 `portal:login`，然后把 office 路由交给 Desktop Editors 处理。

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
    provider: "kdrive",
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

### 登录页反复循环或无法完成

确认嵌入式浏览器可以访问 `drive.infomaniak.com`，并且企业网络过滤没有阻止登录流程。

### 文件仍在浏览器中打开，而不是在 Desktop Editors 中打开

确认最终文档路由包含 `/app/office/`，或者页面显式调用 `open:document`。

### 断开云连接后仍未完全退出登录

该提供程序使用 `https://infomaniak.com/` 作为 `extraLogout`。如果 Web 会话仍然存在，请在嵌入式页面中手动退出，或清理 Cookie。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


