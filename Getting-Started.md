# 下载与快速开始

**简体中文** · [English](https://github.com/jackqiuai/cplus-cleaner/wiki/Getting-Started-EN)

[返回说明书首页](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-ZH)

## 运行要求

| 项目 | 要求 |
| --- | --- |
| 系统 | 面向 Windows 10 / Windows 11；不同系统版本和客户端布局的覆盖以实际结果为准 |
| 官方构建 | Windows x64 EXE、便携 ZIP |
| EXE 使用 | 无需安装，无需额外安装 Python |
| 软件搬家 | 源和目标位于不同 NTFS 分区，目标有足够空间 |
| 软件压缩 | 软件位于 NTFS 分区，目录符合保护规则 |
| 权限 | 部分安装目录和系统维护操作需要管理员权限 |

## 选择下载文件

打开[Releases](https://github.com/jackqiuai/cplus-cleaner/releases)，展开对应版本的 Assets。

| 文件 | 用途 | 如何启动 |
| --- | --- | --- |
| `CPlusCleaner.exe` | 直接运行 | 下载后双击 |
| `CPlusCleaner-windows-x64.zip` | 保存完整便携包 | 解压到固定目录，再运行 `CPlusCleaner.exe` |
| `SHA256SUMS.txt` | 检查文件完整性 | 与下载文件的 SHA-256 对照 |
| `Source code (zip)` / `Source code (tar.gz)` | 开发、研究源码 | 按[源码运行](https://github.com/jackqiuai/cplus-cleaner/wiki/Developer-Guide)操作 |

不要直接在压缩软件的临时预览目录里运行便携包。Release 页面没有所需二进制文件时，可查看成功的 [Windows 构建记录](https://github.com/jackqiuai/cplus-cleaner/actions/workflows/build-windows.yml)；Actions 产物通常需要登录 GitHub 才能下载，其内容对应具体提交，可能与正式发布版本不同。

可选完整性检查：在下载文件所在目录打开 PowerShell，执行：

```powershell
Get-FileHash -LiteralPath .\CPlusCleaner.exe -Algorithm SHA256
```

将输出摘要与同版本 `SHA256SUMS.txt` 中的文件条目逐字对照。校验和用于确认文件一致性，不代表所有功能都已在你的电脑上验证。

## 首次启动与建议流程

1. 将 EXE 或便携目录放在准备长期使用的位置。
2. 双击启动。首次界面随 Windows 显示语言选择；可在“设置 → 语言”切换中文或 English。
3. 第一次建议进入“C盘清理”，保留默认扫描类别，点击“开始扫描”。
4. 等待扫描完成，阅读分类名称、容量和勾选状态。取消不准备处理的类别。
5. 确认不再需要所选文件后，点击“立即清理”。该操作永久删除，不经过回收站。
6. 查看清理完成提示、跳过/失败信息和操作记录，再决定是否处理其他功能。

不要仅凭文件很大就删除它。聊天图片、接收文件、下载内容和办公文档应先备份；需要继续使用的已安装软件应通过软件搬家处理。

## 使用首页一键扫描

首页可勾选八项功能统一扫描，具体见[界面与扫描](https://github.com/jackqiuai/cplus-cleaner/wiki/Interface-and-Scanning)。

**特殊行为：** 首页中的弹窗规则扫描在完整结果被页面采用时，会启用可用的关闭/隐藏类规则。只想分析占用时，先取消首页“弹窗拦截”。普通文件扫描本身不删除文件，也不自动搬家、压缩或卸载。

## 需要管理员权限时

先完成当前任务，通过程序菜单或托盘“退出软件”完全退出；确有需要时，再右键 EXE 选择“以管理员身份运行”。系统组件分析也可能单独请求 UAC 授权。管理员权限不会取消受保护路径、服务程序或文件变化检查。

## 关闭与再次启动

开启“点击关闭时隐藏到系统托盘”后，窗口右上角 × 只隐藏窗口。要完全退出，使用程序菜单或托盘菜单中的“退出软件”。重复启动通常会唤起已有窗口，不会再开一个独立实例。

设置、日志、恢复记录位于 `%LOCALAPPDATA%\CCLEANNER\`，不在 EXE 旁边。详细维护方法见[备份与恢复](https://github.com/jackqiuai/cplus-cleaner/wiki/Backup-and-Recovery)。
