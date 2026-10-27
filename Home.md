# CPlus Cleaner 使用说明书

**简体中文** · [English](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

CPlus Cleaner 是面向 Windows 的开源磁盘清理与空间管理工具，提供 C盘清理、聊天清理、大文件搬家、软件搬家、软件压缩、重复文件清理、隐私清理、软件卸载、弹窗拦截和系统管理。

**适用版本：1.1.0。文档更新：2026-10-28。** 本说明书依据[公开源码版本 623303b](https://github.com/jackqiuai/cplus-cleaner/tree/623303bd82f9bdcb5d30a80c8f4fccb9a901452f)整理。截图中的容量、软件数量及扫描结果仅作界面示意，以本机实际结果为准。

[下载 Windows 版本](https://github.com/jackqiuai/cplus-cleaner/releases) · [项目源码](https://github.com/jackqiuai/cplus-cleaner) · [提交问题](https://github.com/jackqiuai/cplus-cleaner/issues)

![CPlus Cleaner 中文首页](https://raw.githubusercontent.com/jackqiuai/cplus-cleaner/main/docs/images/home-zh.png)

## 第一次使用

1. 阅读[下载与快速开始](https://github.com/jackqiuai/cplus-cleaner/wiki/Getting-Started)，下载 EXE 或便携 ZIP。
2. 先从单独的“C盘清理”页面扫描，检查分类后再执行清理。
3. 聊天附件、个人大文件先确认用途；需要保留的软件优先考虑搬家或压缩。
4. 操作结束后查看结果与记录，需要还原时使用对应功能的专用记录。

> **请先了解：** 文件清理和删除不经过回收站；聊天清理扫描后会默认勾选所有有容量的受支持分类，其中可能有图片、视频和接收文件。弹窗拦截页完整扫描后会自动启用部分受支持规则；首页采用该功能的完整扫描结果时也会启用。只想查看磁盘占用时，请先取消首页“弹窗拦截”的勾选。

## 完整目录

| 阅读主题 | 内容 |
| --- | --- |
| [下载与快速开始](https://github.com/jackqiuai/cplus-cleaner/wiki/Getting-Started) | 系统要求、下载文件、首次启动、校验 |
| [界面与扫描](https://github.com/jackqiuai/cplus-cleaner/wiki/Interface-and-Scanning) | 首页、功能入口、统计口径、取消操作 |
| [C盘清理](https://github.com/jackqiuai/cplus-cleaner/wiki/Disk-Cleanup) | 扫描范围、时间筛选、分类选择与清理 |
| [聊天清理](https://github.com/jackqiuai/cplus-cleaner/wiki/Chat-Cleanup) | 八款客户端、目录选择、缓存与附件的区别 |
| [大文件搬家](https://github.com/jackqiuai/cplus-cleaner/wiki/Large-Files) | 大文件扫描、迁移、删除与记录 |
| [软件搬家与还原](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Mover) | NTFS 分区要求、目录联接、搬家与还原 |
| [软件压缩与还原](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Compression) | 透明压缩、实际占用、取消与解压 |
| [重复文件清理](https://github.com/jackqiuai/cplus-cleaner/wiki/Duplicate-Files) | SHA-256 比较、保留副本、删除选择 |
| [隐私清理](https://github.com/jackqiuai/cplus-cleaner/wiki/Privacy-Cleanup) | Windows 痕迹、浏览器历史、派生分类 |
| [软件卸载](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Uninstaller) | 单项/批量卸载、发布者界面、残留处理 |
| [弹窗拦截](https://github.com/jackqiuai/cplus-cleaner/wiki/Popup-Blocking) | 默认启用行为、规则动作、开关与限制 |
| [系统管理](https://github.com/jackqiuai/cplus-cleaner/wiki/System-Management) | 回收站、休眠、虚拟内存与组件存储 |
| [设置与操作记录](https://github.com/jackqiuai/cplus-cleaner/wiki/Settings-and-Logs) | 语言、自启动、定时清理、托盘与日志 |
| [备份、恢复、更新与移除](https://github.com/jackqiuai/cplus-cleaner/wiki/Backup-and-Recovery) | 本地数据、恢复能力、绿色版维护 |
| [常见问题与排错](https://github.com/jackqiuai/cplus-cleaner/wiki/FAQ) | 无结果、权限、文件变化、失败处理 |
| [源码运行与问题反馈](https://github.com/jackqiuai/cplus-cleaner/wiki/Developer-Guide) | 源码启动、构建说明、反馈模板和授权 |

## 按需求选择功能

| 你的需求 | 建议入口 | 操作后的主要变化 |
| --- | --- | --- |
| 删除已确认不需要的临时数据 | C盘清理 | 删除已选候选文件 |
| 整理聊天软件占用 | 聊天清理 | 删除选中的受支持缓存或附件 |
| 把个人大文件放到另一分区 | 大文件搬家 | 文件改到新位置，原路径不会建立联接 |
| 把已安装软件迁到另一 NTFS 分区 | 软件搬家 | 实际文件迁移，原位置用目录联接访问 |
| 文件继续保留在原位置，但减少占用 | 软件压缩 | 使用 Windows 透明压缩，效果依内容而异 |
| 查找内容相同的多份文件 | 重复文件清理 | 按选择删除，同时要求每组至少保留一份 |
| 删除使用历史 | 隐私清理 | 删除已选的受支持痕迹，不是全盘安全擦除 |

清理在本地进行，不需要账号或云端服务。便携版无需安装 Python；从源码运行才需要 Python 与 Tkinter。
