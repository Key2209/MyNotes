# Linux命令 

## APT软件包

###  更新软件包列表（获取最新的软件源信息）

```
sudo apt update
```

> 这条命令会从配置的软件源服务器上**下载最新的软件包索引**，但**不会升级已安装的软件**。

------

###  升级已安装的软件包（根据更新后的列表升级）

```
sudo apt upgrade
```

> 将**当前已安装的软件包升级到最新版本**，但**不会删除旧包或安装新依赖**。

安装多个软件包：

```
sudo apt install 包1 包2 包3
```

#### 卸载软件 **并删除配置文件**：

```
sudo apt purge 包名
```









## 编译

##### 编译单个 C 文件：

```
gcc hello.c -o hello
```

- `hello.c`：源代码文件
- `-o hello`：指定输出的可执行文件名为 `hello`
- 运行：`./hello`



1. 创建一个构建目录并运行 CMake：

```
mkdir build
cd build
cmake ..
make
```

- `cmake ..`：根据上级目录的 `CMakeLists.txt`生成 Makefile（在 build 目录里）
- `make`：根据生成的 Makefile 编译程序
- `make -j$(nproc) `  用所有 CPU 核心并行编译，加快速度





## CMake

### 简单示例

```cmake
cmake_minimum_required(VERSION 3.0)#指定最低cmake版本
project(CALC)#工程名称
add_executable(app add.c div.c main.c mult.c sub.c)#可执行文件名称 源文件名称

```



在上面的例子中一共提供了5个源文件，假设这五个源文件需要反复被使用，每次都直接将它们的名字写出来确实是很麻烦，此时我们就需要定义一个变量，将文件名对应的字符串存储起来，在cmake里定义变量需要使用set

``` cmake
# 方式1: 各个源文件之间使用空格间隔
# set(SRC_LIST add.c  div.c   main.c  mult.c  sub.c)

# 方式2: 各个源文件之间使用分号 ; 间隔
set(SRC_LIST add.c;div.c;main.c;mult.c;sub.c)
add_executable(app  ${SRC_LIST})

```





在 CMake 中使用aux_source_directory 命令可以查找某个路径下的所有源文件，命令格式为：

```cmake
#aux_source_directory(<dir> <variable>)


cmake_minimum_required(VERSION 3.0)
project(CALC)
include_directories(${PROJECT_SOURCE_DIR}/include)
# 搜索 src 目录下的源文件
aux_source_directory(${CMAKE_CURRENT_SOURCE_DIR}/src SRC_LIST)
add_executable(app  ${SRC_LIST})



```

### 头文件路径

```
include_directories(${PROJECT_SOURCE_DIR}/include)
```

这样 `#include "foo.h"` 时，编译器会去 `include/` 找。





# Git

## 将最新的 main 分支合并到你的分支 

### 1. **在处理冲突前，先确认本地修改已暂存或记录，避免意外丢失** 

```Bash
# 查看当前修改状态（确保没有未追踪的重要文件）
git status
# 若有未提交的修改，先暂存
git add .
git commit -m "你的修改"
# 若需要临时保存修改（推荐，尤其修改较多时）
git stash save "暂存本地修改：解决冲突前"  
# 用stash临时存储，避免冲突时丢失
```

### 2.  **先确保你在你的分支 ** 

```bash
git checkout hwl
```

### 3. **拉取远程最新代码（获取冲突源）**

```bash
# 拉取远程main分支的最新代码（不自动合并，仅获取数据）
git fetch origin main
```

为什么用`fetch`而不是`pull`？`pull = fetch + merge`，直接`pull`可能在有本地修改时强制触发冲突，而`fetch`先获取远程数据，让我们主动控制合并时机，更安全。

### 4.**将远程最新代码合并到本地分支，此时会触发冲突提示**

```Bash
#将远程的 main 分支合并到我当前所在的分支,把 origin/main 合并到 hwl
git merge origin/main
```

# ESP32IDF

### 串口相关

```cmd
ls /dev/ttyUSB*

//USB转串口设备
ls /dev/ttyACM*


//添加串口读写权限
sudo chmod a+rw /dev/ttyUSB0


//永久为用户添加串口权限 要重启
sudo usermod -aG dialout username
```



### idf.py常用命令

| 功能             | 命令                                                    | 备注                                                |
| ---------------- | ------------------------------------------------------- | --------------------------------------------------- |
| 创建新工程       | `idf.py create-project <project name>`                  | `<project name>` 为项目名称                         |
| 创建新组件       | `idf.py -C components create-component {componentName}` | `{componentName}` 为组件名称                        |
| 选择目标芯片     | `idf.py set-target <target>`                            | `<target>` 为芯片型号，不输入参数会列出所有可用型号 |
| 启动图形配置工具 | `idf.py menuconfig`                                     | 配置项目的菜单选项                                  |
| 构建工程         | `idf.py build`                                          | 编译生成固件                                        |
| 清除构建输出     | `idf.py clean`                                          | 清除中间文件                                        |
| 删除所有构建内容 | `idf.py fullclean`                                      | 清除所有生成的文件                                  |
| 烧录工程         | `idf.py -p /dev/ttyUSB0 flash`                          | `/dev/ttyUSB0` 为目标串口，根据实际情况修改         |
| 打开串口监视器   | `idf.py -p /dev/ttyUSB0 monitor`                        | `/dev/ttyUSB0` 为目标串口，根据实际情况修改         |
| 构建、烧录并监视 | `idf.py -p /dev/ttyUSB0 flash monitor`                  | `/dev/ttyUSB0` 为目标串口，根据实际情况修改         |
| 打开文档         | `idf.py docs`                                           |                                                     |



### 头文件无法跳转，没有代码提示

**问题**：

>我们使用VS Code打开ESP32项目，有时我们的代码头文件无法跳转，写代码没有代码提示。

无法跳转：
![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129231028.png)
无有效代码提示：

![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129232435.png)

**解决方案**：

先编译代码：

![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129231103.png)

然后找到`build`下的`compile_commands.json`文件：

![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129231253.png)

右键复制绝对路径：
![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129231616.png)

然后打开命令面板：

![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129231412.png)

找到这一项：
![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129231444.png)

将绝对路径复制到编译命令：
![](D:\esp32\ESP32-Guide\docs\docs\guide\00.常见问题及解决方案\attachments\20240129231711.png)


然后就能正常跳转到源码了





### 文件管理

#### 自己添加文件

在 `main/a/` 里新建两个文件，例如：

```
main/
 ├── a/
 │   ├── bsp_lcd.c      // 源文件，放实现
 │   └── bsp_lcd.h      // 头文件，放声明
 ├── main.c             // 入口
```

你在 `main/CMakeLists.txt` 里，不用一个个写 `.c`，而是直接把整个 `a` 文件夹里的源文件都加进去。

例子：

```
idf_component_register(
    SRCS 
        "main.c"
        "a/bsp_lcd.c"
        "a/ui.c"
        "a/xxx.c"
    INCLUDE_DIRS 
        "."
        "a"
)
```

如果文件比较多，可以用 **GLOB_RECURSE** 自动把 `a` 里面的 `.c` 全部包含进来：

```
file(GLOB_RECURSE SOURCES "a/*.c")

idf_component_register(
    SRCS "main.c" ${SOURCES}
    INCLUDE_DIRS "." "a"
)
```

![image-20251118145948228](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251118145948228.png)





#### 自己添加组件

目录结构应该像这样：

```
project/
 ├── main/
 │   ├── main.c
 │   └── CMakeLists.txt
 ├── a/
 │   ├── CMakeLists.txt
 │   ├── idf_component.yml
 │   ├── bsp_lcd.c
 │   ├── bsp_lcd.h
 │   └── ...
 └── CMakeLists.txt   (顶层)
```

然后 `a/CMakeLists.txt` 里面写：

```
idf_component_register(
    SRCS "bsp_lcd.c" "ui.c"  # a 目录下的源文件
    INCLUDE_DIRS "."
)
```

这样 ESP-IDF 会自动把 `a/` 当作一个组件。
 在 `main.c` 里直接 `#include "bsp_lcd.h"` 就能用了。
 你不用在 `main/CMakeLists.txt` 里再写 `a/bsp_lcd.c` 了。







### LVGL

你现在的报错，都是 **LVGL 类型（`lv_obj_t`, `lv_anim_t` 等）和标准整型（`int32_t`）没找到**。

这通常 **不是 SquareLine Studio 配置问题**，而是导出的代码缺少必要的 `#include`。
 SquareLine 生成的 `ui_helpers.h`、`ui_helpers.c` 并不会自动把 `lvgl.h` 和 `stdint.h` 包进来。

------

### 🚑 修复方案

在 `ui_helpers.h` 的最上面，手动加上这两个头文件：

```
#ifndef UI_HELPERS_H
#define UI_HELPERS_H

#include "lvgl.h"      // 提供 lv_obj_t, lv_anim_t 等 LVGL 的类型和 API
#include <stdint.h>    // 提供 int32_t, uint32_t 等标准整数类型
```





# ESP32工程

## 创建工程

1. 先激活环境：

   ![image-20251118130322719](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251118130322719.png)

   



2. 输入命令创建工程：

   ![image-20251118130445541](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251118130445541.png)

3. 设置目标芯片：

   在终端中使用`idf.py set-target esp32`命令设定目标芯片为ESP32.

   编译下载监视：`idf.py -p /dev/ttyUSB0 build flash monitor`

   



## IDF项目目录

esp-idf的标准目录如下所示：

```
- myProject/
             - CMakeLists.txt
             - sdkconfig
             - components/ - component1/ - CMakeLists.txt
                                         - Kconfig
                                         - src1.c
                           - component2/ - CMakeLists.txt
                                         - Kconfig
                                         - src1.c
                                         - include/ - component2.h
             - main/       - CMakeLists.txt
                           - src1.c
                           - src2.c
             - build/
```



- `CMakeLists.txt` 文件，这是 CMake 用于学习如何构建项目的主要文件，可以在这个文件中设置项目全局的 CMake 变量。顶层项目 CMakeLists.txt 文件会导入/tools/cmake/project.cmake 文件，由它负责实现构建系统的其余部分。该文件最后会设置项目的名称，并定义该项目。
- `sdkconfig` 项目配置文件，执行 idf.py menuconfig 时会创建或更新此文件，文件中保存了项目中所有组件（包括 ESP-IDF 本身）的配置信息。 sdkconfig 文件可能会也可能不会被添加到项目的源码管理系统中。
- 可选的 `components` 目录中包含了项目的部分自定义组件，并不是每个项目都需要这种自定义组件，但它有助于构建可复用的代码或者导入第三方（不属于 ESP-IDF）的组件。或者，您也可以在顶层 CMakeLists.txt 中设置 EXTRA_COMPONENT_DIRS 变量以查找其他指定位置处的组件。有关详细信息，请参阅 重命名 main 组件。如果项目中源文件较多，建议将其归于组件中，而不是全部放在 “main” 中
- `main` 目录是一个特殊的组件，它包含项目本身的源代码。”main” 是默认名称，CMake 变量 COMPONENT_DIRS 默认包含此组件，但您可以修改此变量。
- `build` 目录是存放构建输出的地方，如果没有此目录，idf.py 会自动创建。CMake 会配置项目，并在此目录下生成临时的构建文件。随后，在主构建进程的运行期间，该目录还会保存临时目标文件、库文件以及最终输出的二进制文件。此目录通常不会添加到项目的源码管理系统中，也不会随项目源码一同发布。

### 项目 CMakeList.txt 文件

```
cmake_minimum_required(VERSION 3.16)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(test)
```

> `cmake_minimum_required(VERSION 3.5)` 必须放在 CMakeLists.txt 文件的第一行，它会告诉 CMake 构建该项目所需要的最小版本号。ESP-IDF 支持 CMake 3.5 或更高的版本。 `include($ENV{IDF_PATH}/tools/cmake/project.cmake)` 会导入 CMake 的其余功能来完成配置项目、检索组件等任务。 `project(test)` 会创建项目本身，括号内容作为项目名称。

### 组件 CMakeList.txt 文件



组件是 COMPONENT_DIRS 列表中的任何目录。此列表中的目录可以是组件自身（即包含 CMakeLists.txt 文件的目录），也可以是子目录为组件的顶级目录，例如`$ENV{PROJECT_DIR}/components`

构建 或 编译 时，ESP-IDF 搜索所有待构建的组件的顺序为`COMPONENT_DIRS` 指定的顺序依次进行。
因此，在默认情况下：

1. 搜索 ESP-IDF 内部组件（`$ENV{IDF_PATH}/components`）
2. 搜索 `EXTRA_COMPONENT_DIRS` 中的组件
3. 搜索项目组件（`$ENV{PROJECT_DIR}/components`）

> **注意** : 如果这些目录中的两个或者多个包含具有相同名字的组件，则使用 **搜索到的最后一个** 位置的组件。这就允许将组件复制到项目目录中再修改以覆盖 ESP-IDF 组件。

组件的最小的CMakeList.txt文件只有一句:

```
idf_component_register(SRCS "my_component.c"
                    INCLUDE_DIRS "include")
```



- `SRCS` 是源文件列表（*.c、*.cpp、*.cc、*.S），里面所有的源文件都将会编译进组件库中。
- `INCLUDE_DIRS` 是目录列表，里面的路径会被添加到所有需要该组件的组件（包括 main 组件）全局 include 搜索路径中。

除此之外，还有很多非必须的参数:

- `REQUIRES` 声明组件的public依赖，可供其他依赖者访问
- `PRIV_REQUIRES`声明private依赖，只能被当前组件访问。

![image-20251118131314972](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251118131314972.png)

## 组件管理器





1. 官方组件库：[ESP Component Registry](https://components.espressif.com/)

   ![image-20251118132349913](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251118132349913.png)

   

2. 终端添加组件：

   输入命令会添加依赖，在编译的时候会下载

   

   ![image-20251118132702045](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251118132702045.png)

   ![image-20251118132918733](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251118132918733.png)

3. 去找组件文档查看如何使用

   
