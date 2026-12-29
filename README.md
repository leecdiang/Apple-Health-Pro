<p align="center">
  <img src="icon.png" width="96" height="96" alt="Apple Health Pro">
</p>

<h1 align="center">Apple Health Pro</h1>

<p align="center">把 iPhone「健康」导出的 ZIP 按来源、日期和指标整理成 CSV 或 JSONL。数据留在本机。</p>
<p align="center">
  <a href="https://github.com/leecdiang/Apple-Health-Pro/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/leecdiang/Apple-Health-Pro?style=flat-square&amp;label=%E7%89%88%E6%9C%AC&amp;color=d9485f"></a>
</p>
<p align="center">
  <strong><a href="#下载">下载安装包</a></strong> ·
  <a href="docs/cli.md">命令行手册</a> ·
  <a href="CHANGELOG.md">更新记录</a> ·
  <a href="#english">English</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/healthpro-dark.jpg">
    <img src="docs/images/healthpro-light.jpg" width="690" alt="Apple Health Pro 的来源筛选、日期范围和导出面板">
  </picture>
</p>

## 下载

[v8.9.1](https://github.com/leecdiang/Apple-Health-Pro/releases/tag/v8.9.1) 提供桌面版和独立命令行工具。桌面版导出 CSV，命令行还支持 JSONL。两者都无需另装 Python 或 Qt。

| 平台 | 桌面版 | 命令行 |
| --- | --- | --- |
| macOS · Apple Silicon | [DMG](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro_v8.9.1_macOS_AppleSilicon.dmg) | [tar.gz](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_macOS_AppleSilicon.tar.gz) |
| macOS · Intel | [DMG](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro_v8.9.1_macOS_Intel.dmg) | [tar.gz](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_macOS_Intel.tar.gz) |
| Windows x64 | [安装程序](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro_Setup_v8.9.1.exe) | [EXE](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_Windows.exe) |
| Linux x86_64 | [deb](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/healthpro_8.9.1_amd64.deb) · [AppImage](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro-8.9.1-x86_64.AppImage) | [tar.gz](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_Linux.tar.gz) |

[SHA-256 校验文件](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/SHA256SUMS.txt) · macOS 版使用临时签名，尚未通过 Apple 公证。

[最新版](https://github.com/leecdiang/Apple-Health-Pro/releases/latest) · [全部版本](https://github.com/leecdiang/Apple-Health-Pro/releases)

## 第一次导出

1. 在 iPhone 的「健康」中点头像，选择「导出所有健康数据」。把 ZIP 保存到电脑，无需解压。
2. 将 ZIP 拖进 Apple Health Pro。扫描完成后，勾选要保留的来源。
3. 选择日期和输出文件夹。起止两天都算在内，日期按每条记录开始时的原始时区计算。跨午夜的记录归在开始那天。
4. 点「导出 CSV」，再点「打开结果文件夹」。每次导出都有单独的目录，里面有 CSV 和清单 `export_manifest.json`。

想先看效果，可以用「文件 → 载入演示数据」。截图用的是内置的 217 条合成记录。

<details>
<summary>查看导出结果、深浅色界面和常见问题</summary>

![导出完成后的记录数量和多来源提示](docs/images/healthpro-export.jpg)

[浅色界面](docs/images/healthpro-light.jpg) · [深色界面](docs/images/healthpro-dark.jpg)

应用默认跟随系统外观，右上角可切换深浅色。macOS 26 及以上使用 Liquid Glass，旧版 macOS 使用系统模糊材质。辅助功能设置会影响透明效果。Windows 和 Linux 使用实色界面。

大文件如果还在云盘上，先下载到本机。取消导出时，应用会等当前读写结束后清理临时文件。未选来源或日期顺序颠倒时无法开始导出，筛选后没有记录也不会留下空的结果目录。

</details>

## 多个设备都记了步数，怎么读？

iPhone 和 Apple Watch 可能记录了同一段路。导出时会保留各个来源的原始记录，直接相加可能重复计数。可以只选一个来源，也可以在「详情」和导出清单里查看哪些指标有多个来源。应用不套用「健康」的来源优先级。

默认开启「匿名化来源名称」和「Excel 安全文本」。匿名化会把来源名替换成同一次导出内固定的 `Source_001` 等代号。导出文件不含名称映射、设备描述或自由文本元数据，**日期和健康数值仍可能识别个人**。

「Excel 安全文本」会给可能被表格软件当成公式的文本加单引号，保留负数等合法数字。需要按原文处理时可以关闭。不要直接用表格软件打开来历不明的 CSV。

## 命令行

macOS 和 Linux 用户解压命令行包后，在解压目录运行以下命令。先列出 ZIP 里的原始来源名，再导出到已建好的目录。

```sh
./healthpro-cli sources --input export.zip --quiet
mkdir -p output
./healthpro-cli export --input export.zip --output ./output --format jsonl
```

<details>
<summary>筛选日期和设备、Windows PowerShell、从源码运行</summary>

`--source-filter` 需要和查询结果完全一致。筛选多个来源时可重复指定，省略则导出全部。

```sh
./healthpro-cli export --input export.zip --output ./output --format csv \
  --source-filter "Apple Watch" \
  --start-date 2026-01-01 --end-date 2026-10-31
```

Windows PowerShell

```powershell
New-Item -ItemType Directory -Force output | Out-Null
.\HealthProCLI_v8.9.1_Windows.exe sources --input .\export.zip --quiet
.\HealthProCLI_v8.9.1_Windows.exe export --input .\export.zip --output .\output --format jsonl
```

从源码运行只需要 Python 3.9 及以上版本的标准库。在仓库根目录执行下面的命令。

```sh
mkdir -p output
python -m healthpro sources --input export.zip --quiet
python -m healthpro export --input export.zip --output ./output --format jsonl
python -m healthpro export --help
```

</details>

导出成功时，标准输出只有一个 JSON 对象，包含结果路径和计数。进度、警告和错误写入标准错误流。加上 `--quiet` 可隐藏进度。

```sh
./healthpro-cli export --input export.zip --output ./output --format jsonl --quiet > result.json
```

[完整参数、JSONL 字段和退出码](docs/cli.md)

## 输出格式

解析器分两遍读取 ZIP，按主分类分片写出，不用把所有记录放进内存。CSV 使用 UTF-8 BOM，每个分类从 `类别_Part001.csv` 开始编号，默认每个文件最多 880,000 行数据。JSONL 每行一个对象，保留原始数值字符串、数值辅助字段和嵌套运动统计。

<details>
<summary>CSV 列、导出清单和记录范围</summary>

```text
type,value,unit,startdate,sourcename,enddate,record_kind,duration,durationunit,details_json
```

前五列沿用原顺序。清单记录筛选条件、写入和排除的行数、未知类型、多来源指标及各文件的 SHA-256。

- 导出顶层 Record、Workout 和 StateOfMind。保留未知 Record 类型，跳过 Correlation 里重复引用的记录。
- 保留原始时间、时区、数值和单位。缺失的 endDate 留空并统计数量。Workout 保留可用的距离、能量和 WorkoutStatistics。
- StateOfMind 保留属性，暂不解析嵌套标签和关联。ActivitySummary 等未处理的顶层元素会出现在计数提示里。导出范围不含 ECG、路线附件、ClinicalRecord 和自由文本 MetadataEntry。

</details>

## 开发与构建

<details>
<summary>运行测试、启动桌面版、打包发行版</summary>

推荐 Python 3.11 或 3.12，开发测试最低需要 3.10。桌面版使用 PyQt6 和 psutil，后者用于显示 CPU 和内存占用。解析器只用标准库。

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q
python health_app.py --demo
```

正常启动用 `python health_app.py`。macOS 可先运行 `python scripts/build_native.py` 编译玻璃效果适配层，跳过这一步会使用不透明界面。解析和界面代码分别在 [core.py](healthpro/core.py) 和 [gui.py](healthpro/gui.py)。

[version.txt](healthpro/version.txt) 是版本号来源。传给打包脚本的版本需要与它一致。PyInstaller 需在目标系统上运行。

```sh
python -m pip install -r requirements-build.txt
python -m PyInstaller HealthPro.spec --clean --noconfirm
```

- macOS 按本机架构构建。spec 用 Xcode 26+ SDK 编译 Objective-C 适配层。`rc` 版使用独立的 `HealthPro Preview.app` 和 bundle ID。若 iCloud 同步的 Finder 元数据影响签名，把 `--distpath` 指向本地临时目录。
- Windows 构建后在仓库根目录运行 `iscc HealthPro.iss`，为 `dist/HealthPro` 生成安装程序。
- Linux 改用 `HealthPro_linux.spec`，然后运行 `bash linux/build_deb.sh` 和 `bash linux/build_appimage.sh`。

给打包后的可执行程序传入 `--smoke-test /tmp/healthpro-smoke.json`，可用合成记录验证导入和导出。CI 在三个操作系统上运行回归测试，并检查不依赖 Qt 的源码 CLI 和独立程序。发布工作流完成测试与打包之后才创建标签和 Release。

</details>

## English

Apple Health Pro converts Apple Health ZIP exports to CSV on your computer. The standalone CLI also writes JSON Lines. [Download for macOS, Windows or Linux](#下载).

Choose the sources and an inclusive date range. Records keep their original time zone and belong to the day they started. Each export has its own folder and a manifest with row counts, overlap flags and file checksums. Two devices can record the same walk, so check the sources before adding up steps. Masking source names leaves timestamps and health values intact.

## 许可与致谢

感谢 [@CybDnb](https://github.com/CybDnb) 提供最初的 Linux AppImage、deb 支持和打包流程。[许可证与第三方授权](LICENSE) · [反馈问题](https://github.com/leecdiang/Apple-Health-Pro/issues)
