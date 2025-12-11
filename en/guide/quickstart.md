# Quick Start

## Getting Binary Version

!!! warning "Warning" 
    Currently, no official version has been released yet. It is expected to be released early next year.

~~You can obtain the third-party library shared libraries through [Github Release]() or [Gitee Release]() pages.~~

## Source Repository Installation

### Environment Dependencies

To use this library, you need to install the following dependencies:

- [SDL](https://github.com/libsdl-org/SDL)
- [SDL_image](https://github.com/libsdl-org/SDL_image)
- [SDL_ttf](https://github.com/libsdl-org/SDL_ttf)
- [SDL_mixer](https://github.com/libsdl-org/SDL_mixer)

### Installation

You can clone this project from the Git repository and configure and compile the project using the corresponding build tool.

!!! info "Installation Requirements"
    Before performing this step, you need to install the following tools to facilitate subsequent installation operations:
    
    - [CMake](https://cmake.org/download/)
    - [Git](https://git-scm.com/install/)

    In addition, according to the operating system used, install the corresponding compiler:
    
       - MinGW (Windows)
       - MSVC (Windows)
       - GCC/G++ (Linux/MacOS)
       - Clang (Linux/MacOS)
    
    !!! note 
        For Linux/MacOS systems, you can use the corresponding package manager for installation.
        
        Under Linux system, you need to select the corresponding package manager  according to the distribution version used. Usually, it may be: `apt`,  `dnf`,  `yum`,  `pacman`;
        
        Under MacOS system, you can use other package managers such as `choco`.


1. Clone the project using Git

   ```shell
   git clone https://github.com/CatIsNotFound/S3GF
   ```
   
   Or clone the project using the following URL:

   ```shell
   git clone https://gitee.com/CatIsNotFound/S3GF
   ```

2. Configure the project using CMake

   ```shell
   cd S3GF
   mkdir build ; cd build
   cmake .. -DCMAKE_BUILD_TYPE="Release" -DSDL3_LIB=/path/to/SDL3 -DSDL3_IMAGE_LIB=/path/to/SDL3_image -DSDL3_MIXER_LIB=/path/to/SDL3_mixer -DSDL3_TTF_LIB=/path/to/SDL3_ttf
   ```
   
!!! note "Note"
    You need to replace the shared library paths for `SDL3_LIB`, `SDL3_IMAGE_LIB`, `SDL3_TTF_LIB`, and `SDL3_MIXER_LIB`.

3. Compile and install the project

   ```shell
   cmake --build . --config install
   ```
   
## Minimal Example Test

You can clone this project from the Git repository and use the corresponding build tool to configure and compile the project.

!!! note "Requirements"
    Before performing this step, you need to install the following tools to facilitate subsequent installation operations:

1. Create a new `CMakeLists.txt` file and write the following content:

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

2. Edit the `main.cpp` file:

   ```cpp
   #include <S3GF/S3GF>
   using namespace S3GF;
   
   int main() {
       Engine engine("org.example.app", "Hello world", "v1.0.0");
       Window* win = new Window("Hello world!");
       return engine.exec();
   }
   ```

3. Test and run the entire project, for example using the command line:

   ```shell
   cd /path/to/YourProject
   mkdir build ; cd build
   cmake ..
   cmake --build .
   ./YourProject
   ```

4. A completely black window will be displayed. If it displays normally, it means you have succeeded!
