仓库中已经编好了，要自己编译参考下面步骤

先下载mingw x86_64-13.2.0-release-win32-seh-msvcrt-rt_v11-rev0.7z
https://github.com/ThisisGame/openh264/releases/tag/v2.3.1

解压
添加bin到环境变量path
C:\Users\captainchen\Downloads\x86_64-13.2.0-release-win32-seh-msvcrt-rt_v11-rev0\mingw64\bin

然后打开vs2022的x64开发者命令行程序 x64 Native Tools Command Prompt for VS 2022
切换到项目目录，执行命令 `make OS=msvc`

就会编译lib和dll到项目目录



