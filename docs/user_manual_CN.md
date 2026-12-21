# FigTreeKit 用户手册

[English](user_manual_EN.md) | 中文 | [文档索引](README.md) | [项目主页](../README_CN.md)

**版本**: 1.1.4 | **许可证**: GPL-2.0-or-later | **Python**: 3.11 | **平台**: macOS（Apple Silicon）与 Ubuntu Linux

FigTreeKit 是一个 Python 库，以编程方式为 FigTree 可视化设置系统发育树的样式。它生成兼容 FigTree 的 Nexus 文件，完整支持 `[&!hilight]`、`[&!color]`、`[&!font]` 注解，支持分类学感知的类群折叠，并集成命令行图片渲染功能。

## 目录

- [1. 安装](#1-安装)
- [2. 输入格式](#2-输入格式)
- [3. 命令行接口 — 完整参考](#3-命令行接口--完整参考)
- [4. Python API — 完整参考](#4-python-api--完整参考)
- [5. 配置文件（JSON）](#5-配置文件json)
- [6. 渲染](#6-渲染)
- [7. 分类学分析工作流](#7-分类学分析工作流)
- [8. 批量处理](#8-批量处理)
- [9. 退出码](#9-退出码)
- [10. 故障排除](#10-故障排除)
- [11. FigTree 参数参考（--set 键名）](#11-figtree-参数参考--set-键名)

---

## 1. 安装

### 1.1 从 PyPI 安装（推荐）

```bash
pip install figtreekit
```

### 1.2 从源码安装

```bash
git clone https://github.com/ZengZichao/FigTreeKit.git
cd FigTreeKit
pip install -e .
```

### 1.3 依赖项

| 包 | 版本 | 必需 | 用途 |
|---|------|------|------|
| Python | >=3.11（CI 验证 3.11） | 是 | 运行时 |
| biopython | >=1.80, <2.0 | 是 | 树解析（Bio.Phylo）；保留括号注释需要 ≥1.80 |
| psutil | 任意 | 否 | DEBUG 级内存日志 |
| tqdm | 任意 | 否 | 进度条（批量模式） |
| pillow | >=10.0（`figtreekit[render]`） | 否 | 栅格输出的背景/前景外观后处理 |
| Java 8+ | 任意 | 否 | 通过 FigTree JAR 渲染图片 |
| Apache Ant | 任意 | 否 | 从源码重新编译 FigTree JAR（`--setup-figtree`） |

### 1.4 验证安装

```bash
figtreekit --self-test
figtreekit --version
```

---

## 2. 输入格式

### 2.1 树文件

| 格式 | 扩展名 | 描述 |
|------|--------|------|
| Newick | `.nwk`, `.newick`, `.tree`, `.tre`, `.treefile`, `.nh`, `.nhy`, `.nhx` | 标准系统发育树格式 |
| Nexus | `.nex`, `.nexus`, `.nx` | 带元数据块的扩展格式 |
| PhyloXML | `.xml`, `.phyloxml` | 基于 XML 的系统发育格式（仅格式检测/校验识别；不可用于样式注入，`--validate` 以退出码 3 拒绝） |

### 2.2 序列文件（可验证的格式；其中仅 FASTA/FASTQ 用于交叉验证）

| 格式 | 扩展名 | 描述 |
|------|--------|------|
| FASTA | `.fasta`, `.fa`, `.fas`, `.fna`, `.faa`, `.ffn`, `.frn` | 标准序列格式；与树交叉验证仅支持 FASTA/FASTQ |
| FASTQ | `.fastq`, `.fq` | 带质量值的测序读段 |
| GenBank | `.gb`, `.gbk`, `.genbank` | GenBank 注释格式 |
| EMBL | `.embl` | EMBL 序列格式 |
| Stockholm | `.stockholm`, `.sto` | 多序列比对格式 |
| Phylip | `.phylip`, `.phy` | Phylip 比对格式 |
| Clustal | `.clustal`, `.aln` | Clustal 比对格式 |

> 序列格式仅用于 `--validate` 输入校验（其中 FASTA/FASTQ 还用于 `--sequences` 交叉验证），不用于树样式化。

### 2.3 分类学映射文件

两列 TSV/CSV 格式（自动检测），可带或不带表头：

```
name	taxonomy
GB_GCA_000252485.1	d__Bacteria;p__Cyanobacteriota;c__Cyanobacteriia;o__Cyanobacteriales;f__Prochloraceae;g__Prochloron;s__
```

---

## 3. 命令行接口 — 完整参考

### 3.1 命令格式

```
figtreekit [input] [-o OUTPUT] [OPTIONS]
```

`input` 可以是单个树文件或目录（批量模式）。

### 3.2 通用选项

| 选项 | 描述 |
|------|------|
| `-h`, `--help` | 显示帮助信息并退出 |
| `--version` | 显示版本号、Git 提交哈希、Python 与依赖版本 |
| `--self-test` | 运行内置诊断检查（11 项测试） |
| `-v`, `--verbose` | 详细输出（`-v` 为 INFO 级日志，`-vv` 为 DEBUG 级日志） |
| `-q`, `--quiet` | 安静模式（将日志级别提升至 ERROR，即同时抑制 WARNING 与 INFO；默认级别为 WARNING） |
| `-o`, `--output OUTPUT` | 输出 Nexus 文件路径（批量模式下为目录） |
| `--validate` | 仅验证输入文件（不生成输出） |
| `--config FILE` | JSON 配置文件（见第 5 节） |
| `--log-file FILE` | 将日志输出写入文件（UTF-8）。文件处理器本身设为 DEBUG，但记录会先按 `-v`/`-q` 决定的记录器级别过滤：仅在 `-vv` 下文件才包含全部级别，`-q` 时文件同样只保留 ERROR |
| `--force` | 覆盖已存在的输出文件 |
| `--no-clobber` | 不覆盖已存在的输出（同时给出 `--force` 时以其为准）：输出文件已存在时跳过该文件并记录 INFO，整体仍判成功 |
| `--strip-annotations` | 移除括号注释（NHX/bootstrap/posterior）以减小文件体积 |
| `--low-memory` | 低内存模式（适用于 >10k 末端的大树） |

### 3.3 布局选项

| 选项 | 取值 | 默认值 | 描述 |
|------|------|--------|------|
| `--layout` | `rectilinear`, `polar`, `radial` | `rectilinear` | 树布局类型 |
| `--expansion INT` | >= 0 | `50` | 布局扩展值 |
| `--zoom FLOAT` | > 0 | `1.0` | 布局缩放因子 |

### 3.4 外观选项

| 选项 | 描述 |
|------|------|
| `--branch-width FLOAT` | 分支线宽 |
| `--branch-color-attribute ATTR` | 分支着色所用属性 |
| `--background-color #RRGGBB` | 背景颜色 |
| `--foreground-color #RRGGBB` | 前景（分支）颜色 |
| `--selection-color #RRGGBB` | 选择高亮颜色 |

### 3.5 树根性与变换

| 选项 | 描述 |
|------|------|
| `--rooted` | 显示为有根树 |
| `--unrooted` | 显示为无根树 |
| `--rooting-type {user,midpoint}` | 定根方法（用户选择 / 中点法） |
| `--transform {cladogram,phylogram}` | 变换类型：cladogram（等长分支）/ phylogram（按比例） |
| `--order {increasing,decreasing}` | 按节点密度排序分支 |
| `--order-branches` | 启用分支排序（递增节点密度） |

### 3.6 末端标签

| 选项 | 描述 |
|------|------|
| `--tip-labels-show` | 显示末端标签 |
| `--tip-labels-hide` | 隐藏末端标签 |
| `--font-name NAME` | 字体族名（如 "Arial"） |
| `--font-size PT` | 字号（磅，> 0） |
| `--font-style 0-3` | 0=正常, 1=粗体, 2=斜体, 3=粗斜体 |
| `--label-color #RRGGBB` | 末端标签颜色（内部通过 `set_tip_label_colors()` 写入 `!color` 注解；`tipLabels.color` 字面值在无头渲染下可能不生效） |

### 3.7 节点标签

| 选项 | 描述 |
|------|------|
| `--node-labels-show` | 显示节点标签 |
| `--node-labels-hide` | 隐藏节点标签 |
| `--node-display-attribute ATTR` | 显示的属性（如 "height", "support"） |

### 3.8 分支标签

| 选项 | 描述 |
|------|------|
| `--branch-labels-show` | 显示分支标签 |
| `--branch-labels-hide` | 隐藏分支标签 |
| `--branch-display-attribute ATTR` | 显示的属性（如 "length", "posterior"） |

### 3.9 比例尺与刻度轴

| 选项 | 描述 |
|------|------|
| `--scale-bar-show` | 显示比例尺 |
| `--scale-bar-hide` | 隐藏比例尺 |
| `--scale-axis-show` | 显示刻度轴（时间轴） |
| `--scale-axis-hide` | 隐藏刻度轴 |
| `--root-age FLOAT` | 时间轴的根年龄（>= 0） |
| `--scale-factor FLOAT` | 缩放因子（> 0） |

### 3.10 极坐标布局

| 选项 | 描述 |
|------|------|
| `--angular-range DEG` | 角度范围（0–360°，默认 360） |
| `--root-angle DEG` | 根角度（0–360°） |
| `--align-tip-labels` | 径向对齐末端标签（作用于 `--layout` 当前选定的布局：矩形、放射状或极坐标） |

### 3.11 放射状布局

| 选项 | 描述 |
|------|------|
| `--radial-spread FLOAT` | 放射展开因子（>= 0） |

### 3.12 矩形树布局

| 选项 | 描述 |
|------|------|
| `--curvature INT` | 分支曲率（>= 0） |
| `--root-length INT` | 根分支长度（像素，>= 0） |

### 3.13 图例

| 选项 | 描述 |
|------|------|
| `--legend-show` | 显示图例 |
| `--legend-position {top,bottom,left,right}` | 图例位置（默认 top） |

### 3.14 类群折叠

| 选项 | 描述 |
|------|------|
| `--clade NAME` | 按分类群名称折叠对应的类群。先检查单系性；非单系则警告并跳过（配合 `--strict` 则终止）。可重复指定。 |
| `--strict` | 遇到非单系群时终止（而非跳过） |
| `--collapse-taxa TAXA` | 按指定分类单元名折叠（逗号分隔）。支持 `label=NAME` 和 `type=TYPE` 标记。可重复指定。 |
| `--collapse-rank RANK` | 折叠指定分类级别的**所有**单系群（如 `phylum`, `class`）。需要分类学信息。 |
| `--collapse-style {collapse,cartoon}` | 折叠样式，仅作用于 `--collapse-rank`（`--clade` 与 `--collapse-taxa` 忽略该选项）：`collapse`（三角+标签）/ `cartoon`（三角保留分支跨度）。默认 `collapse`。 |

**`--collapse-taxa` 格式示例：**

```bash
# 基本用法：逗号分隔的分类单元名
--collapse-taxa "TaxonA,TaxonB,TaxonC"

# 带显式标签和类型
--collapse-taxa "TaxonA,TaxonB,label=MyClade,type=cartoon"
```

### 3.15 类群着色与高亮

| 选项 | 描述 |
|------|------|
| `--auto-color [RANK]` | 自动为指定分类级别的所有单系群分配颜色（默认 phylum）。 |
| `--highlight SPEC` | 高亮类群。格式：`"A,B,C[:#RRGGBB[:width[:offset]]]"`。可重复。 |
| `--color-clade SPEC` | 对类群着色（仅 MRCA 分支）。格式：`"A,B,C:#RRGGBB"`。可重复。 |
| `--color-all` | 配合 `--color-clade` 使用，着色**所有**后代分支（set_clade_color_all） |
| `--font-clade SPEC` | 设置类群字体。格式：`"A,B,C:FONTNAME[-STYLE[-SIZE]]"`。可重复。 |
| `--clear-hilights` | 清除所有高亮（`!hilight`）注解，保留着色与字体注解 |

**示例：**

```bash
# 自动为门级类群着色
figtreekit tree.nwk -o out.nex --auto-color phylum

# 自定义颜色和宽度的高亮
figtreekit tree.nwk -o out.nex --highlight "A,B,C:#FF0000:6:2"

# 着色某类群的所有后代
figtreekit tree.nwk -o out.nex --color-clade "A,B,C:#2196F3" --color-all

# 为某类群设置粗体字体
figtreekit tree.nwk -o out.nex --font-clade "A,B,C:Arial-BOLD-14"
```

### 3.16 分类学分析

| 选项 | 描述 |
|------|------|
| `--taxonomy-levels SPEC` | 自定义分类级别前缀映射（如 `"d:domain,sp:superphylum,p:phylum,c:class,o:order,f:family,g:genus"`） |
| `--taxonomy-delimiter-mode {reverse,greedy,segment}` | 分类学解析模式（默认 `reverse`） |
| `--taxonomy-table-sep CHAR` | 表格式分类学的分隔符（格式 B，默认 `;`） |
| `--taxonomy-source-priority {embedded,table}` | 两种格式并存时的优先级（默认 `table`） |
| `--taxonomy-mapping-file FILE` | 外部分类学映射文件（TSV/CSV） |
| `--table-sep CHAR` | 强制指定分类学映射文件的列分隔符（默认按扩展名自动检测） |
| `--ignore-malformed` | 跳过解析失败的标签 |
| `--analyze-taxonomy [RANK]` | 打印单系性报告并退出（默认分类级别：phylum） |
| `--check-monophyly NAME` | 检查指定群是否为单系群。支持特殊标识符：LUCA/LACA/LBCA/root。可重复。 |
| `--check-taxonomy` | 检查所有末端的分类学完整性并退出 |

### 3.17 多树处理

| 选项 | 描述 |
|------|------|
| `--multi-tree MODE` | 策略：`split`, `first`, `last`, `random`, `all`（= split）, `ask`（默认） |
| `--seed N` | `--multi-tree random` 的随机种子 |

### 3.18 序列交叉验证

| 选项 | 描述 |
|------|------|
| `--sequences FILE` | 用于与树末端交叉验证的序列文件（仅 FASTA/FASTQ） |
| `--mol-type {DNA,RNA,protein}` | 验证时的预期分子类型 |
| `--no-cross-check` | 跳过树-序列交叉验证 |
| `--skip-length-check` | 跳过序列长度一致性检查 |

### 3.19 渲染

| 选项 | 描述 |
|------|------|
| `--render FILE` | 将输出渲染为图片文件（按扩展名判断格式：PNG/PDF/SVG/JPEG） |
| `--render-format {PNG,PDF,SVG,JPEG}` | 显式指定渲染格式（覆盖扩展名检测） |
| `--render-width PX` | 渲染宽度（像素，默认 1200） |
| `--render-height PX` | 渲染高度（像素，默认 800） |

### 3.20 FigTree 设置

| 选项 | 描述 |
|------|------|
| `--setup-figtree` | 下载 FigTree v1.4.4 源码、应用补丁并编译 |
| `--check-figtree` | 检查 FigTree JAR 可用性和状态 |
| `--figtree-jar PATH` | 指定已有的 FigTree JAR 路径 |

### 3.21 高级：任意 FigTree 参数

| 选项 | 描述 |
|------|------|
| `--set KEY=VALUE` | 直接设置任意 FigTree 参数。可重复指定。 |

**示例：**

```bash
figtreekit tree.nwk -o out.nex --set tipLabels.fontSize=8
figtreekit tree.nwk -o out.nex --set polarLayout.angularRange=180000
figtreekit tree.nwk -o out.nex --set scaleAxis.reverseAxis=true
figtreekit tree.nwk -o out.nex --set scaleAxis.significantDigits=2
figtreekit tree.nwk -o out.nex --set appearance.branchLineWidth=2.5
```

键名遵循 FigTree 内部参数命名规范（如 `tipLabels.*`、`nodeLabels.*`、`scaleAxis.*`、`polarLayout.*`、`rectilinearLayout.*`、`appearance.*`）。

---

## 4. Python API — 完整参考

### 4.1 FigTreeStyler 类

所有树样式操作的核心类。所有设置方法返回 `self`，支持方法链式调用。

```python
from figtreekit import FigTreeStyler, LayoutType, FontStyle

styler = FigTreeStyler("tree.nwk")  # 从文件加载
styler = FigTreeStyler()            # 空实例，稍后加载
```

#### 加载树

| 方法 | 描述 |
|------|------|
| `load_tree(source)` | 自动检测文件路径或内联 Newick/Nexus 内容 |
| `load_file(file_path, encoding=None)` | 从文件加载（可指定编码） |
| `load_content(content)` | 从字符串内容加载 |
| `get_tree_content()` | 返回原始树内容字符串 |
| `parse_tree()` | 返回 Bio.Phylo 树对象 |
| `reset(keep_tree=False)` | 重置所有注解、设置和分类学配置。`keep_tree=True` 时保留已加载的树内容 |

#### 布局配置

| 方法 | 参数 | 描述 |
|------|------|------|
| `set_layout(layout_type, expansion=None, zoom=None)` | `LayoutType.RECTILINEAR/POLAR/RADIAL` | 设置树布局 |
| `set_polar_layout(**kwargs)` | `angular_range`, `root_angle` | 极坐标专用设置 |
| `set_radial_layout(**kwargs)` | `spread` | 放射状专用设置 |
| `set_rectilinear_layout(**kwargs)` | `curvature`, `root_length` | 矩形树专用设置 |

#### 外观

| 方法 | 参数 | 描述 |
|------|------|------|
| `set_appearance(**kwargs)` | `background_color`, `foreground_color`, `branch_line_width`, `selection_color` | 全局外观 |
| `set_hilighting(is_shown=None, gradient=None)` | — | 切换高亮显示 |

#### 标签

| 方法 | 参数 | 描述 |
|------|------|------|
| `set_tip_labels(**kwargs)` | `is_shown`, `font_name`, `font_size`, `font_style` | 末端标签设置。`color`、`align` 不是有效的映射键——它们会被原样写出为 FigTree 不识别的 `tipLabels.*` 设置（其中 `tipLabels.color` 字面值在无头渲染下可能不生效）；标签着色请用 `set_tip_label_colors()`，对齐请用 `set_align_tip_labels()` |
| `set_tip_label_colors(color)` | `#RRGGBB` | 为每个末端标签写入 `[&!color=...]` 节点注解并设置 `colorAttribute="!color"` |
| `set_node_labels(**kwargs)` | `is_shown`, `display_attribute`, `font_name`, `font_size` | 节点标签设置 |
| `set_branch_labels(**kwargs)` | `is_shown`, `display_attribute`, `font_name`, `font_size` | 分支标签设置 |
| `set_align_tip_labels(align=True)` | — | 按当前布局（矩形 / 放射状 / 极坐标）径向对齐末端标签 |

#### 比例尺

| 方法 | 参数 | 描述 |
|------|------|------|
| `set_scale_bar(**kwargs)` | `is_shown`, `font_size` | 比例尺设置 |
| `set_scale_axis(**kwargs)` | `is_shown`, `automatic_scale`, `reverse_axis`, `show_grid`, `font_size`, `significant_digits` | 刻度轴（时间轴） |
| `set_scale(**kwargs)` | `root_age`, `scale_factor` | 缩放参数 |

#### 图例

| 方法 | 参数 | 描述 |
|------|------|------|
| `set_legend(**kwargs)` | `is_shown`, `position` | 图例设置 |

#### 节点装饰

| 方法 | 参数 | 描述 |
|------|------|------|
| `set_node_bars(**kwargs)` | `is_shown` 及 FigTree `nodeBars.*` 映射键 | 节点条形装饰 |
| `set_node_shapes(**kwargs)` | `is_shown` 及 FigTree `nodeShapes.*` 映射键 | 节点形状装饰 |

#### 树属性

| 方法 | 参数 | 描述 |
|------|------|------|
| `set_trees(rooting, rooting_type, transform, transform_type, order, order_type)` | 见下方 4.2 枚举类型 | 根性、变换、排序 |

#### 类群注解

| 方法 | 描述 |
|------|------|
| `highlight_clade(taxon_names, color="#804548", width=4, offset=0.0)` | 添加 `[&!hilight]` 注解 |
| `set_clade_color(taxon_names, color)` | 仅对 MRCA 分支添加 `[&!color]` |
| `set_clade_color_all(taxon_names, color)` | 对**所有**后代分支添加 `[&!color]` |
| `set_clade_font(taxon_names, font_name, font_style, font_size)` | 添加 `[&!font]` 注解 |
| `set_clade_stroke(taxon_names, stroke_width)` | 设置分支线宽 |
| `set_clade_hilight(clade_identifier, tip_count, height, color)` | 底层高亮注入 |
| `style_monophyletic_clade(taxon_names, color, highlight_color, ...)` | 组合着色+高亮+字体（用于单系群） |
| `clear_clade_hilights()` | 移除所有高亮注解 |
| `clear_annotations()` | 移除**所有**注解 |

#### 类群折叠

| 方法 | 描述 |
|------|------|
| `collapse_clade(taxon_names, label=None, collapse_type="collapse", allow_partial=False)` | 按分类单元名折叠 |
| `cartoon_clade(taxon_names, label=None, allow_partial=False)` | 以 cartoon 样式折叠 |
| `collapse_by_group(group_name, pattern=None, mapping_file=None, label=None, collapse_type="collapse")` | 按分类群名称折叠 |
| `clear_collapses()` | 移除所有折叠注解 |
| `get_collapses()` | 返回当前折叠列表 |

#### 分类学分析

| 方法 | 描述 |
|------|------|
| `configure_taxonomy(*, delimiter_mode, table_sep, source_priority, mapping_file, ignore_malformed, file_delimiter)` | 配置分类学解析（仅接受关键字参数） |
| `parse_label_taxonomy(pattern)` | 用正则表达式解析所有标签 |
| `analyze_taxonomy(pattern, mapping_file, rank, style_monophyletic, color, highlight_color)` | 完整分类学分析（含单系性检测） |
| `analyze_taxonomy_from_mapping(mapping_file, rank, style_monophyletic)` | 从外部映射文件分析 |
| `check_monophyly(taxon_names)` | 检查指定分类单元是否构成单系群 |
| `check_monophyly_by_group(group_name, pattern, mapping_file)` | 按分类群名称检查单系性 |
| `check_taxonomy_completeness(pattern, mapping_file, required_ranks)` | 报告缺失的分类学数据 |

#### 验证与导出

| 方法 | 描述 |
|------|------|
| `validate()` | 运行结构验证，返回问题列表 |
| `get_clade_info(taxon_names)` | 获取指定分类单元的 MRCA 信息 |
| `get_annotations()` | 返回所有节点注解 |
| `get_settings()` | 返回当前 FigTree 设置字典 |
| `apply_dict(settings_dict)` | 从字典应用设置 |
| `set_custom_param(key, value)` | 设置任意 FigTree 参数 |
| `strip_annotations()` | 移除树内容中的括号注释 |
| `export(output_file, include_taxa_block=True, single_tree=False)` | 导出为 Nexus 文件 |
| `render(output_file, format=None, width=1200, height=800, jar_path=None, include_taxa_block=True, keep_nex=False, timeout=120)` | 通过 FigTree JAR 渲染为图片（`timeout` 单位为秒） |

### 4.2 枚举类型

```python
from figtreekit import LayoutType, FontStyle
from figtreekit.enums import RootingType, TransformType, OrderType
```

| 枚举 | 取值 |
|------|------|
| `LayoutType` | `RECTILINEAR`, `POLAR`, `RADIAL` |
| `FontStyle` | `PLAIN` (0), `BOLD` (1), `ITALIC` (2), `BOLD_ITALIC` (3) |
| `RootingType` | `USER_SELECTION`, `MID_POINT` |
| `TransformType` | `CLADOGRAM`, `PHYLOGRAM` |
| `OrderType` | `INCREASING_NODE_DENSITY`, `DECREASING_NODE_DENSITY` |

### 4.3 库模式 API

用于流水线集成（Snakemake/Nextflow）的标准化函数：

```python
from figtreekit import (
    parse_taxonomy,         # parse_taxonomy(label, mode="reverse")
    parse_taxonomy_auto,    # 自动检测格式
    detect_taxonomy_format, # 检测格式 A 或 B
    is_monophyletic,        # is_monophyletic(tree, taxon_label, rooted=True)
    load_tree,              # load_tree(path, validate=True)
    cross_validate,         # cross_validate(tree_path, seq_path, strict=True)
    validate_input_file,    # validate_input_file(path)
    deep_validate_newick,   # deep_validate_newick(content, label="<string>")
    deep_validate_fasta,    # deep_validate_fasta(path, expected_alphabet=None)
    apply_cli_args,         # apply_cli_args(styler, args)
)
```

### 4.4 异常体系

| 异常类 | 基类 | 用途 |
|--------|------|------|
| `FigTreeKitError` | `Exception` | 所有 FigTreeKit 异常的基类 |
| `ParseError` | `FigTreeKitError` | 树/序列文件解析错误 |
| `ValidationError` | `FigTreeKitError` | 输入验证失败 |
| `ExportError` | `FigTreeKitError` | 导出/渲染错误 |
| `RenderError` | `ExportError` | 渲染失败（Java 运行时缺失、FigTree 源码下载/Ant 编译失败、无头渲染非零退出） |
| `PhyloFormatError` | `ParseError` | 文件格式错误（库模式 API 别名） |
| `TaxonomyConflictError` | `ValidationError` | 分类学冲突（库模式 API 别名） |
| `MonophylyError` | `ValidationError` | 单系性分析错误（库模式 API 别名） |
| `CompatibilityWarning` | `UserWarning` | FigTree 兼容性警告 |

---

## 5. 配置文件（JSON）

通过 JSON 文件批量应用 FigTree 设置：

```json
{
    "layout.layoutType": "POLAR",
    "appearance.backgroundColour": "#FAFAFA",
    "appearance.branchLineWidth": 2.0,
    "tipLabels.isShown": true,
    "tipLabels.fontName": "Arial",
    "tipLabels.fontSize": 10,
    "nodeLabels.isShown": false,
    "scaleAxis.isShown": true,
    "scaleAxis.reverseAxis": true,
    "polarLayout.angularRange": 180000,
    "polarLayout.rootAngle": 90000
}
```

```bash
figtreekit input.tre -o output.nex --config style.json
```

---

## 6. 渲染

FigTreeKit 内置基于 FigTree v1.4.4 修改的 JAR，支持无头渲染。PyPI 安装包已包含预编译 JAR，通常无需额外设置。

### 支持的输出格式

| 格式 | 扩展名 | 适用场景 |
|------|--------|----------|
| PNG | `.png` | 网页、演示、快速预览 |
| PDF | `.pdf` | 出版、矢量编辑 |
| SVG | `.svg` | 网页、可缩放矢量图形 |
| JPEG | `.jpg`, `.jpeg` | 小文件体积（有损压缩） |

### CLI 渲染

```bash
figtreekit input.tre -o out.nex --render tree.png
figtreekit input.tre -o out.nex --render tree.pdf --render-width 2400 --render-height 1600
```

### API 渲染

```python
styler.render("tree.png", format="PNG", width=2400, height=1600)
styler.render("tree.pdf", format="PDF", width=2400, height=1600)
```

### 重新编译 FigTree JAR（从源码）

```bash
figtreekit --setup-figtree
figtreekit --check-figtree
```

`--setup-figtree` 会从 GitHub 下载 FigTree v1.4.4 官方源码，将 `_figtree_patch/src/figtree/` 中的四个补丁文件写入源码树（`treeviewer/treelayouts/RadialTreeLayout.java`、`treeviewer/decorators/AttributableDecorator.java`、`treeviewer/decorators/DiscreteColourDecorator.java`、`treeviewer/painters/ScaleAxisPainter.java`），针对现代 JDK 调整 `build.xml` 的 source/target 并修补 `DiscreteColourScaleDialog.java` 的 `javax.activation` 依赖，最后执行 `ant dist` 编译。编译产物默认保存到 `~/.figtreekit/figtree/dist/figtree.jar`；用 `--figtree-jar` 显式指定的 JAR 会被记录到 `~/.figtreekit/figtree_path.txt`。手动编译步骤详见 [`_figtree_patch/README.md`](../_figtree_patch/README.md)。

### 使用已有的 FigTree JAR

```bash
figtreekit --setup-figtree --figtree-jar /path/to/figtree.jar
```

该组合不触发源码下载与 Ant 编译：`setup_figtree()` 只校验给定 JAR 路径存在，并把该路径登记到 `~/.figtreekit/figtree_path.txt` 供后续渲染使用。

---

## 7. 分类学分析工作流

FigTreeKit 支持两种分类学标签格式：

- **格式 A（嵌入式）**：`GCA_001_d_Archaea_p_Euryarchaeota_c_Methanobacteria_...`（分类级别标记用**单下划线**包裹，如 `_d_`、`_p_`）
- **格式 B（表格式）**：`d__Archaea;p__Euryarchaeota;c__Methanobacteria;...`（GTDB 双下划线标记，以分号分隔）

### 完整 CLI 工作流

```bash
# 1. 检查分类学完整性
figtreekit tree.nwk --check-taxonomy --taxonomy-levels "d:domain,p:phylum,c:class,o:order,f:family,g:genus"

# 2. 分析门级单系性
figtreekit tree.nwk --analyze-taxonomy phylum --taxonomy-levels "d:domain,p:phylum,c:class"

# 3. 检查特定群
figtreekit tree.nwk --check-monophyly Cyanobacteriota

# 4. 自动着色 + 折叠 + 导出 + 渲染
figtreekit tree.nwk -o out.nex \
  --taxonomy-levels "d:domain,sp:superphylum,p:phylum,c:class,o:order,f:family,g:genus" \
  --layout polar --auto-color phylum \
  --collapse-rank class --collapse-style cartoon \
  --tip-labels-hide \
  --set polarLayout.angularRange=180000 --set polarLayout.rootAngle=90000 \
  --render out.png --render-width 2400 --render-height 1600 --force
```

### 完整 API 工作流

```python
from figtreekit import FigTreeStyler, LayoutType, render_with_figtree

# 加载并配置
styler = FigTreeStyler("tree.nwk")
styler.set_layout(LayoutType.POLAR)
styler.set_tip_labels(is_shown=False)
styler.set_polar_layout(angular_range=180, root_angle=270)
styler.set_scale_axis(is_shown=True, reverse_axis=False, font_size=14, significant_digits=2)

# 分类学驱动着色
styler.analyze_taxonomy(mapping_file="taxonomy.tsv", rank="phylum",
                        style_monophyletic=True, color="#E91E63")

# 纲级折叠
styler.collapse_by_group("Methanobacteria", collapse_type="cartoon")

# 导出并渲染
styler.export("output.nex")
render_with_figtree("output.nex", "output.png", format="PNG", width=2400, height=1600)
```

---

## 8. 批量处理

处理目录中的所有树文件：

```bash
figtreekit trees_dir/ -o output_dir/ --layout polar --config style.json --force
```

---

## 9. 退出码

| 代码 | 含义 | 描述 |
|------|------|------|
| 0 | 成功 | 所有操作成功完成 |
| 1 | 运行时错误 | 依赖问题、自检失败、意外错误 |
| 2 | 用法错误 | 无效命令行参数、缺少输入 |
| 3 | 数据错误 | 无效输入数据（格式错误的树、错误序列） |
| 130 | 中断 | 用户按 Ctrl+C（SIGINT）或收到 SIGTERM |

> 这些退出码由 `figtreekit/_cli.py` 中的 `ExitCode`（`IntEnum`）统一管理，数值与上表一致。

---

## 10. 故障排除

| 问题 | 解决方案 |
|------|----------|
| "File not found" | 确保输入路径存在且是常规文件 |
| "Multiple trees detected" | 使用 `--multi-tree first/split/last/random/all`（默认 `ask`，会以退出码 2 中止） |
| "Non-monophyletic group" 警告 | 默认跳过该折叠并记录警告，其余操作继续；加 `--strict` 时中止并报错 |
| "Negative branch length" | 处理前修复树 |
| "Duplicate tip name" | 确保所有末端名唯一 |
| "Control character detected" | 清理输入文件中的控制字符 |
| "Tree-sequence cross-validation FAILED" | 使用 `--no-cross-check` 或修复标签不匹配 |
| 大树处理缓慢 | 使用 `--low-memory`；>50k 末端需 2–4 GB 内存 |
| FigTree JAR 未找到 | 运行 `figtreekit --setup-figtree` 或设置 `--figtree-jar` |
| FigTree 中 `ClassCastException` | 避免对相同分类单元同时使用 `set_clade_color()` + `highlight_clade()`；改用 `set_clade_color_all()` |

---

## 11. FigTree 参数参考（--set 键名）

`--set KEY=VALUE` 常用键名：

| 键名 | 类型 | 描述 |
|------|------|------|
| `tipLabels.isShown` | bool | 显示/隐藏末端标签 |
| `tipLabels.fontName` | string | 末端标签字体族 |
| `tipLabels.fontSize` | int | 末端标签字号 |
| `tipLabels.fontStyle` | int | 0=正常, 1=粗体, 2=斜体, 3=粗斜体 |
| `tipLabels.color` | color | 末端标签颜色（无头渲染下该字面值可能不生效，推荐改用注解着色方式：`--label-color` / `set_tip_label_colors()`） |
| `nodeLabels.isShown` | bool | 显示/隐藏节点标签 |
| `nodeLabels.displayAttribute` | string | 节点标签属性 |
| `branchLabels.isShown` | bool | 显示/隐藏分支标签 |
| `appearance.branchLineWidth` | float | 分支线宽 |
| `appearance.backgroundColour` | color | 背景颜色 |
| `layout.layoutType` | string | RECTILINEAR / POLAR / RADIAL |
| `layout.expansion` | int | 布局扩展 |
| `layout.zoom` | float | 布局缩放 |
| `polarLayout.angularRange` | int | 角度范围（存储值为 (360 − 角度) × 1000，例如 180000 = 180°、0 = 360°） |
| `polarLayout.rootAngle` | int | 根角度（实际存储值为 (角度−180)×1000，例如 90000 表示 270°） |
| `radialLayout.spread` | float | 放射展开因子（>= 0，默认 0.5；对应 `--radial-spread`） |
| `rectilinearLayout.curvature` | int | 分支曲率 |
| `rectilinearLayout.rootLength` | int | 根长度（像素） |
| `scaleAxis.isShown` | bool | 显示/隐藏刻度轴 |
| `scaleAxis.reverseAxis` | bool | 反转轴方向 |
| `scaleAxis.fontSize` | int | 轴字号 |
| `scaleAxis.significantDigits` | int | 有效数字位数 |
| `scaleBar.isShown` | bool | 显示/隐藏比例尺 |
| `legend.isShown` | bool | 显示/隐藏图例 |
| `trees.rooting` | bool | 有根/无根 |
| `trees.transform` | bool | 启用变换 |
| `trees.transformType` | string | cladogram / phylogram |
| `trees.order` | bool | 启用分支排序 |
| `trees.orderType` | string | Increasing/Decreasing Node Density |

> **注意**：极坐标角度以 FigTree 内部的滑块值存储。角度范围的存储值为 (360 − 角度) × 1000，因此 `--set polarLayout.angularRange=180000` 等于 180°，`--set polarLayout.angularRange=0` 等于 360°。根角度的内部表示另有偏移：实际存储值为 (角度 − 180) × 1000，因此 `--set polarLayout.rootAngle=90000` 等于 270°。Python API 的 `set_polar_layout(angular_range=180)` 直接接受角度值。
