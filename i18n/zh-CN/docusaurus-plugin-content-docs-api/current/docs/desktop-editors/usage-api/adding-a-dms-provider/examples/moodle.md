---
sidebar_position: 4
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Moodle 集成

[Moodle](https://moodle.org/) 是一个开源学习管理系统。在当前 Desktop Editors 构建中，内置的 Moodle 提供程序可以连接到 Moodle 门户，并在集成插件配置完成后，将 ONLYOFFICE 活动页面交给本地编辑器处理。

## 概述

| **文档操作** | **支持的格式** |
|---|---|
| 编辑 | DOCX、XLSX、PPTX、DOCM、XLSM、PPTM 以及其他 Office Open XML 格式 |
| 查看 | 另外 50 多种格式，包括 ODT、ODS、ODP、PDF、TXT、CSV 等 |

## 前提条件

- ONLYOFFICE Desktop Editors **9.4.0** 或更高版本。
- 正在运行的 Moodle 实例。
- 已安装并配置 [Moodle 的 ONLYOFFICE 插件](https://github.com/ONLYOFFICE/moodle-mod_onlyofficeeditor)。
- 已部署 ONLYOFFICE Docs，并且 Moodle 以及终端用户浏览器都可以访问它。
- 拥有相应课程资料或 ONLYOFFICE 活动访问权限的 Moodle 账户。

## 步骤 1：准备 Moodle

1. 按照 Moodle 的标准插件流程，将 ONLYOFFICE Moodle 插件安装到 `mod/onlyofficeeditor`。
2. 在插件设置中配置 ONLYOFFICE Docs URL 和 JWT 密钥。
3. 在测试 Desktop Editors 之前，请先确认用户能够在浏览器中打开 ONLYOFFICE 文档活动。

## 步骤 2：将 ONLYOFFICE Desktop Editors 连接到 Moodle

1. 启动 ONLYOFFICE Desktop Editors。
2. 点击 **Clouds** 旁边的 **+**，然后选择 **Moodle**。
3. 输入 Moodle 门户 URL，然后点击 **Connect now**。
4. 在嵌入式浏览器中登录 Moodle。
5. 导航到包含 ONLYOFFICE 文档活动的课程或页面。
6. 打开该文档活动后，Desktop Editors 就可以在本地编辑器中启动该文件。

## 配置

该提供程序已内置于 ONLYOFFICE Desktop Editors 中，因此除非你要自定义集成，否则不需要手动安装提供程序文件。

<Tabs>
  <TabItem value="win" label="Windows">
    ```bash
    %ProgramFiles%\ONLYOFFICE\DesktopEditors\providers\moodle\
    ```
  </TabItem>
  <TabItem value="mac" label="macOS">
    ```bash
    /Applications/ONLYOFFICE.app/Contents/Resources/providers/moodle/
    ```
  </TabItem>
  <TabItem value="lin" label="Linux">
    ```bash
    /opt/onlyoffice/desktopeditors/providers/moodle/
    ```
  </TabItem>
</Tabs>

该提供程序目录中包含 `config.json` 文件，以及 `assets/` 子目录，其中存放了当前 Desktop Editors 发行版自带的现成图标。

### config.json

```json
{
    "provider": "moodle",
    "name": "Moodle",
    "check": {
        "url": "/admin/cli/checks.php"
    },
    "editorPage": "/mod/onlyofficeeditor/view.php",
    "editorFrameSize": "finite",
    "cryptoSupport": "true",
    "order": 4,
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
| `check.url` | `/admin/cli/checks.php` | 在保存连接之前，检查目标 Moodle 安装是否可访问。 |
| `editorPage` | `/mod/onlyofficeeditor/view.php` | 将 Moodle 的 ONLYOFFICE 活动页面识别为文档页面。 |
| `editorFrameSize` | `"finite"` | 该参数出现在当前发版的 Moodle 提供程序配置中，但公开的 Desktop Editors 文档尚未对其行为做详细说明。 |
| `cryptoSupport` | `"true"` | 为该提供程序启用端到端加密支持。 |
| `order` | `4` | 定义该提供程序在连接对话框中的显示顺序。 |

### 图标

当前发行版会在 `assets/` 中提供以下图标文件：`listicon.svg`、`listicon_dark.svg`、`buttonlogo.svg` 和 `buttonlogo_dark.svg`。连接列表图标尺寸为 `36x36`，9.0 以下版本空状态提供程序按钮图标尺寸为 `148x38`。支持的格式为 `.svg`、`.png` 和 `.jpeg`。

## 工作原理

1. 当用户添加 Moodle 门户时，Desktop Editors 会向 `{server_url}/admin/cli/checks.php` 发送 `GET` 请求。
2. 如果检测成功，应用会在嵌入式浏览器中打开 Moodle 门户，用户按正常流程登录。
3. 当用户进入应该显示在 **Clouds** 下的 Moodle 页面后，集成可以使用 `moodle` 这个 provider id 调用 `portal:login`。
4. 当用户打开 ONLYOFFICE 文档活动，且路由匹配 `/mod/onlyofficeeditor/view.php` 时，Desktop Editors 会将该页面视为编辑器入口，并在本地打开文件；如果插件显式调用 `open:document`，Desktop Editors 也会处理该调用。
5. 实际的文档编辑会话仍由 Moodle 中配置的 ONLYOFFICE Docs 提供。如果需要把更新后的文件状态反映到课程页面中，集成可以调用 `window.DesktopUpdateFile()`。
6. 断开连接时，门户应调用 `portal:logout`，这样 Moodle 连接会从 Desktop Editors 中移除。

## 实现 Desktop Editors 支持

如果你要为 Desktop Editors 适配 Moodle 插件，请在用户登录后访问的活动页面中实现这些钩子，而不仅仅是在管理区域中实现。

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
    provider: "moodle",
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

### Moodle 门户无法识别

确认桌面应用能够以 HTTP 200 访问 `/admin/cli/checks.php`，并且该端点没有被服务器规则阻止。

### 打开活动后仍然停留在浏览器内

确认 ONLYOFFICE 活动页面使用 `/mod/onlyofficeeditor/view.php` 路由，或显式调用 `open:document`。

### 文档可以打开，但保存无法返回 Moodle

检查 ONLYOFFICE Docs 的回调设置、JWT 密钥，以及 Moodle 与 ONLYOFFICE Docs 之间的网络可达性。

如果需要排查底层问题，请参阅 [以调试模式运行 Desktop Editors](../../debugging/debugging.md)。


