# 开发与本机验证

[使用说明](README.md) · [版本记录](CHANGELOG.md)

在 Windows 上用 **Python 3.11 或更新版本**开发。界面依赖 [PySide6 Essentials](requirements.txt)，日常修改和运行测试只需要项目的 `.venv`。

## 从源码启动

在仓库根目录打开 **命令提示符**，执行下列命令。`setup.cmd` 创建虚拟环境并安装依赖，之后可直接双击 `run.cmd` 启动。

```bat
setup.cmd
run.cmd
```

调试时可在终端里直接启动，或给程序传入一份本地测试文件。

```bat
.venv\Scripts\python.exe run.py
.venv\Scripts\python.exe run.py "D:\样例\渡口手记.txt"
```

[app/core/version.py](app/core/version.py) 从 [installer/version.props](installer/version.props) 读取正式版版本号。单实例标识由程序目录生成，从同一目录再次启动时会检测到已有实例。

### 配置与日志

| 文件或目录 | 从源码运行 | 从正式版 EXE 运行 |
| --- | --- | --- |
| 配置文件 | 仓库根目录下的 `config.json` | `txtFormat.exe` 同目录下的 `config.json` |
| 错误日志 | 仓库根目录下的 `error.log` | `txtFormat.exe` 同目录下的 `error.log` |
| 用户数据目录 | `%APPDATA%\txtFormat` | `%APPDATA%\txtFormat` |

首次启动时，如果程序目录中还没有 `config.json`，程序会尝试读取旧版的 `%APPDATA%\txtFormat\settings.json`。排查配置来源时，可对照 [settings.py](app/core/settings.py) 中的加载逻辑。

## 找到要改的代码

| 任务 | 入口 |
| --- | --- |
| 启动、单实例、命令行打开 | [`run.py`](run.py) → [`app/main.py`](app/main.py) |
| 主窗口、文件状态、命令分发 | [`app/ui/main_window.py`](app/ui/main_window.py)、[`app/ui/menu_def.py`](app/ui/menu_def.py) |
| 格式整理、正则和文件读写 | [`app/core/formatter.py`](app/core/formatter.py)、[`app/core/regexlib.py`](app/core/regexlib.py)、[`app/core/encoding.py`](app/core/encoding.py) |
| 审核、章节拆分合并 | [`app/core/checkers.py`](app/core/checkers.py)、[`app/core/chapter.py`](app/core/chapter.py)、[`app/core/splitter.py`](app/core/splitter.py) |
| 自动化步骤和界面 | [`app/core/automation.py`](app/core/automation.py)、[`app/ui/automation.py`](app/ui/automation.py) |
| 设置与程序版本 | [`app/core/settings.py`](app/core/settings.py)、[`installer/version.props`](installer/version.props) |

编辑区和整理函数统一使用 `\n`。打开文件时记录探测到的编码和主要行尾类型，写出时由 `encoding.py` 转换。修改读写流程时，除了检查编辑区文字，也要读回磁盘上的文件。

## 运行测试

在仓库根目录执行。核心测试覆盖编码、正则、整理、章节和自动化。界面测试驱动真实主窗口，包含打开、整理、替换和保存。离屏模式不会弹出应用窗口，源文件用临时副本更容易核对写回结果。

```bat
set "PYTHONUTF8=1"
set "QT_QPA_PLATFORM=offscreen"
.venv\Scripts\python.exe -B tests\test_core.py
.venv\Scripts\python.exe -B tests\test_ui.py
.venv\Scripts\python.exe -B tests\test_icons.py
.venv\Scripts\python.exe -B tests\test_no_system_popup.py
```

还可以运行启动入口的资源与菜单自检。先填写一个可写的输出目录，报告和截图会写入该目录。

```bat
set "CHECK_OUT=%TEMP%\txtFormat-check"
.venv\Scripts\python.exe -B run.py --selftest "%CHECK_OUT%"
.venv\Scripts\python.exe -B run.py --menutest "%CHECK_OUT%"
```

涉及文件的改动，建议额外手验一遍 **打开副本 → 整理 → 撤消 → 另存为 → 重新打开**。检查缩进、换行和编码，再比对原文件。

## Windows 构建入口

| 目标 | 命令与产物 |
| --- | --- |
| 主程序 | 在仓库根目录运行 [`build.cmd`](build.cmd)。生成的主程序位于 `artifacts\txtFormat\txtFormat.exe`，运行时需要同目录下的依赖文件。 |
| 安装包 | 先构建主程序，准备 .NET SDK 6 或更新版本，再运行 [`build-installer.cmd`](build-installer.cmd)。安装器使用 WinForms，目标为 .NET Framework 4.8，输出到 `artifacts\txtFormat-<版本号>-setup.exe`。 |

[`txtFormat.spec`](txtFormat.spec) 定义 PyInstaller 打包时收集的资源和依赖。主程序和安装器共用 [installer/version.props](installer/version.props) 中的版本号。
