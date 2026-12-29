# 用命令行导出 Apple 健康数据

[下载命令行版](../README.md#下载) · [完整参数](#参数) · [JSONL 字段](#jsonl-字段) · [退出码](#退出码)

如果 Apple Watch 和 iPhone 都记了步数，先查清两个来源的名字，再选一天导出。这样能看清每条记录来自哪里，也能发现两台设备同时记录的时段。

下面用源码版演示。在仓库根目录运行，需要 Python 3.9 或更高版本，只用标准库。下载了独立程序，可以把 `python -m healthpro` 换成 `./healthpro-cli`。Windows 用户可直接复制[首页的 PowerShell 命令](../README.md#命令行)。

## 查来源

```sh
python -m healthpro sources --input export.zip --quiet
```

结果里有记录总数 `records_indexed` 和来源列表 `sources`。每个来源都有名称、条数、起止日期和分类型计数。`name` 是 ZIP 里原本的名称，可能带有设备主人姓名。筛选时照抄，分享输出前先把姓名隐去。

用三条合成记录试一下，列表里的数字如下。

| 来源 | 记录数 | 第一天 | 最后一天 |
| --- | ---: | --- | --- |
| Apple Watch | 1 | 2026-10-31 | 2026-10-31 |
| iPhone | 2 | 2026-10-31 | 2026-11-01 |

## 只导出 10 月 31 日

```sh
mkdir -p output
python -m healthpro export --input export.zip --output output --format jsonl \
  --source-filter "Apple Watch" --source-filter "iPhone" \
  --start-date 2026-10-31 --end-date 2026-10-31 --quiet > result.json
```

这个例子会写出 **2 条记录**。iPhone 在 11 月 1 日的那条被日期筛选排除了。两台设备在同一分钟记下 12 步和 9 步，程序会把两条都保存下来。直接相加可能重复计算。

打开 `result.json`，看 `directory` 和 `manifest` 指向哪里。记录放在新建的结果目录里。`export_manifest.json` 中的 `type_sources` 列出筛选后每类记录来自哪些设备，各有多少条。

<details>
<summary>在脚本里接收结果</summary>

查询和导出成功后，标准输出各有一个 JSON 对象，包含 `schema_version`、`app_version` 和 `status`。导出结果还包括 `format`、`directory`、`manifest`、`records_written`、`data_files`、`unmapped_records` 和 `types_with_multiple_sources`。

进度、警告和错误写到标准错误流。`--quiet` 只隐藏进度。扫描时检查了整份归档，所以筛选范围外的重叠也可能产生警告。要看实际导出的数据，读清单中的来源计数。

```sh
python -c 'import json, sys; d=json.load(sys.stdin); print(d["records_written"], d["directory"])' < result.json
```

</details>

## 参数

| 参数 | 用法 |
| --- | --- |
| `--input` | 两个命令都需要健康导出 ZIP。路径带空格时加引号。 |
| `--output` | 导出时指定一个已有目录。每次导出都会创建新子目录。 |
| `--format` | 默认 `csv`。选 `jsonl` 时，每行一个 JSON 对象。 |
| `--source-filter NAME` | 按完整名称匹配，区分大小写。可重复使用。省略时选全部，名称拼错会报错。 |
| `--start-date`、`--end-date` | 填 `YYYY-MM-DD`，包含首尾两天。按记录 `startDate` 原时区的日期筛选，省略的一端取归档边界。 |
| `--chunk-rows` | 按分类分文件，每个文件默认 880,000 条，可填 1 到 1,048,575。 |
| `--no-anonymize` | 保留原始来源名。默认使用 `Source_001` 等代号，同一次导出中保持一致。 |
| `--no-excel-safe` | 关闭 CSV 的公式文本防护。JSONL 始终保留原始文本。 |
| `--quiet` | 隐藏进度。 |
| `--version` | 在子命令之前使用，例如 `python -m healthpro --version`。 |

## JSONL 字段

下面是上例里手表的记录。为了阅读方便，把文件中的一行分开显示。

```json
{
  "schema_version": 1,
  "category": "3_Daily_Activity",
  "type": "HKQuantityTypeIdentifierStepCount",
  "value": "12",
  "numeric_value": 12,
  "unit": "count",
  "startdate": "2026-10-31 12:00:00 +0800",
  "enddate": "2026-10-31 12:01:00 +0800",
  "sourcename": "Source_001",
  "record_kind": "Record",
  "duration": null,
  "numeric_duration": null,
  "durationunit": null,
  "details": {}
}
```

- `value` 保留原始字符串，`duration` 是原始字符串或 `null`。做精确计算时，可以用这些字符串构造 `Decimal`。
- `numeric_value` 和 `numeric_duration` 便于直接计算。整数保留为 JSON 整数，小数和科学计数法转成浮点数。非数值、NaN、Infinity 和超出有限浮点范围的值写成 `null`。浮点数可能舍入或下溢，JavaScript 读取大整数时也可能损失精度。
- 时间戳保留原时区。记录缺少 `unit`、`enddate`、`duration` 或 `durationunit` 时，相应字段为 `null`。
- `details` 是嵌套对象。运动统计放在 `details.statistics` 数组里，统计属性保留原始字符串。

JSONL 使用 UTF-8 编码，不带 BOM。版本 1 的读取程序可以忽略新增字段。遇到未知的 Record 类型，程序把它归入 `16_Other_Unmapped`。CSV 和 JSONL 都生成清单，列出排除条数、未知类型、分片行数和 SHA-256。JSONL 的 `spreadsheet_safe_text` 为 `false`。

导出文件省略设备描述和自由文本 `MetadataEntry`。来源名替换成代号后，日期、时区和健康数值仍在文件里，分享前请逐项查看。

## 退出码

| 退出码 | 含义 |
| ---: | --- |
| 0 | 成功。查询和导出返回 JSON，帮助和版本命令返回文本。 |
| 1 | 输入文件、来源名、日期顺序或文件读写有误。 |
| 2 | 参数有误，例如把 `--chunk-rows` 设为 0。 |
| 3 | 没有符合筛选条件的记录，未创建结果目录。 |
| 130 | 按下 Ctrl+C 或收到 SIGINT。 |
| 143 | 收到 SIGTERM，取决于系统是否支持该信号。 |

收到取消信号后，程序会在下一个解析或写入检查点关闭文件、清理临时目录。已经完成的导出保留成功状态。如果断电、强制结束进程或文件操作卡住，输出目录中可能留有临时文件。

<details>
<summary>构建独立程序和运行测试</summary>

`python healthpro_cli.py` 和 `python health_app.py export …` 也可以从源码启动命令行。Windows 桌面版没有控制台，脚本重定向请用单独的 CLI。

装好[构建依赖](../requirements-build.txt)后，在仓库根目录运行以下命令。Windows 产物带 `.exe` 后缀。

```sh
python -m PyInstaller HealthProCLI.spec --noconfirm
python scripts/smoke_cli.py python -S -m healthpro
python scripts/smoke_cli.py dist/healthpro-cli
```

[测试脚本](../scripts/smoke_cli.py) 会生成合成记录，检查来源查询、CSV 和 JSONL 导出、文件分片、来源代号及校验值。

</details>
