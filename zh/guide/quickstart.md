# 快速开始

## 二进制版本获取

!!! warning "警告" 
    目前暂时未发布正式版本，预计明年早些时候发布。


~~可通过 [Github Release]() 或 [Gitee Release]() 页面获取第三方库共享库。~~

## 源仓库安装

### 环境依赖

使用此项目需要安装如下依赖：

- [SDL](https://github.com/libsdl-org/SDL)
- [SDL_image](https://github.com/libsdl-org/SDL_image)
- [SDL_ttf](https://github.com/libsdl-org/SDL_ttf)
- [SDL_mixer](https://github.com/libsdl-org/SDL_mixer)

### 安装

你可以从 Git 仓库克隆此项目，并使用相应的构建工具配置并编译项目。

!!! info "安装需求"
    在执行此步骤前，你需要安装以下工具以便于后续的安装操作：

    - [CMake](https://cmake.org/download/)
    - [Git](https://git-scm.com/install/)
    
    并且还要根据使用的操作系统，安装对应的编译器：
    
       - MinGW (Windows)
       - MSVC (Windows)
       - GCC/G++ (Linux/MacOS)
       - Clang (Linux/MacOS)

    !!! note 
        对于使用 Linux/MacOS 系统，你可以使用相对应的包管理器进行安装。

        Linux 系统下需根据使用的发行版选择对应的包管理器，通常可能是：`apt` `dnf` `yum` `pacman`；

        MacOS 系统下使用 `choco` 等其它包管理器。
    

1. 使用 Git 克隆项目

   ```shell
   git clone https://github.com/CatIsNotFound/S3GF
   ```
   
   或者使用如下目录克隆项目：

   ```shell
   git clone https://gitee.com/CatIsNotFound/S3GF
   ```

2. 使用 CMake 配置项目

   ```shell
   cd S3GF
   mkdir build ; cd build
   cmake .. -DCMAKE_BUILD_TYPE="Release" -DSDL3_LIB=/path/to/SDL3 -DSDL3_IMAGE_LIB=/path/to/SDL3_image -DSDL3_MIXER_LIB=/path/to/SDL3_mixer -DSDL3_TTF_LIB=/path/to/SDL3_ttf
   ```
   
!!! note "需要注意"   
    需要替换 `SDL3_LIB`, `SDL3_IMAGE_LIB`, `SDL3_TTF_LIB`, `SDL3_MIXER_LIB` 的共享库路径。

3. 编译并安装项目

   ```shell
   cmake --build . --config install
   ```
   
## 最小示例测试

1. 新建 `CMakeLists.txt` 文件，并写入如下内容：

   ```cmake
   cmake_minimum_required(VERSION 3.14)
   project(MyApp)
   
   set(CMAKE_CXX_STANDARD 20)
   set(CMAKE_CXX_STANDARD_REQUIRED ON)
   
   # TODO: Need to modify paths here.
   set(CMAKE_PREFIX_PATH "/path/to/SDL3")
   set(CMAKE_PREFIX_PATH "/path/to/SDL3_image")
   set(CMAKE_PREFIX_PATH "/path/to/SDL3_ttf")
   set(CMAKE_PREFIX_PATH "/path/to/SDL3_mixer")
   set(CMAKE_PREFIX_PATH "/path/to/S3GF")
   
   find_package(SDL3 REQUIRED)
   find_package(SDL3_image REQUIRED)
   find_package(SDL3_ttf REQUIRED)
   find_package(SDL3_mixer REQUIRED)
   
   add_executable(${PROJECT_NAME} 
       main.cpp
   )
   
   target_link_libraries(${PROJECT_NAME} PRIVATE
           SDL3::SDL3
           SDL3_image::SDL3_image
           SDL3_ttf::SDL3_ttf
           SDL3_mixer::SDL3_mixer
           S3GF::S3GF
   )
   ```

2. 编辑 `main.cpp` 文件：

   ```cpp
   #include <S3GF/S3GF>
   using namespace S3GF;
   
   int main() {
       Engine engine("org.example.app", "Hello world", "v1.0.0");
       Window* win = new Window("Hello world!");
       return engine.exec();
   }
   ```

3. 测试并运行整个项目，以命令行为例：

   ```shell
   cd /path/to/YourProject
   mkdir build ; cd build
   cmake ..
   cmake --build .
   ./YourProject
   ```

4. 此时会显示一个完全黑色的窗口，若能正常显示，说明成功了！


