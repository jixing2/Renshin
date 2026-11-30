# Renshin

Renshin 是一款面向 CTF 的 Windows x64 逆向分析工作台。拖入 Windows PE 或 Linux ELF 文件后，可以识别壳、查看字符串，或沿着函数流程图阅读汇编，在分支、调用和交叉引用之间跳转。

[下载 Windows x64 版](https://github.com/jixing2/Renshin/releases) · 在发行版的 Assets 中选择 `Renshin-Windows-x64.zip`。

## 快速开始

1. 将 ZIP 完整解压到可写目录，双击 `Renshin.exe`。
2. 拖入题目文件，或点击「打开文件」。无扩展名的 PE 和 ELF 也可以打开。
3. 首次启动即可查壳、扫描字符串、查看 PE 结构和编辑二进制补丁。
4. 要阅读汇编、函数流程图和 F5 伪代码，请先安装 Ghidra 及其所需的 JDK，在「工具设置」中选择 Ghidra 的 `support/analyzeHeadless.bat`，然后重新打开题目。

## 主要功能

| 功能 | 可以做什么 |
| --- | --- |
| 查壳与脱壳 | 使用 DiE 识别壳，对 UPX 和部分 x86 PE32 壳尝试自动脱壳。可以关闭自动脱壳；如果产物有问题，点击「改用原文件」即可重新分析原件。 |
| 函数阅读 | 在汇编、F5 伪代码和流程图之间切换。基本块逐行展示汇编，绿线表示条件成立，红线表示条件不成立，蓝线表示直接流转。双击基本块可定位到汇编。 |
| 搜索与导航 | 搜索字符串、跳转到交叉引用。双击伪代码变量可高亮它在当前函数中的声明和使用，也可以给函数重命名或添加注释。 |
| PE 结构与补丁 | 查看 PE 头、节表、数据目录、信息熵和异常字段，换算文件偏移、RVA 与 VA。双击字段可定位到字节，开启编辑模式后可等长修改并另存副本。 |
| 调试与对照 | Windows EXE 支持内置调试和 x32dbg / x64dbg 联动，也可导入手动脱壳得到的 PE。Linux x86-64 ELF 支持 GDB 暂停位置同步。已安装 IDA 时可打开当前分析文件作对照。 |

## 功能流程图

![Renshin 功能流程图](./renshin-workflow.png)

详细操作、快捷键和已验证的壳版本见压缩包内的《使用说明.md》。

## 操作界面
<img width="918" height="578" alt="image" src="https://github.com/user-attachments/assets/c4c58ddd-4ff0-4413-9462-a4672d8b49bd" />

