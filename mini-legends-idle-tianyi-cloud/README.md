# Mini Legends Idle：无显卡天翼云电脑更新后打不开

记录日期：2026-12-13。  
已在天翼云电脑 `0caahehb-eSAvFic2IY` 上验证：按下面的有效做法，可以从 Steam 进入游戏。

这次修的是**云电脑里面的 Steam**，不是拿来写这份记录的那台本机。本机有 NVIDIA 显卡，游戏本来就能开，跟这个故障无关。

## 一句话

Steam 版 Mini Legends Idle（Godot 4.4.1 自定义构建）在没有显卡的天翼云电脑上，检测到 OpenGL 不到 3.3 后会改走 ANGLE，但游戏目录里没有 `libEGL.dll` 和 `libGLESv2.dll`，于是启动失败。从 CEF 120.2.7 的 Windows 64 位 minimal 包里只取出这两个文件，放到 `MiniLegendsIdle.exe` 旁边，即可启动。不需要启动选项，不需要管理员，不需要重启。

可转发的原话：

> 这两个是 ANGLE 图形库，给没有显卡的云电脑把游戏画面转成软件渲染用的。从 https://cef-builds.spotifycdn.com/cef_binary_120.2.7+g4bc6a59+chromium-120.0.6099.234_windows64_minimal.tar.bz2 下载，用 7-Zip 打开后进入 Release，只把 libEGL.dll 和 libGLESv2.dll 放到 MiniLegendsIdle.exe 旁边即可。

## 现象

Steam 里启动 Mini Legends Idle，弹出 Godot 的对话框（不是 Unity）：

```text
Unable to initialize video driver
Your video card drivers seem not to support the required OpenGL 3.3 or Direct3D 11 version.
```

黑色命令行窗口里还有：

```text
Godot Engine v4.4.1.stable.custom_build
WARNING: Your video card drivers seem not to support the required OpenGL 3.3 version, switching to ANGLE.
   at: display_server_windows.cpp:6919
ERROR: Can't load EGL dynamic library.
   at: egl_manager.cpp:449
ERROR: Could not initialize ANGLE OpenGL.
   at: display_server_windows.cpp:6946
```

更新前这台云电脑可以进游戏，只是画面发卡。2026-12-13 这次更新之后变成上面的报错。按本文修好之后可以进游戏，画面比更新前顺。

## 云电脑环境

通过本机安装的「天翼云电脑」客户端登录，不是在本机桌面上直接跑游戏。Cursor 跑在本机，进不了云桌面，所以云电脑里的操作是把文件拖进去完成的。

控制台里看到的这台机器：

- 政企版，8 核 32G，系统盘 120GB
- 镜像：「Win10-游戏优化-纯净版」（共享镜像）
- 实例名：`0caahehb-eSAvFic2IY`

进到云电脑里面之后：

- CPU：Intel Xeon Processor (Skylake, IBRS)，8 核 / 8 线程，约 2.99 GHz
- 内存：32GB
- 系统盘：HDD
- 任务管理器性能页没有 GPU
- 设备管理器 → 显示适配器里只有 **Ctyun CVGDOD Controller**

这个适配器是天翼云用来传画面的虚拟显示器。它不提供 OpenGL 3.3，也不提供可用的 Direct3D 11 显卡驱动。8 核 32G 够用，问题不在配置大小。

故障发生时任务管理器里 CPU 一度到过约 97%。那是游戏起不来、窗口还开着的时候截的，**不是**修好之后挂机的占用，不能当成这套修法的 CPU 成本。

这次验证过的游戏目录：

```text
C:\Program Files (x86)\Steam\steamapps\common\Mini Legends Idle
```

换一台云电脑时 Steam 可能装在别的盘。不要写死这条路径。在云电脑的 Steam 里右键游戏 →「管理」→「浏览本地文件」，以打开的文件夹为准。

云电脑上这次更新后的文件（资源管理器）：

- `MiniLegendsIdle.exe`：约 72750 KB，时间 2026/12/13 11:41
- `MiniLegendsIdle.pck`：约 508846 KB

放对文件的标志，是这个文件夹里同时能看到：

- `MiniLegendsIdle.exe`
- `MiniLegendsIdle.pck`
- `libEGL.dll`
- `libGLESv2.dll`

## 本机只是准备文件的地方

写这份记录、下载 DLL 的电脑是另一台机器：ASUS，Intel i5-14600KF，约 32GB 内存，NVIDIA GeForce RTX 5060 Ti（驱动 32.0.15.9636）。本机也装了这个游戏，日志里是 `OpenGL API 3.3.0 NVIDIA 596.36`，能正常开。

本机日志目录（只能用来认出引擎版本，不能当成云电脑的报错现场）：

```text
C:\Users\Administrator\AppData\Roaming\Reysher Games\Mini Legends Idle\logs\
```

本机游戏目录：

```text
D:\Steam\steamapps\common\Mini Legends Idle
```

本机 exe 时间是 2026/12/13 14:51:27。日志里见过游戏版本 0.3.22，随后是 0.3.23。引擎行都是 `Godot Engine v4.4.1.stable.custom_build`。

一开始曾误把本机显卡当成故障现场，是因为命令跑在本机上，本机 Steam 库里也有这个游戏。云电脑里的报错和本机配置无关。

## 原因

游戏是 Godot 4.4.1 的自定义构建，走 compatibility 渲染器。启动时大致是这条路（对照上游 4.4.1 源码；上面的行号是**游戏自己打印出来的**，自定义构建和上游 tag 的行号不一定逐字相同）：

1. `platform/windows/wgl_detect_version.cpp` 里的 `detect_wgl()` 加载 `opengl32.dll`，用 GDI 的 `ChoosePixelFormat`，再尝试建 OpenGL 3.3 context。
2. 版本低于 3.3（内部比较值 30003）时，如果项目打开了 `rendering/gl_compatibility/fallback_to_angle`，`platform/windows/display_server_windows.cpp` 就改走 ANGLE（`opengl3_angle`）。
3. ANGLE 初始化会去 `LoadLibrary` 动态库 `libEGL.dll`。找不到就在 `drivers/gles3/egl_manager.cpp` 报 `Can't load EGL dynamic library`。
4. `platform/windows/gl_manager_windows_angle.cpp` 把 ANGLE 平台类型写成 `EGL_PLATFORM_ANGLE_TYPE_D3D11_ANGLE`，也就是走 Direct3D 11。没有显卡时，这一步落到 Windows 自带的 CPU 软件光栅化（ANGLE 常见会落到 WARP）。云电脑上没有抓到修好之后的成功日志，所以「具体落到 WARP」是推断，不是日志原文。

官方 Godot 4.4.1 / 4.3 / 4.2.2 的 Windows 64 位压缩包把 ANGLE 编进了 exe，里面没有单独的 `libEGL.dll`。Mini Legends Idle 这个自定义构建是启动时自己加载这两个 DLL，Steam 包没带，所以失败。

Godot 维护者 bruvzg 在下面两个 issue 里说明过：需要动态加载 ANGLE 的自定义 / CI 构建，要从 CEF 的 minimal 包里抽出 `libEGL.dll` 和 `libGLESv2.dll`，放到 exe 旁边。

- https://github.com/godotengine/godot/issues/84075
- https://github.com/godotengine/godot/issues/86941
- CEF 构建列表：https://cef-builds.spotifycdn.com/index.html

上游源码（4.4.1-stable）：

- https://github.com/godotengine/godot/blob/4.4.1-stable/platform/windows/wgl_detect_version.cpp
- https://github.com/godotengine/godot/blob/4.4.1-stable/platform/windows/display_server_windows.cpp
- https://github.com/godotengine/godot/blob/4.4.1-stable/drivers/gles3/egl_manager.cpp
- https://github.com/godotengine/godot/blob/4.4.1-stable/platform/windows/gl_manager_windows_angle.cpp

## 有效做法

只复制两个文件，放到游戏 exe 旁边。不要改名。

| 文件 | 大小 |
| --- | --- |
| `libEGL.dll` | 469504 字节（约 459 KB） |
| `libGLESv2.dll` | 7774720 字节（约 7.4 MB） |

它们是 ANGLE 的图形库，不是游戏补丁，也不是天翼云驱动。ANGLE 把 OpenGL ES 转到 Direct3D。没有独立显卡时，画面可以由 CPU 上的软件渲染画出来。

依赖关系（当时在本机看过导入表）：

- `libEGL.dll` 只依赖 `KERNEL32.dll`
- `libGLESv2.dll` 依赖 `USER32.dll`、`KERNEL32.dll`、`dxgi.dll`、`GDI32.dll`

不依赖 `libcef.dll`。不要把 CEF 包里的其他文件拷进游戏目录。

### 下载

列表页：

https://cef-builds.spotifycdn.com/index.html

这次实际用的包（Windows 64 位 minimal，CEF 120.2.7，Chromium 120.0.6099.234）：

https://cef-builds.spotifycdn.com/cef_binary_120.2.7+g4bc6a59+chromium-120.0.6099.234_windows64_minimal.tar.bz2

用 7-Zip 打开，路径是：

```text
cef_binary_120.2.7+g4bc6a59+chromium-120.0.6099.234_windows64_minimal/Release/libEGL.dll
cef_binary_120.2.7+g4bc6a59+chromium-120.0.6099.234_windows64_minimal/Release/libGLESv2.dll
```

只取这两个。

注意：2026-12 前后的 CEF 156 minimal 里已经没有这两个 DLL（包里常见的是 `d3dcompiler_47.dll`）。不要下「最新 CEF」来找它们。120.2.7 这份还有。

本机当时把抽出来的文件放在：

```text
C:\Users\Administrator\Desktop\MiniLegends-软件渲染\拖进游戏目录\libEGL.dll
C:\Users\Administrator\Desktop\MiniLegends-软件渲染\拖进游戏目录\libGLESv2.dll
```

这是准备文件的暂存位置。别人不要来这台电脑拿文件，按上面的 CEF 链接自己下。本仓库也不附带这两个 DLL。

### 云电脑上怎么放

1. 用「天翼云电脑」登录那台没有显卡的云电脑。
2. 在云电脑里打开 Steam，右键 Mini Legends Idle，选「管理」→「浏览本地文件」。
3. 把 `libEGL.dll` 和 `libGLESv2.dll` 放进这个文件夹，和 `MiniLegendsIdle.exe` 在一起。
4. 从 Steam 重新启动游戏。

不需要 Steam 启动选项，不需要管理员，不需要重启云电脑。

## 试过但没有修好的做法

下面这些在这台云电脑上没有解决启动问题。换机器时不要先做。

### 1. 把 Mesa 的 OpenGL DLL 放进游戏目录

用过的包是 pal1000 的 Mesa 26.2.5 MSVC 构建：

https://github.com/pal1000/mesa-dist-win/releases/download/26.2.5/mesa3d-26.2.5-release-msvc.7z

从国内直连 GitHub 大约只有几十 KB/s。当时能较快下完的镜像是：

https://ghfast.top/https://github.com/pal1000/mesa-dist-win/releases/download/26.2.5/mesa3d-26.2.5-release-msvc.7z

`mirror.ghproxy.com` 超时，`kkgithub.com` TLS 失败。`gh-proxy.com` 也能加速 GitHub。CEF 那个包在 Spotify 的 CDN 上，不需要套 GitHub 镜像。

压缩包里用到的是：

```text
x64\opengl32.dll          139264 字节，文件时间 2026-10-28
x64\libgallium_wgl.dll    61880320 字节
```

另外还放了一个 **0 字节** 的 `MiniLegendsIdle.exe.local`。这个空文件是 Windows 的 DLL 重定向标记，用来让 exe 优先加载同目录的 `opengl32.dll`。Godot 的 exe 带有 manifest，`.local` 经常不起作用。0 字节是故意的，不是下载坏了。

Steam 启动选项曾设成：

```text
cmd /c "set GALLIUM_DRIVER=llvmpipe && %command%"
```

云电脑游戏目录的截图确认这三个文件已经在 `MiniLegendsIdle.exe` 旁边。游戏仍然打印 OpenGL 不到 3.3、改走 ANGLE，然后因为没有 `libEGL.dll` 失败。

原因大致是：

- Godot 这条检测要的是「本机 OpenGL 能不能给出 3.3」。虚拟显示器上 context 建不起来时，版本会停在 0，于是直接切 ANGLE。
- Mesa 的 `opengl32.dll` 只是入口，真正的实现在同目录的 `libgallium_wgl.dll`。按完整路径单独加载 `opengl32.dll` 会得到 Windows 错误 126（找不到模块），除非先把 DLL 搜索目录指到它所在的文件夹。游戏目录里两个文件都在，这一条本身不是最后的失败点。
- Mesa 自己也带 `libEGL.dll` / `libGLESv2.dll`，但那是 Mesa 的 EGL，不提供 Godot 要的 `EGL_ANGLE_platform_angle`。不能拿来代替 CEF 里的 ANGLE DLL。
- 后来的 26.2.6 包有人反映不再带 OpenGL DLL。26.2.8 当时已经存在，没有改用。这次没有靠 Mesa 修好，新机器不用再试这一条。

本机暂存目录里可能还留着 `opengl32.dll`、`libgallium_wgl.dll`、`MiniLegendsIdle.exe.local`。那是试验品。拖进新云电脑时不要带上。

### 2. 用管理员脚本改系统 OpenGL 驱动

还写过一个需要管理员运行的 bat。它会：

- 把游戏目录里的 `libgallium_wgl.dll` 复制成 `C:\Windows\System32\mesadrv.dll`
- 写入注册表 `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\OpenGLDrivers\MSOGL`（`DLL=mesadrv.dll`，`DriverVersion=1`，`Flags=1`，`Version=2`）
- 删掉游戏目录里的 `opengl32.dll` 和 `MiniLegendsIdle.exe.local`

随后的截图里，游戏目录仍然有 `opengl32.dll` 和 `MiniLegendsIdle.exe.local`，报错仍是 `Can't load EGL dynamic library`。这次启动成功没有靠这个脚本。不要在新的云电脑上运行它，避免改系统的 OpenGL 驱动注册。

本机脚本位置（不要再拿去云电脑执行）：

```text
C:\Users\Administrator\Desktop\MiniLegends-软件渲染\在云电脑里右键管理员运行.bat
```

### 3. 从官方 Godot 压缩包里找 DLL

下过 Godot 4.4.1、4.3、4.2.2 的 Windows 64 位包，里面没有单独的 `libEGL.dll`。官方包把 ANGLE 静态链进 exe，帮不上这个自定义构建。

## 画面为什么变顺，CPU 有没有变多

OpenGL 是一套图形接口，和 Direct3D 一类，不是显卡本身。

这台云电脑更新前就没有 GPU。更新前能开，是虚拟显示器上那条很弱的 OpenGL 在画；更新后 Godot 发现不够 3.3，改走 ANGLE → Direct3D 11。没有显卡时，这条路用 CPU 做软件渲染。所以：

- 不是把原来 GPU 的工作搬到 CPU。之前也没有 GPU，绘制本来就在 CPU 上。
- 更顺，是渲染路径从「虚拟显示器上很弱的 OpenGL」换成了「ANGLE / Direct3D 的软件渲染」，不是突然多了一块显卡。

CPU 占用没有做更新前 / 修好后的对比测量。不能回答具体增加了还是减少了。若帧率比以前高，CPU 有可能略高一点；也可能差不多。不要把故障现场那张约 97% 的截图当成挂机时的占用。

## 换一台无显卡云电脑

1. 下载 CEF 120.2.7 Windows 64 位 minimal（链接见上）。
2. 7-Zip 打开，进入 `Release`，只取出 `libEGL.dll` 和 `libGLESv2.dll`。
3. 登录云电脑，Steam → 右键 Mini Legends Idle → 管理 → 浏览本地文件。
4. 把这两个 DLL 粘贴到该文件夹。
5. 从 Steam 启动游戏。

不要加 `GALLIUM_DRIVER=llvmpipe` 启动选项，不要运行改 `System32` 的脚本，不要放入 Mesa 的 `opengl32.dll`。

## 路径

| 是什么 | 路径 |
| --- | --- |
| 云电脑游戏目录（这台机器；别的机器以 Steam「浏览本地文件」为准） | `C:\Program Files (x86)\Steam\steamapps\common\Mini Legends Idle` |
| 本机暂存，准备拖进云电脑的 DLL | `C:\Users\Administrator\Desktop\MiniLegends-软件渲染\拖进游戏目录` |
| 本机一份给自己看的短记录 | `C:\Users\Administrator\Desktop\MiniLegends-软件渲染\解决方法.txt` |
| 本机游戏目录（有显卡，不是故障现场） | `D:\Steam\steamapps\common\Mini Legends Idle` |
| 本机游戏日志（用来确认是 Godot 4.4.1） | `C:\Users\Administrator\AppData\Roaming\Reysher Games\Mini Legends Idle\logs\` |
| CEF 包内要取出的文件 | `..._windows64_minimal/Release/libEGL.dll` 和 `libGLESv2.dll` |
| Mesa 包内试过的文件（不要再用） | `x64\opengl32.dll`、`x64\libgallium_wgl.dll` |

## 链接

- 游戏商店页：https://store.steampowered.com/app/5449680/Mini_Legends_Idle/
- CEF 构建列表：https://cef-builds.spotifycdn.com/index.html
- 本次使用的 CEF 120.2.7 minimal：https://cef-builds.spotifycdn.com/cef_binary_120.2.7+g4bc6a59+chromium-120.0.6099.234_windows64_minimal.tar.bz2
- Godot issue 84075：https://github.com/godotengine/godot/issues/84075
- Godot issue 86941：https://github.com/godotengine/godot/issues/86941
- 试过但未修好的 Mesa 26.2.5：https://github.com/pal1000/mesa-dist-win/releases/tag/26.2.5
- 天翼云「无 GPU 云电脑」说明：https://www.ctyun.cn/document/10027004/10027712
