# 陶瓦联机独立版（非官方封装）

> **声明**：本项目是第三方**非官方**封装，与 Terracotta 项目及作者 Burning_TNT 没有隶属、合作或背书关系，不代表官方发布。内核版权归原作者所有。

把 [Terracotta](https://github.com/burningtnt/Terracotta) 联机内核封装成一个开箱即用的 Windows 桌面小工具：原生 WinForms 窗口，无需浏览器，无需额外安装组件。

- 内核：Terracotta v0.4.2（含 EasyTier v2.5.0-terracotta.2）
- 上游项目：<https://github.com/burningtnt/Terracotta>

## 下载与安装

- 从本仓库下载 `陶瓦联机安装包.zip`，解压后运行里面的 `陶瓦联机安装包.exe`，按提示安装即可（无需管理员权限）。
- 安装位置：`%LOCALAPPDATA%\Programs\陶瓦联机\`
- 自动创建桌面快捷方式「陶瓦联机」和开始菜单项；卸载可在开始菜单或 Windows 设置 → 应用中进行。
- 内核二进制原样取自上游发布，内嵌在安装包中，首次运行自动释放到 `%LOCALAPPDATA%\TerracottaStandalone\bin\`。

## 功能

- **创建房间**：先在 Minecraft 单人世界里「对局域网开放」，再点「创建房间」，程序会自动发现局域网世界并生成房间码（形如 `U/XXXX-XXXX-XXXX-XXXX`），发给好友。
- **加入房间**：输入好友发来的房间码，连接成功后按提示在 Minecraft「多人游戏 → 直接连接」粘贴地址。
- 复制房间码 / 联机地址（输入框右侧的复制图标）、房间成员列表、返回待机、查看日志、高级设置（玩家名 / 自定义 EasyTier 节点 / 关闭行为）、关于、退出。
- 关闭窗口时可以选择最小化到托盘；关闭应用时会显示等待内核退出的进度条和已等待时间。

## 许可证与源码（AGPL-3.0）

- 上游 Terracotta 内核以 **GNU Affero General Public License v3.0（AGPL-3.0）** 发布，许可证全文见本仓库 [LICENSE](LICENSE)。
- 本封装程序（界面、内核控制、构建与安装脚本）同样以 AGPL-3.0 发布，完整源码见本仓库的 `陶瓦联机源码.zip`（包含 `src/`、`assets/`、`tools/`、`build.ps1`、`build-installer.ps1`、`installer.iss` 等）。
- **对应源码说明**：
  - Terracotta 内核二进制取自上游 v0.4.2 发布，本项目未修改该二进制；其对应源码可从上游仓库获取：<https://github.com/burningtnt/Terracotta>。
  - 内核内嵌的 EasyTier（v2.5.0-terracotta.2）以及 `VCRUNTIME140.DLL` 等第三方组件的版权与许可归各自权利人所有，详情请见上游仓库及对应项目。
- 如果你基于本项目继续修改并分发，请继续遵守 AGPL-3.0，并保留本声明与许可证。

## 重新构建

Windows 自带的 .NET Framework 4.0 编译器即可编译，无需额外 SDK。先准备 `vendor\terracotta\` 目录，从上游 Terracotta v0.4.2 的 Windows x64 发布包中放入 `terracotta.exe` 与 `VCRUNTIME140.DLL`，然后运行：

```powershell
.\build.ps1
```

产物输出到 `dist\`。生成安装包需要安装 Inno Setup 6，然后运行：

```powershell
.\build-installer.ps1
```

自检：`陶瓦联机独立版.exe --selftest 结果文件.txt`。

## 目录

- `src/`：界面与内核控制源码（`MainForm.cs`、`Kernel.cs`、`Dialogs.cs`、`Ui.cs`、`Theme.cs`、`Settings.cs`、`Program.cs`）
- `assets/`：图标等资源
- `tools/`：开发期脚本（图标生成、Inno Setup 中文语言文件、界面自动化测试）
- `build.ps1`、`build-installer.ps1`、`installer.iss`：构建脚本与安装包脚本
- `LICENSE`：AGPL-3.0 许可证全文
