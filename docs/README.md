# FigTreeKit 文档索引 / Documentation Index

本页是 FigTreeKit 文档体系的统一入口。 / This page is the central entry point for the FigTreeKit documentation set.

## 按语言 / By language

| 文档 | English | 中文 |
|------|---------|------|
| 项目说明（Project overview） | [README_EN.md](../README_EN.md) | [README_CN.md](../README_CN.md) |
| 用户手册（User manual） | [user_manual_EN.md](user_manual_EN.md) | [user_manual_CN.md](user_manual_CN.md) |
| 功能对比（Comparison matrix） | [comparison_EN.md](comparison_EN.md) | [comparison_CN.md](comparison_CN.md) |

## 维护与发布文档 / Project & release documents

| 文档 | 内容 |
|------|------|
| [CONTRIBUTING.md](../CONTRIBUTING.md) | 贡献流程、开发环境、代码风格、测试与文档规范 |
| [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) | 社区行为准则 |
| [SECURITY.md](../SECURITY.md) | 安全漏洞报告流程与支持范围 |
| [CHANGELOG.md](../CHANGELOG.md) | 按 Keep a Changelog 格式记录的版本变更 |
| [CITATION.cff](../CITATION.cff) | 软件引用元数据与 DOI |
| [LICENSE](../LICENSE) / [NOTICE](../NOTICE) | 许可证与第三方组件声明 |
| [`_figtree_patch/README.md`](../_figtree_patch/README.md) | FigTree v1.4.4 补丁说明与 JAR 重建步骤 |
| [examples/data/README.md](../examples/data/README.md) | 示例数据来源与许可说明 |
| [benchmarks/gtdb_data/README.md](../benchmarks/gtdb_data/README.md) | GTDB 参考树获取说明 |

## 文档约定 / Documentation conventions

- **双语同步**：`README_CN.md` 与 `README_EN.md` 保持章节结构一致；`docs/user_manual_CN.md` 与 `docs/user_manual_EN.md`、`docs/comparison_CN.md` 与 `docs/comparison_EN.md` 成对维护。
- **事实优先**：选项、默认值、退出码与 API 签名以源代码及 `figtreekit --help` / `figtreekit --self-test` 的实际输出为准。
- **相对链接**：仓库内文档互相引用时使用相对路径，避免绑定分支或托管平台域名。
- **版本同步**：发布新版本时同步更新 `CHANGELOG.md`、`CITATION.cff`、`codemeta.json` 与文档中的版本号。

- **Bilingual parity**: `README_CN.md` and `README_EN.md` keep the same section structure; each CN/EN pair under `docs/` is maintained together.
- **Facts first**: Options, defaults, exit codes, and API signatures follow the source code and the actual output of `figtreekit --help` / `figtreekit --self-test`.
- **Relative links**: Documents inside the repository link to each other with relative paths rather than branch- or host-specific URLs.
- **Version sync**: A release updates `CHANGELOG.md`, `CITATION.cff`, `codemeta.json`, and the version references in the documentation together.