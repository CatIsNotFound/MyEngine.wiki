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

在 Windows 系统环境下，安装完成之后，你需要做的就是配置**系统环境变量**，以便于在任何终端下可以直接使用对应的构建工具。

在 Powershell 中执行如下命令，将 Clion 对应的构建工具路径添加到系统环境变量中。在执行以下命令之前，**记得将 `$clionPath` 替换为自己的 Clion 安装路径。**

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


### Visual Studio



### Visual Studio Code


