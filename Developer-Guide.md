# 源码运行与问题反馈

**简体中文** · [English](https://github.com/jackqiuai/cplus-cleaner/wiki/Developer-Guide-EN)

[返回说明书首页](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-ZH)

普通用户直接使用 EXE 即可。以下内容面向需要运行、检查或修改源码的用户。

## 从源码启动

1. 获取[项目完整源码](https://github.com/jackqiuai/cplus-cleaner)。
2. 安装 Python 3.10 或以上，安装时保留 Tcl/Tk and IDLE 组件。
3. 保持 `app.py`、`start.bat`、`cplus_cleaner/`、`assets/`、`rules/`、`locales/` 等目录完整，不要只下载启动文件。
4. 在源码根目录双击 `start.bat`，或执行：

```powershell
python app.py
```

运行时使用 Python 标准库与 Tkinter，不需要另装第三方运行依赖。构建 EXE 的依赖与运行依赖是不同的，详见[构建说明](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/BUILDING.md)。

只读检查源码和资源完整性：

```powershell
python tools/verify_source_tree.py
```

这项检查本身不执行用户文件清理。修改代码或资源后，按仓库[贡献指南](https://github.com/jackqiuai/cplus-cleaner/blob/main/CONTRIBUTING.md)刷新清单与验证。构建、源文件布局和模块索引分别见：

- [Windows 构建说明](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/BUILDING.md)
- [完整源码布局](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/SOURCE_LAYOUT.md)
- [Python 模块索引](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/MODULES.md)
- [中英文项目介绍](https://github.com/jackqiuai/cplus-cleaner/blob/main/README.zh-CN.md)

## 测试与适配范围

仓库回归测试入口：

```powershell
python -m unittest discover -s tests -v
```

测试包含 Windows/Tk 和隔离样本上的文件操作；部分联接、硬链接、压缩用例需要支持相应能力的文件系统和权限。界面测试应串行运行。不要把测试输入指向真实用户文件、已安装软件或聊天数据；本说明书的编写与同步没有执行真实清理、搬家或系统维护。

已支持某个目录布局、通过模拟样本验证，不等于某软件全部版本和 Windows 版本都已实机验证。新增规则应同时说明可删内容、必须保留的数据、客户端版本和精确目录结构，不能只凭占用大认定可清理。

## 提交问题

先查看[已有 Issues](https://github.com/jackqiuai/cplus-cleaner/issues)，避免重复。中文或英文均可，建议复制以下模板：

```text
问题标题：功能名 + 简要现象

CPlus Cleaner 版本：
Windows 版本与系统架构：
界面语言：
EXE / 便携 ZIP / 源码运行：
是否以管理员身份运行：
涉及的软件及客户端版本（如适用）：
源/目标磁盘文件系统（搬家或压缩问题）：

复现步骤：
1.
2.
3.

预期结果：
实际结果：
错误原文或已脱敏截图：
是否取消过任务、更新过软件或更换过目录：
```

路径可用 `C:\Users\Example\...` 这类虚构内容代替个人用户名。不要上传聊天数据库、浏览历史、Token、完整个人目录或未经检查的日志。潜在安全问题如涉及可利用细节，先查看仓库是否提供私密漏洞报告入口，避免公开敏感数据。

## 文档版本与维护

本说明书以 2026-10-28 核对的公开代码和 1.1.0 程序行为为依据。功能发生变化时，应同时更新对应 Wiki 章节，尤其注意默认勾选、自动启用、删除范围、恢复记录和客户端适配边界。

截图引用仓库公开图片，展示布局不承诺固定扫描数值。尚未验证的客户端或系统范围不应写成兼容保证。

## 许可证与第三方内容

本项目原创代码与文档使用 [MIT 许可证](https://github.com/jackqiuai/cplus-cleaner/blob/main/LICENSE)，分发时需保留版权与许可声明。第三方素材和规则保留各自适用权利，不能因为项目使用 MIT 就认为全部第三方内容均转为 MIT。详见[资源说明](https://github.com/jackqiuai/cplus-cleaner/blob/main/assets/README.md)。

项目与微软、腾讯、火绒及其他所提及厂商无隶属关系。功能名称和第三方品牌用于说明适配对象。
