# IDE 配置指南

针对不同的操作系统，你可以通过本文内容以更好地帮助你安装和配置 MyEngine 项目。

## 如何选择 IDE？

在不同的操作系统下，你可以选择使用任意一款 C++ 集成开发环境（IDE）来进行项目开发。以下是一些常用的 C++ IDE 选项：

- [Jetbrain Clion](https://www.jetbrains.com/clion/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Visual Studio](https://visualstudio.microsoft.com/)

如果你希望一次性就能搭建 C/C++ 环境，建议选择：

- [Jetbrain Clion](https://www.jetbrains.com/clion/)
- [Visual Studio](https://visualstudio.microsoft.com/)

CLion 是一个功能强大的跨平台 IDE，支持全平台（Windows、Linux、MacOS），占用空间相对较小，项目依赖于 CMake 进行构建，对应使用的编译器为 MinGW。是最适合在此平台下安装或配置 MyEngine 项目的 IDE。

Visual Studio 对于初学者来说，比较友好，完全适配 Windows 平台。但占用空间相对较大，其对应使用的编译器为 MSVC。

## IDE 配置

对于不同的 IDE，其对应的配置方式有所不同。这里就按如下主流的 IDE 进行配置。

- [Jetbrain Clion](#jetbrains-clion)
- [Visual Studio Code](#visual-studio-code)
- [Visual Studio](#visual-studio)

### Jetbrain Clion

#### 配置环境变量（Windows）

> ℹ️ **Note:**
>
> 在 Windows 系统下，你无需额外安装如 MinGW、Ninja、CMake 等构建工具，Clion 已经内置了对应的构建工具。
>

你需要做的就是配置**系统环境变量**，以便于在任何终端下可以直接使用对应的构建工具。

你可以直接通过鼠标右键 Windows 图标，选择 `系统` 菜单项，并在设置中打开 `高级系统设置`。在弹出的系统属性窗口中，点击 `环境变量` 按钮。接下来将需要添加 Clion 对应的构建工具路径到系统环境变量中。通常只需要对 `Path` 环境变量进行添加即可。

当然，你也可以直接在 Powershell 中直接运行脚本，将 Clion 对应的构建工具路径添加到系统环境变量中。具体如下：

请直接新建任意文件（例如：`set-clion-path.ps1`），在 Powershell 中执行如下命令，将 Clion 对应的构建工具路径添加到系统环境变量中。在执行以下命令之前，**记得将 `$clionPath` 替换为自己的 Clion 安装路径。**

```powershell
# Need to modify $clionPath to your own path.
$clionPath = "\path\to\Jetbrains\Clion"
# Add the path to the system environment variable.
$newPath = "$clionPath\bin;$clionPath\bin\mingw\bin;$clionPath\bin\gdb\win\x64\bin;$clionPath\bin\ninja\win\x64;$clionPath\bin\cmake\win\x64\bin"
# Add the path to the user environment variable.
$currentUserPath = [Environment]::GetEnvironmentVariable("PATH", "User")
# Set the user environment variable.
[Environment]::SetEnvironmentVariable("PATH", "$currentUserPath;$newPath", "User")
# Current session will be affected.
$env:PATH = [Environment]::GetEnvironmentVariable("PATH", "User")
```

> 💡 **TIPS:**
>
>    需要注意的是，以上配置**仅对当前用户**生效。
>
>    如果需要对所有用户生效，需要以管理员身份运行 Powershell 并将 `"User"` 替换为 `"Machine"` 即可。

#### 安装构建编译工具（Linux）

对于 Linux 系统下，你需要做的就是安装对应的构建工具。

##### Debian/Ubuntu 

你可以直接使用如下命令安装对应的构建工具：

```shell
sudo apt update
sudo apt install build-essential cmake ninja-build -y
```

##### Fedora/Redhat/CentOS

你可以直接使用如下命令安装对应的构建工具：

```shell
sudo dnf install cmake ninja-build -y
sudo dnf group install "Development Tools" -y
```

> 若不能使用 `dnf` 安装，请直接使用 `yum` 安装，仅在较旧的系统中可能需要使用。

##### Arch Linux

你可以直接使用如下命令安装对应的构建工具：

```shell
sudo pacman -Syu
sudo pacman -S cmake gcc g++ gdb make ninja-build
```

#### 安装构建编译工具（MacOS）

在 MacOS 系统下，通常应当会默认安装 `Clang` 编译器。若未安装，请直接使用如下命令，并找到包含 `Clang` 的选项并安装：

```shell
xcode-select --install
```


#### 如何导入 MyEngine 项目？

请直接打开终端，并按照文章内容中的 [快速开始 → 源仓库安装](快速开始/#源仓库安装) 部分进行配置并编译安装项目即可。

### Visual Studio

#### 安装

如果从未安装过 [Visual Studio](https://visualstudio.microsoft.com/)，请直接打开 Visual Studio Installer 安装器。

- 在 `可用` 选项卡中，选择任意 IDE 并点击 `安装` 按钮。

- 在 `工作负载` 选项卡中，选择 `Desktop development with C++` 和 `C++ development tools for Linux and Mac` 工作负载。

- 在 `安装位置` 选项卡中，修改 `产品` 安装路径后，点击 `安装` 按钮等待并下载安装即可。

若你已经安装过 Visual Studio，请在菜单栏中依次点击 `工具` -> `获取工具和功能` 以启动 Visual Studio Installer 安装器。

- 选择你的 IDE 并点击 `修改` 按钮。

- 在弹出的窗口中，选择 `单个组件` 选项卡。

- 在搜索框中输入 `cmake`，并勾选 `CMake` 组件。

- 点击 `安装` 按钮，即可安装 CMake 组件。


#### 如何导入 MyEngine 项目？

请打开命令行 `Developer PowerShell for VS` 或 `Developer Command Prompt for VS`（位于开始菜单中的 `Visual Studio` 文件夹中），并按照文章内容中的 [快速开始 → 源仓库安装](快速开始/#源仓库安装) 部分进行配置并编译安装项目即可。

### Visual Studio Code

关于配置，请参考如下链接：

- [在 Windows 下使用 MinGW 配置 Visual Studio Code](https://code.visualstudio.com/docs/cpp/config-mingw)

- [在 Windows 下使用 MSVC 配置 Visual Studio Code](https://code.visualstudio.com/docs/cpp/config-msvc)

- [在 MacOS 下使用 Clang 配置 Visual Studio Code](https://code.visualstudio.com/docs/cpp/config-clang-mac)

#### 如何导入 MyEngine 项目？

请直接打开终端，并按照文章内容中的 [快速开始 → 源仓库安装](快速开始/#源仓库安装) 部分进行配置并编译安装项目即可。

