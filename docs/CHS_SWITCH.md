# 中文版 Switch 构建（Fallout 1 CE）

这个源码树 = **ryandeering/fallout-ce-switch**（Switch 移植层） + **freanocank/fallout1-ce-chs-localized**（中文渲染引擎与 GBK 汉化文本）。

## 已经做了什么

- 以 Switch 移植版为主干，把汉化版相对上游 `alexbatalov/fallout1-ce` 的改动逐文件合并进来，共 15 个文件；
- 新增汉化引擎文件：`src/game/freetype_manager.{cc,h}`（FreeType 字体管理）、`src/xfile.{cc,h}`、`src/dfile.{cc,h}`、`src/file_find.{cc,h}`（带 GBK/zlib 的文件层）；
- `src/game/game.cc` 里保留汉化版的初始化顺序：`FtFontsInit()` → `text_add_manager(&gFtFontManager)`，同时保留 Switch 版的 `diagnostics_mark_load_phase()` 调用；
- 换行/行高相关的改动（`gdialog.cc`、`inventry.cc`、`loadsave.cc`、`editor.cc`、`display.cc`、`select.cc`、`wordwrap.*`、`text.*`）已合并；
- 依赖处理：FreeType 与 zlib 直接用 devkitPro portlib 里现成的 `libfreetype.a` / `libz.a`；iconv 用 `third_party/iconv` 的 FetchContent 下载（改成压缩包 URL，容器里不需要 git）；
- `localization/` 下带全部 GBK 汉化文本（696 个文件），`sd-card-payload/` 是已经整理成游戏目录结构、可直接拷进 SD 卡的那一份。

## 还没做的（重要）

**没有编译过，也没有实机测试。** 这台机器上没有 devkitPro/交叉编译器，所以这份代码只是"合并完成"，第一次编译大概率还要修几处错误。请按下面的方式编译，把报错发出来。

## 编译方式 A：GitHub Actions（推荐，不用装环境）

1. 在 GitHub 新建一个仓库，把本目录（`fallout1-ce-switch-chs/`）推上去；
2. 仓库里已经带好 `.github/workflows/chs-build.yml`，推上去会自动跑，也可以在 Actions 页面手动 `Run workflow`；
3. 跑完在 Actions 的 artifact 里下载 `fallout-ce-chs-nro`，里面是 `fallout-ce.nro`。

工作流用的是 `devkitpro/devkita64:latest` 容器，命令等价于：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain/switch.cmake -DNX=ON
cmake --build build -j$(nproc)
```

## 编译方式 B：本地 devkitPro

装 devkitPro（Windows 用 msys2 版）+ `switch-sdl2 switch-freetype switch-zlib` 这些包，然后同样两条 cmake 命令。产物是 `build/fallout-ce.nro`。

## 拷到 SD 卡

```text
sdmc:/
├─ switch/
│  ├─ fallout-ce.nro                  ← 编译产物
│  └─ fallout1/                       ← 游戏目录（名字固定，代码里写死了）
│     ├─ master.dat                   ← 从 GOG 的 "Fallout 1 English" 里拿
│     ├─ critter.dat                  ← 同上
│     ├─ data/text/english/           ← 用本包 sd-card-payload/data/text/english
│     │  ├─ dialog/  game/  cuts/     ← 汉化文本（GBK）
│     ├─ fonts/chs/                   ← 必须另外从汉化 Windows 包里拿
│     │  ├─ font.ini
│     │  └─ *.ttf / 字体文件
│     ├─ fallout.cfg
│     └─ f1_res.ini                   ← 分辨率，见下
│  └─ ...
```

要点：

- 程序启动时会 `chdir` 到 `sdmc:/switch/fallout1/`（找不到 `master.dat` 就退到 `sdmc:/fallout1/`），字体路径 `fonts/chs/font.ini` 是相对这个目录的；
- `fonts/` 和 `data/text/english/` 都可以直接从汉化版 Windows 包 `fallout1-ce-chs-gbk.zip` 里解压（本包只带了文本，没有带字体，避免字体版权问题）；
- `f1_res.ini` 建议：

```ini
[MAIN]
SCR_WIDTH=1708
SCR_HEIGHT=960
SCALE_2X=1
```

## 已知风险（第一次编译可能踩到的）

1. `iconv` 在 devkitA64 下能否编过不确定：libiconv 的 CMake 会做若干 `try_compile` 探测，交叉编译时可能失败；真失败就把 `third_party/iconv` 换成静态库或改用 portlib 里的 iconv；
2. 汉化引擎把字体渲染从原来的位图字体换成了 FreeType，Switch 版的 `svga.cc` 缩放/触摸坐标是另一套实现，可能出现文字大小或点击错位；
3. 中文字体文件比较大，Switch 内存有限，加载失败会直接退回英文（`fonts/chs/font.ini` 缺失时引擎会怎么处理需要实测）；
4. 汉化文本是 GBK，`data/text/english/` 里混入 UTF-8 文件会乱码。

## 来源

- 引擎：https://github.com/alexbatalov/fallout1-ce
- Switch 移植：https://github.com/ryandeering/fallout-ce-switch
- 汉化：https://github.com/yurikaka/fallout1-ce-chs 、https://github.com/freanocank/fallout1-ce-chs-localized
- 引擎代码遵循 Sustainable Use License；《辐射1》游戏数据版权归 Interplay / Bethesda，需要自备正版数据。
