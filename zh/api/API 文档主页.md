# API 文档主页

本项目现已更新到 v0.1.3-beta 版本，API 文档已同步更新。部分 API 暂时未收录到文档中，后续会逐步更新。

> ❗ **注意**：
> 
> 由于本项目暂时未完成所有待完善或实现的功能，因此部分主要模块的 API 暂时未收录到文档中。
> 其余模块的 API 已基本完善，后续会逐步更新直至完成所有功能。


## 关于如何编译 Doxygen 文档

### Step 1: 安装 Doxygen

由于本项目的 API 文档是使用 Doxygen 生成的，因此你需要先安装 [Doxygen](https://www.doxygen.nl/download.html) 工具。

对于 Linux 系统，你可以直接使用如下命令安装 Doxygen：

**Debian/Ubuntu:**
```shell
sudo apt install doxygen -y
```

**Fedora/Redhat/RockyLinux/AlmaLinux:**
```shell
sudo dnf install doxygen -y
```

**Arch Linux/Manjaro/EndeavourOS:**
```shell
sudo pacman -Syu
sudo pacman -S doxygen
```

通常安装完成后，可以尝试在终端中输入 `doxygen -v` 命令来检查是否安装成功。若成功安装，会显示类似于如下 Doxygen 的版本信息。

```
1.14.0 (cbe58f6237b2238c9af7f51c6b7afb8bbf52c866)
```

### Step 2: 编译 Doxygen 文档

在本项目的根目录下，执行如下命令编译 Doxygen 文档。注意进入到 `docs` 目录下后，**需要选择对应的语言文件夹（如 `zh_SC`(简体中文) 或 `zh_TC`(繁体中文) 等）**。

这里假设编译英文文档。若需要编译其他语言的文档，仅需要将 `en` 替换为对应的语言文件夹即可。

```shell
cd /path/to/MyEngine
git checkout master
cd docs/en
doxygen Doxyfile
```

### Step 3: 查看文档

编译完成后，你可以在例如 `docs/en/html` 目录下找到生成的 HTML 文档。直接打开 `index.html` 文件即可在浏览器中查看。选择其它语言文件夹也是类似的操作。

## 关于如何添加其他语言的文档

> 💡 **Tips:**
>
> 若你想为本项目添加其他语言的文档，欢迎贡献者或用户提交 PR 来添加。
>
> 若你在添加文档的过程中遇到任何问题，欢迎联系我们。

1. 在 `docs` 目录下创建对应的语言文件夹（如法语文件夹 `fr` 等）。
2. 在此文件夹下，复制 `templates` 文件夹中的所有文件（包括 `Doxyfile`）。
3. 编辑 `Doxyfile` 文件，并修改如下内容：
   ```
   PROJECT_BRIEF          = "MyEngine API Manuel de développement"
   OUTPUT_LANGUAGE        = French
   ```
4. 在 `dox` 文件夹下编辑所有 `.dox` 文件并将其翻译成对应的语言。（注：当前所有的 `.dox` 文件均为简体中文文档，你需要根据需要将其翻译成对应的语言。）
5. 完成翻译后，请在你所在的语言文件夹下执行 `doxygen Doxyfile` 命令编译文档即可预览。

