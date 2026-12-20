# Apple Silicon (M 系列) Mac 运行《辐射2》繁体中文版完整指南（基于 fallout2-ce）

本教程适用于拥有 Steam 正版《Fallout 2》的 Apple Silicon (M1/M2/M3/M4) Mac 用户，通过编译支持 FreeType 与 Big5 编码的 fallout2-ce 仓库，在 macOS 原生运行 UPU v34 繁体中文版。

- 适配仓库：morphinewan/fallout2-ce (main)
- 环境要求：macOS（arm64）、Xcode Command Line Tools、Homebrew、CMake

## 第一步：准备基础编译环境

打开终端，安装 Xcode 命令行工具和 CMake：

```bash
xcode-select --install
brew install cmake
```

验证：运行 `cmake --version` 能正常输出版本号。

## 第二步：从 Steam 获取游戏数据文件

由于《Fallout 2》Steam 版默认没有 macOS 客户端，需要通过以下任一方式下载 Windows 版游戏文件，并提取核心数据到 Mac 本地（例如 `~/Games/fallout2/`）：

- 方法 A（推荐，使用 SteamCMD）：在 Mac 上通过 SteamCMD 登录你的账号并指定下载 Windows 平台版本（App ID: 38410）。
- 方法 B（CrossOver / 虚拟机 / Windows 电脑）：在 Windows 环境中下载安装 Steam 版《Fallout 2》，然后把整个安装目录拷贝到 Mac 上。

确保你的游戏根目录（下文以 `~/Games/fallout2` 为例）包含以下核心文件：

- `master.dat`
- `critter.dat`
- `data/` 目录（含声音、过场动画等）
- `fallout2.cfg`

验证：在终端执行 `ls ~/Games/fallout2`，确认 `master.dat` 和 `critter.dat` 都存在。

## 第三步：准备 UPU v34 繁体中文补丁

1. 从 BN13 论坛等渠道下载 UPU (Unofficial Patch Updated) v34 繁体中文补丁，获取里面的 `upu_chinese_traditional.dat`。
2. 将该文件复制到你的游戏根目录，并重命名为 `patch001.dat`：

   ```bash
   cp /你的下载路径/upu_chinese_traditional.dat ~/Games/fallout2/patch001.dat
   ```

   （注：如果游戏根目录下原本没有 `patch000.dat`，也可以命名为 `patch000.dat`。）
3. 编辑 `~/Games/fallout2/fallout2.cfg`，确保 `[system]` 段落下的语言设置为 `cht`：

   ```ini
   [system]
   language=cht
   ```

验证：执行 `grep "language=" ~/Games/fallout2/fallout2.cfg`，确认输出为 `language=cht`，且根目录存在 `patch001.dat`。

## 第四步：克隆并编译 fallout2-ce（main 分支）

1. 克隆仓库并进入目录：

   ```bash
   git clone -b main https://github.com/morphinewan/fallout2-ce.git
   cd fallout2-ce
   ```

2. 配置并编译：

   ```bash
   cmake -B build
   cmake --build build -j$(sysctl -n hw.ncpu)
   ```

如果编译时遇到老版本 zlib 的 `fdopen` 宏冲突报错（`error: expected identifier or '('` 指向 `_stdio.h` 与 `build/_deps/zlib-src/zutil.h`）：
执行下面命令注释掉冲突的宏定义，然后继续编译：

```bash
sed -i '' 's/#        define fdopen(fd,mode) NULL/\/\/ #define fdopen(fd,mode) NULL/' build/_deps/zlib-src/zutil.h
cmake --build build -j$(sysctl -n hw.ncpu)
```

验证：编译完成后，`build/` 目录下会生成 `Fallout II Community Edition.app`。

## 第五步：部署 App 与字体配置

1. 拷贝编译好的 `.app` 到游戏根目录：

   ```bash
   cp -R "build/Fallout II Community Edition.app" ~/Games/fallout2/
   ```

2. 准备 `fonts/cht/` 繁体中文字体目录（当前仓库的 `fonts/` 只包含 `english/` 和 `chs/`，没有 `cht/`，需要手动创建）：

   ```bash
   cp -R fonts ~/Games/fallout2/
   mkdir -p ~/Games/fallout2/fonts/cht
   ```

   字体建议：

   - 推荐使用本地的思源黑体繁体 **`SourceHanSansTC-Regular.otf`**（SIL OFL 开源，标准繁体字形）；本机位于 `/Volumes/FanxiangS770/Developer/fonts/SourceHanSansTC-Regular.otf`，其他机器可从 Adobe Source Han Sans 官方发布页下载。
   - `font1` 搭配已有的 `zpix.ttf` 像素字体，从 `fonts/chs/zpix.ttf` 复制即可。
   - **不建议使用原来的 `font.ttf`**：它实际是 Microsoft YaHei（微软雅黑），属于简体中文字库，虽然能显示部分繁体字，但字形并非繁体规范，且微软字体授权也不适合随项目分发。

   将字体文件复制到 `fonts/cht/`（`/path/to/` 替换成你本机的实际路径）：

   ```bash
   cp /path/to/SourceHanSansTC-Regular.otf ~/Games/fallout2/fonts/cht/
   cp fonts/chs/zpix.ttf ~/Games/fallout2/fonts/cht/
   ```

   创建 `~/Games/fallout2/fonts/cht/font.ini`，内容如下（`font0`~`font4` 的编码均设为 `encoding=BIG5`）：

   ```ini
   [font0]
   maxHeight= 10
   maxWidth= 10
   lineSpacing=0
   wordSpacing=4
   letterSpacing=1
   heightOffset=0
   fileName=SourceHanSansTC-Regular.otf
   warpMode=0
   encoding=BIG5

   [font1]
   maxHeight= 12
   maxWidth= 12
   lineSpacing=1
   wordSpacing=4
   letterSpacing=1
   heightOffset=1
   fileName=zpix.ttf
   warpMode=1
   encoding=BIG5

   [font2]
   maxHeight= 15
   maxWidth= 15
   lineSpacing=1
   wordSpacing=3
   letterSpacing=1
   heightOffset=0
   fileName=SourceHanSansTC-Regular.otf
   warpMode=0
   encoding=BIG5

   [font3]
   maxHeight= 15
   maxWidth= 15
   lineSpacing=1
   wordSpacing=4
   letterSpacing=1
   heightOffset=0
   fileName=SourceHanSansTC-Regular.otf
   warpMode=0
   encoding=BIG5

   [font4]
   maxHeight= 22
   maxWidth= 22
   lineSpacing=1
   wordSpacing=12
   letterSpacing=1
   heightOffset=0
   fileName=SourceHanSansTC-Regular.otf
   warpMode=0
   encoding=BIG5
   ```

3. 清除 macOS 隔离属性并重新做本地 ad-hoc 签名（避免首次启动弹出权限拦截后闪退，特别是游戏放在外接硬盘上时）：

   ```bash
   xattr -cr ~/Games/fallout2/"Fallout II Community Edition.app"
   codesign --force --deep --sign - ~/Games/fallout2/"Fallout II Community Edition.app"
   ```

验证：执行 `ls -la ~/Games/fallout2/fonts/cht/` 确认 `font.ini`、`SourceHanSansTC-Regular.otf` 和 `zpix.ttf` 均存在。

## 第六步：启动游戏

直接双击 `~/Games/fallout2/Fallout II Community Edition.app` 即可启动。

- 如果首次从外接硬盘启动，macOS 会弹出“想访问可移除宗卷上的文件”提示，点击允许即可。
- 如果遇到启动异常或闪退，可以在终端里直接运行可执行文件查看报错：

  ```bash
  cd ~/Games/fallout2
  ./"Fallout II Community Edition.app"/Contents/MacOS/"Fallout II Community Edition"
  ```
