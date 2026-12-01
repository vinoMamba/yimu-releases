# 一目 Yimu

[一目（Yimu）](https://yimu.vino.build)是一个完全只读的代码阅读器：给人看代码、README 和本地 git diff，追求快、简单、好看。

代码是 AI 写的，你负责看。界面很简单：文件树、标签页、代码，都是你熟悉的样子，只是少了编辑的那部分。

## 它能做什么

- **看代码** —— 语法着色、折叠、查找（⌘F）、跳到行，界面按深浅外观各配了一套颜色
- **看 Markdown** —— README 直接渲染，文档内的标题与相对链接都能点
- **看 DIFF** —— 文件树里有 git 徽标，改动的文件可以和 HEAD 里的版本做 inline 比较；未跟踪的文件整份显示为新增
- **快速打开**（⌘P）—— 输入文件名片段，模糊匹配整个目录
- **快** —— 原生界面，只画看得见的行，5 MB 以下的文件即点即开

它改不了任何一行，也从不联网：不能编辑、不能保存、不能提交，唯一的网络行为是设置窗口里你亲手点的更新检查。

## 下载

| | |
| --- | --- |
| macOS（Apple Silicon 与 Intel 通用，macOS 12+） | [yimu-macos.dmg](https://github.com/vinoMamba/yimu-releases/releases/latest/download/yimu-macos.dmg) |
| Windows（64 位，Windows 10+） | [yimu-windows.exe](https://github.com/vinoMamba/yimu-releases/releases/latest/download/yimu-windows.exe) |

安装包未做代码签名，首次打开被 Gatekeeper / SmartScreen 拦截时的放行方法见 Release 说明。每个 Release 附 SHA256SUMS 校验文件。

## 关于本仓库

本仓库只放发布产物，不含源码；安装包由私有源码仓库按版本 tag 自动构建并发布到这里。应用内的自动更新也从这里的 Release 读取。

二进制按"保留所有权利"发布，不随附源码。
