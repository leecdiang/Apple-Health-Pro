如果之前的 ZIP 含有 `Correlation`，建议用 8.9.1 重新导出。这个版本修复了嵌套记录可能重复计数的问题。CSV、JSONL 格式和命令行参数保持兼容。

## 下载

| 平台 | 桌面版 | 命令行 |
| --- | --- | --- |
| macOS · Apple Silicon | [DMG](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro_v8.9.1_macOS_AppleSilicon.dmg) | [tar.gz](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_macOS_AppleSilicon.tar.gz) |
| macOS · Intel | [DMG](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro_v8.9.1_macOS_Intel.dmg) | [tar.gz](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_macOS_Intel.tar.gz) |
| Windows x64 | [安装程序](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro_Setup_v8.9.1.exe) | [EXE](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_Windows.exe) |
| Linux x86_64 | [deb](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/healthpro_8.9.1_amd64.deb) · [AppImage](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthPro-8.9.1-x86_64.AppImage) | [tar.gz](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/HealthProCLI_v8.9.1_Linux.tar.gz) |

[SHA-256 校验文件](https://github.com/leecdiang/Apple-Health-Pro/releases/download/v8.9.1/SHA256SUMS.txt) · macOS 版使用临时签名，尚未通过 Apple 公证。

Linux 容器或未安装 FUSE 的系统可以用 AppImage 的 `--appimage-extract-and-run` 模式。

## 这次修了什么

- 只导出顶层 Record、Workout 和 StateOfMind。跳过 Correlation 引用的记录和未知容器里的嵌套记录。遇到不支持的 XML 编码、截断或损坏的压缩数据时，应用会说明原因。
- 扫描时复用来源索引，减少临时对象。写文件时同步计算 SHA-256，省去最后一轮回读。保留 CSV 的 BOM 和逐字节校验。
- 日期输入范围限定在公元 1 至 9999 年。读不到 CPU 或内存占用时，桌面应用也能打开。
- 补齐运行时图标。Linux 包从当前源码重建，避免打入旧产物。AppImage 使用官方 1.9.1 构建工具，工具和运行时都核对官方 SHA-256。

测试用的是合成记录。发布前在 Windows、Linux、Apple Silicon Mac 和 Intel Mac 上分别运行回归测试和打包后的导入导出测试。Linux 还检查了最终的 deb 和 AppImage。

不同来源仍然各自保留原始记录。iPhone 和手表可能记录了同一段路，跨来源相加会有重复计数的风险。默认只遮蔽来源名称，日期和健康数值仍可能识别个人。

[使用说明](https://github.com/leecdiang/Apple-Health-Pro#readme) · [命令行手册](https://github.com/leecdiang/Apple-Health-Pro/blob/v8.9.1/docs/cli.md)
