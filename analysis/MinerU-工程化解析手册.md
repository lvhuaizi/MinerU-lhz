```
title: "MinerU 工程化解析手册"
version: "4.2.3"
date: "2026-12-01"
audience: "技术选型 / 工程借鉴的工程师"
method: "静态源码分析；未安装依赖、未下载模型、未运行解析"
link_style: "本地相对路径，VSCode Markdown 预览点击可跳转定位"
```

# MinerU 工程化解析手册

> 从「仓库结构」到「技术选型」：产品时间线、复杂文档解析流水线、工程设计流程、多模态解析、准确率评估与提升。所有源码链接为本地相对路径，在 VSCode 里点击可直接打开文件并定位到行号。

**基线与方法**：本手册针对本地克隆 `MinerU`（[`mineru/version.py:1`](../MinerU/mineru/version.py#L1) = `"4.2.3"`）做静态分析，未安装依赖、未下载模型、未运行解析。事实分三档标注，用于关键负担性陈述：

- 【源码事实】已对当前 4.2.3 源码核对；
- 【文档声明】由仓库文档声明、未执行复现；
- 【历史声明】来自旧版本 changelog/README 的厂商声明，不代表 4.2.3 现状。

---

## 目录

- [1. 阅读约定与术语](#1-阅读约定与术语)
- [2. 仓库结构与功能地图](#2-仓库结构与功能地图)
- [3. 产品时间线：迭代产品与旗舰产品](#3-产品时间线迭代产品与旗舰产品)
- [4. 复杂文档解析流水线（含伪代码）](#4-复杂文档解析流水线含伪代码)
- [5. 四档解析 tier 与选型](#5-四档解析-tier-与选型)
- [6. 模型层与多模态解析](#6-模型层与多模态解析)
- [7. 工程化设计流程（借鉴 EGM 思想）](#7-工程化设计流程借鉴-egm-思想)
- [8. 技术选型时间线与选型原因](#8-技术选型时间线与选型原因)
- [9. 准确率：定义、测量、诊断与提升](#9-准确率定义测量诊断与提升)
- [10. Demo 入口与运行](#10-demo-入口与运行)
- [11. 速查表](#11-速查表)

---

## 1. 阅读约定与术语

读懂 MinerU 源码前，先统一这些概念（【源码事实】，均可在仓库内核对）：

| 概念 | 含义 | 源码位置 |
|---|---|---|
| `tier` | 面向用户的质量档位：`flash / basic / standard / advanced`；PDF/图片可选，原生格式（Office/HTML/EPUB 等）固定走 flash 原生解析 | [`types.py:87`](../MinerU/mineru/types.py#L87) |
| `effort` | 内部解析强度，由 tier 显式映射，不是独立用户参数 | [`tier.py:12`](../MinerU/mineru/parser/tier.py#L12) |
| `parse_mode` | PDF 文字提取方式：`auto / txt / ocr`。`auto` 调 `PDFDocument.classify()` 判定 | [`pipeline.py:58`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L58) |
| `ModelJson` | 后处理之前的模型原始输出（raw pages + page_index_map），仅供内部使用 | [`analyze.py:154`](../MinerU/mineru/backend/analyze.py#L154) |
| `MiddleJson` | 公开的、按 page/block 组织的语义树（schema 2.0），是结果包的正式协议 | [`analyze.py:88`](../MinerU/mineru/backend/analyze.py#L88) |
| `ParseResult` | Python SDK 的公开结果对象，持有 MiddleJson，惰性渲染 markdown 等 | [`base.py:21`](../MinerU/mineru/parser/base.py#L21) |
| `MFR` | Math Formula Recognition，公式识别通道，基于 PP-FormulaNet-Plus-M | [`mfr/pp_formulanet_plus_m_onnx.py:35`](../MinerU/mineru/model/mfr/pp_formulanet_plus_m_onnx.py#L35) |
| `locator` | Doclib 的稳定引用，形如 `doc:{short_id}/tier:{tier}/page:{page_no}/block:{block_no}` | [`doclib/locators.py`](../MinerU/mineru/doclib/locators.py) |
| ownership 边界 | MinerU 管「模型推理 + 产品策略 + 服务」，DocVortex 管「原生格式 + 共享 schema + 确定性后处理 + 通用渲染」 | [`AGENTS.md`](../MinerU/AGENTS.md) |

**核心结论先行**：MinerU 不是「把 PDF 丢给一个 VLM」的单一工具，而是**把文档解析拆成可替换的四档执行策略 + 原生格式通道 + 确定性后处理 + 多种服务入口**。工程价值在「路由、边界、可审计的结果协议」，而非某个模型的单点分数。

---

## 2. 仓库结构与功能地图

### 2.1 顶层目录职责（【源码事实】）

仓库根为 `MinerU/`（即 `../MinerU/`）。顶层关键目录：

| 路径 | 职责 |
|---|---|
| `mineru/` | 主 Python 包（381 个 `.py`）：backend / cli / doclib / integrations / kit / model / parser / render / tasks / utils |
| `docs/next/` | **4.x 开发文档中枢**：架构、代码地图、tier、middle-json 协议、36 条 ADR、workflows/glossary/invariants/pitfalls |
| `docs/archive/` | 历史设计、迁移、性能基准（benchmarks JSON）、旧中间 JSON 迁移 |
| `demo/` | 唯一可运行 demo（`demo.py` + `pdfs/demo1.pdf`、`demo2.pdf`） |
| `tests/` | 单元测试 + `tests/benchmarks/`（性能/回归基准） |
| `scripts/` | ONNX 导出、benchmark、VLM 生命周期验收脚本 |
| `projects/` | 已归档（不再接受新提交，重定向到 awesome-mineru） |

官方「模块→职责」表见 [`docs/next/code-map.md`](../MinerU/docs/next/code-map.md)，架构边界见 [`docs/next/architecture.md`](../MinerU/docs/next/architecture.md)。

### 2.2 `mineru/` 包的模块边界

| 子包 | 职责 | 关键入口 |
|---|---|---|
| `backend/` | 统一解析门面 + PDF 分阶段流水线 + 确定性后处理 + 可选 LLM 增强 | [`backend/analyze.py:32`](../MinerU/mineru/backend/analyze.py#L32) |
| `parser/` | Python SDK 面向用户的解析器与 tier→effort 映射 | [`parser/mineru_parser.py:45`](../MinerU/mineru/parser/mineru_parser.py#L45) |
| `model/` | 小模型（layout/OCR/MFR/table）+ VLM + runtime 设备管理 + 模型注册/下载 | [`model/registry.py`](../MinerU/mineru/model/registry.py) |
| `render/` | 九种渲染目标（markdown/html/latex/docx/epub/pdf/structured_content/content_list/content_list_v2） | [`render/contracts.py:24`](../MinerU/mineru/render/contracts.py#L24) |
| `cli/` | `mineru` 命令（parse/read/find/search/show/list/watch/scan/forget/invalidate/cleanup/config/telemetry/usage） | [`cli/main.py`](../MinerU/mineru/cli/main.py) |
| `kit/` | `mineru-kit` 命令（parse/api-server/vlm-server/models/hardware/webui）+ Router + file-parse | [`kit/`](../MinerU/mineru/kit/) |
| `doclib/` | 文档库与 Agent 阅读（发现/缓存/搜索/渐进阅读/稳定 locator） | [`doclib/app.py`](../MinerU/mineru/doclib/app.py) |
| `tasks/` | `/v1/tasks` 异步任务 API（4.1 起统一接口） | [`tasks/`](../MinerU/mineru/tasks/) |
| `integrations/` | MinerU↔DocVortex 的唯一边界（协议校验、错误映射、产品扩展元数据） | [`integrations/docvortex.py`](../MinerU/mineru/integrations/docvortex.py) |
| `utils/` | 日志、异步工具等 | [`utils/`](../MinerU/mineru/utils/) |

### 2.3 DocVortex ↔ MinerU 边界（【源码事实】）

这是读懂全部模块的前提。MinerU 单向依赖 DocVortex（`pyproject.toml` 中 `docvortex>=0.6.24,<0.7`），反过来不成立：

- **DocVortex 拥有**：schema/`docvortex.schema`（由 `mineru/types.py` 重导出）、`docvortex.document.pdf`（PDF 基础访问 + `classify()`）、`docvortex.analyzers.native.PdfModel`（flash 原生解析）、确定性后处理（`docvortex.postprocess.document`）、7 种通用渲染器、`docvortex.content.table`（表格合并）、`docvortex.export`（文件写出）。
- **MinerU 拥有**：OCR/VLM/Hybrid 推理（`model/`）、流水线编排（`backend/analysis/pdf/`）、可选 LLM 增强（`backend/postprocess/llm_aided.py` 等）、tier 策略（`parser/tier.py` + `types.py`）、Content List V1/V2 渲染器、CLI/API/Gradio/Doclib。

MinerU 只通过 [`integrations/docvortex.py`](../MinerU/mineru/integrations/docvortex.py) 这个唯一集成模块复用 DocVortex 能力，不导入其私有实现。错误映射见 [`translate_document_errors:19`](../MinerU/mineru/integrations/docvortex.py#L19)，产品扩展元数据校验见 [`MinerUMetadata:48`](../MinerU/mineru/integrations/docvortex.py#L48)。

---

## 3. 产品时间线：迭代产品与旗舰产品

### 3.1 旗舰产品（【历史声明】/【文档声明】）

MinerU 的「旗舰」以 arXiv 技术报告为里程碑（README badge + citation 区块）：

| 产品 | 论文 | 一句话定位 |
|---|---|---|
| MinerU 1.0 | arXiv:2409.18839 | 首个开源「精确文档内容提取」方案（PDF-Extract-Kit 时代） |
| MinerU 2.0 | — | magic-pdf → mineru 更名，引入 0.9B VLM，统一 middle_json |
| MinerU 2.5 | arXiv:2509.22186 | 1.2B「解耦视觉语言模型」高效高分辨率解析，sglang→vLLM |
| MinerU 2.5 Pro | arXiv:2604.04771 | 数据为中心的大规模文档解析，MinerU2.5-Pro-2605-1.2B 模型 |
| MinerU 4.x | （README 4.0/4.1/4.2 节） | 四档解析 + DocVortex 原生格式 + 9 渲染目标 + 平台化 |

论文与 citation 见 [`README_zh-CN.md:1045`](../MinerU/README_zh-CN.md#L1045)。

### 3.2 完整版本时间线（【历史声明】，源自 changelog，未逐一复现）

来源：[`docs/en/reference/changelog.md`](../MinerU/docs/en/reference/changelog.md)（中文镜像 [`docs/zh/reference/changelog.md`](../MinerU/docs/zh/reference/changelog.md)）。

| 日期 | 版本 | 关键里程碑 / 技术选型意义 |
|---|---|---|
| 2024-07-05 | 0.x | 首次开源 |
| 2024-10-31 | 0.9.0 | PDF-Extract-Kit 1.0；doclayout_yolo 版式；unimernet 0.2.1；layoutreader 阅读顺序 |
| 2024-11-22 | 0.10.0 | hybrid OCR 文本提取 |
| 2025-01-10 | 1.0.1 | 首个正式版；新 API（Dataset/Stages）；Ascend NPU；`lang=auto` |
| 2025-04-03 | 1.3.0 | **移除 paddle/paddleocr → paddleocr2torch**；unimernet(2503)；移除 layoutlmv3 |
| 2025-06-13 | 2.0.0 | **magic-pdf → mineru 更名**；移除 pymupdf；统一 middle_json；MinerU2.0-2505-0.9B VLM（sglang） |
| 2025-09-19 | 2.5.2 | **MinerU2.5（1.2B）模型**；VLM sglang→vLLM；代码拆到 mineru-vl-utils |
| 2025-11-26 | 2.6.5 | **vlm-lmdeploy-engine**（国产/Windows 平台） |
| 2025-12-30 | 2.7.0 | **hybrid 后端**；`mineru[all]`；默认 hybrid-auto-engine |
| 2026-03-29 | 3.0.0 | 原生 DOCX；OmniDocBench v1.5 pipeline 86.2；mineru-api/mineru-router；**移除 AGPL 模型**（doclayoutyolo/mfd_yolov8/layoutreader） |
| 2026-04-18 | 3.1.0 | **许可证 AGPLv3 → MinerU OSS License（基于 Apache-2.0）**；MinerU2.5-Pro-2604-1.2B；原生 PPTX/XLSX |
| 2026-06-11 | 3.3 | effort medium/high；MinerU2.5-Pro-2605-1.2B |
| 2026-06-18 | 3.4 | PP-OCRv6（OCR +11% OmniDocBench v1.6） |
| — | 4.0 | 四档解析；DocVortex 原生解析；9 渲染目标 |
| — | 4.1.0 | 异步 `/v1/tasks`；ONNX 跨平台自动加速；`hardware detect/info`；Python 3.11–3.14 |
| — | 4.2.0 | WebUI 双向定位；VLM 行内公式；Tagged-PDF Flash；DocVortex 0.6.21 |
| — | **4.2.3** | **当前版本**；[`mineru/version.py:1`](../MinerU/mineru/version.py#L1) |

> 时间线上的「选型为什么换」在 [第 8 节](#8-技术选型时间线与选型原因) 展开。

---

## 4. 复杂文档解析流水线（含伪代码）

### 4.1 统一门面 `doc_analyze()`

所有格式（PDF/EPUB/HTML/MHTML/OFD/CSV/TSV/Office）都先进 [`doc_analyze()`](../MinerU/mineru/backend/analyze.py#L32)，按 `file_suffix` 分派到各自的 `analyze_*`，最后统一构造 ModelJson→MiddleJson。

伪代码（对应 [`analyze.py:32-92`](../MinerU/mineru/backend/analyze.py#L32)）：

- `doc_analyze(file_bytes, effort="high", parse_mode="auto")`
  - `校验 effort / file_suffix / page_index_map` — [`_validate_analyze:144`](../MinerU/mineru/backend/analyze.py#L144)
  - `source_properties = read_source_properties(...)` — [`read_source_properties:65`](../MinerU/mineru/integrations/docvortex.py#L65)
  - `match file_suffix:`
    - `"pdf"` → `analyze_pdf(...)` — [`analyze_pdf:86`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L86)
    - `"csv"/"tsv"` → `analyze_csv / ...`
    - `"epub"/"html"/"mhtml"/"ofd"` → `analyze_epub/html/mhtml/ofd`
    - `else` → `analyze_office(...)`（docx/ppt/xls/rtf/odt 等原生格式）
  - `model_json = _build_model_json(result, ...)` — [`_build_model_json:154`](../MinerU/mineru/backend/analyze.py#L154)（封装 + MinerU 扩展元数据）
  - `middle_json = model_json_to_middle_json(model_json)` — [`model_json_to_middle_json:12`](../MinerU/mineru/backend/postprocess/document.py#L12)
  - `return (middle_json, model_json)`

关键点：**ModelJson 是内部中间态，公开结果只持有 MiddleJson**；`effort`（不是 `tier`）是这里的真实参数，`tier` 在 parser 层已换算成 effort。

### 4.2 PDF 主流程 `analyze_pdf()` → 窗口编排

[`analyze_pdf()`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L86) 先 `_prepare_analysis`（创建 `PDFDocument`、分类 parse_mode、按 effort 决定是否加载 hybrid 小模型与 VLM），再调用 [`process_pdf_windows()`](../MinerU/mineru/backend/analysis/pdf/window.py#L791)。

**窗口化**：默认每 64 页一个处理窗口（[`window.py:58`](../MinerU/mineru/backend/analysis/pdf/window.py#L58) `_configured_window_size`），避免长文档一次性占用过多内存。

`_prepare_analysis` 的档位分流（【源码事实】[`pipeline.py:44`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L44)）：

- `_prepare_analysis(state, file_bytes, effort, parse_mode)`
  - `state.document = PDFDocument(file_bytes)` — [`pipeline.py:57`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L57)（DocVortex）
  - `if parse_mode == "auto":`
    - `parse_mode = state.document.classify()` — [`pipeline.py:59`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L59)（txt 或 ocr）
  - `state.flash_txt_mode = (effort=="flash" and parse_mode=="txt")` — [`pipeline.py:63`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L63)
  - `if not flash_txt_mode:`
    - `state.hybrid_model = HybridLocalModelContextSingleton().get_model()` — [`pipeline.py:67`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L67)
    - `if effort in {"high","xhigh"}:`
      - `state.predictor = get_vlm_predictor(vlm_config)` — [`pipeline.py:70`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L70)

### 4.3 单窗口阶段顺序（核心）

[`process_pdf_windows()`](../MinerU/mineru/backend/analysis/pdf/window.py#L791) 有两种快捷路径：

- **flash-txt 快捷路径**（`:805-826`）：直接调用 DocVortex 原生 `PdfModel().predict(document)`，不加载模型。
- 否则逐窗口调用 [`_process_pdf_window()`](../MinerU/mineru/backend/analysis/pdf/window.py#L619)。

单窗口内阶段顺序（【源码事实】，函数行号见 [`window.py`](../MinerU/mineru/backend/analysis/pdf/window.py)）：

| 阶段 | 作用 | effort 差异 |
|---|---|---|
| 1. 栅格化渲染 | PDF 页转图像 | 全部 |
| 2. layout 版式检测 | PP-DocLayoutV2 输出 25 类区域 bbox | 全部（flash-ocr 也会用） |
| 3. table_orientation | 表格方向（0/90/270） | flash/medium/high |
| 4. native_tables | 原生文本 PDF 的表格提取（高置信时优先） | txt + medium/high |
| 5. VLM 提取 | `batch_extract_with_layout`(high) / `batch_two_step_extract`(xhigh) | 仅 high/xhigh |
| 6. inline 行内公式 | VLM 文本识别 + MFR 兜底 | high/xhigh 的 txt |
| 7. formulas/MFR | 公式识别（medium 全量走 MFR） | medium（high/xhigh 用 VLM） |
| 8. table_recognition | 表格结构（cls→wireless→wired） | medium（high/xhigh 用 VLM） |
| 9. OCR det→rec | PP-OCRv6 检测+识别，公式区域掩码 | flash-ocr/medium/high |
| 10. text_fill | 回填正文内容与行信息 | 全部 |
| 11. seals / image | 印章 OCR、视觉块裁图资产 | medium/high；xhigh 补图容器 |

对应阶段编排函数：

- 准备：[`_prepare_pdf_window:362`](../MinerU/mineru/backend/analysis/pdf/window.py#L362)
- VLM 结果转换：[`_prepare_window_result:499`](../MinerU/mineru/backend/analysis/pdf/window.py#L499)
- 收尾回填：[`_finish_pdf_window:529`](../MinerU/mineru/backend/analysis/pdf/window.py#L529)
- 正文+公式主体：[`_process_text_and_formulas:188`](../MinerU/mineru/backend/analysis/pdf/window.py#L188)
- flash-ocr 主体：[`_process_flash_ocr:133`](../MinerU/mineru/backend/analysis/pdf/window.py#L133)

### 4.4 整体流水线伪代码（合并版）

- `MinerUParser.parse(path, tier="standard")` — [`mineru_parser.py:67`](../MinerU/mineru/parser/mineru_parser.py#L67)
  - `effort = effort_for_tier(tier)` — [`tier.py:20`](../MinerU/mineru/parser/tier.py#L20)
  - `prepared = _prepare_input(path)` — [`mineru_parser.py:145`](../MinerU/mineru/parser/mineru_parser.py#L145)（图片转PDF / 页范围重写）
  - `(middle_json, _) = doc_analyze(prepared.file_bytes, effort=effort, ...)`
    - `analyze_pdf(...)` — [`pipeline.py:86`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L86)
      - `_prepare_analysis(...)`（创建PDF + classify + 按档加载模型）
      - `process_pdf_windows(...)` — [`window.py:791`](../MinerU/mineru/backend/analysis/pdf/window.py#L791)
        - `if flash_txt_mode: PdfModel().predict()`（原生直出）
        - `else: for window in windows:`
          - `_process_pdf_window(...)` — [`window.py:619`](../MinerU/mineru/backend/analysis/pdf/window.py#L619)
          - 渲染 → 版式 → 表格方向 → 原生表格 → VLM 提取(high/xhigh) → 行内公式 → MFR → 表格结构 → OCR det/rec → 文本回填 → 印章/图
      - `_build_pdf_analysis_result(...)` — [`pipeline.py:147`](../MinerU/mineru/backend/analysis/pdf/pipeline.py#L147)（归一化 + 版式几何）
    - `model_json_to_middle_json(model_json)` — [`document.py:12`](../MinerU/mineru/backend/postprocess/document.py#L12)
      - `build_middle_json(model_json)`（DocVortex 确定性后处理）
      - `apply_llm_aided_postprocess(...)` — [`llm_aided.py:80`](../MinerU/mineru/backend/postprocess/llm_aided.py#L80)（可选 LLM 增强）
  - `return ParseResult(middle_json)` — [`base.py:21`](../MinerU/mineru/parser/base.py#L21)

---

## 5. 四档解析 tier 与选型

### 5.1 tier → effort 映射（【源码事实】）

[`mineru/parser/tier.py:12-17`](../MinerU/mineru/parser/tier.py#L12)：

```python
_EFFORT_BY_TIER = {"flash": "flash", "basic": "medium", "standard": "high", "advanced": "xhigh"}
```

反向映射（记录实际执行档位）在 [`integrations/docvortex.py:58`](../MinerU/mineru/integrations/docvortex.py#L58)：`flash→flash / medium→basic / high→standard / xhigh→advanced`。

### 5.2 四档各自做什么（【源码事实】）

| tier | effort | 执行路径 | 何时用 |
|---|---|---|---|
| `flash` | flash | txt→DocVortex 原生 `PdfModel`；ocr→Flash OCR（layout+OCR det/rec，无 VLM 无 MFR） | 发现/预览/建索引；从不作为最终阅读质量 |
| `basic` | medium | 小模型：layout + OCR + **MFR** + 表格(cls/wired/wireless) + 方向 + 印章；无 VLM | 私有化本地阅读、低资源环境 |
| `standard` | high | 小模型 + **VLM** `batch_extract_with_layout`（版式引导）+ 行内公式 VLM/MFR | 默认活跃阅读、复杂文档 |
| `advanced` | xhigh | 复用 Standard 模型，改走 VLM `batch_two_step_extract`（VLM 自检测+理解）+ **图像分析** | 困难文档、接受更慢 |

注意（【文档声明】[`docs/next/tiers.md`](../MinerU/docs/next/tiers.md)）：Advanced **不是 Standard 的质量超集**——它可能关闭 medium/high 才有的印章 OCR、表格方向、原生表格优先等阶段，换成更多 VLM 推理投入。

### 5.3 各入口默认档位（【文档声明】）

见 [`docs/next/tiers.md:24-37`](../MinerU/docs/next/tiers.md#L24)：

- 直接 Python `parse` / `MinerUParser`：默认 `standard`，不接受 `tier=None/auto`。
- `mineru-kit parse`：PDF/图片默认 `standard`；原生单文件未指定档位走 `flash`。
- Tasks / HTTP SDK / file-parse：PDF/图片按 `standard → basic → flash → advanced`。
- Doclib 主动质量解析：`standard → basic`；缓存读取：`advanced → standard → basic`。

### 5.4 硬件自动推荐（【文档声明】）

[`docs/next/tiers.md:46-49`](../MinerU/docs/next/tiers.md#L46)：GPU 开放全部四档；CPU ≥12 逻辑核→Standard，4–11 核→Basic，<4 核→Flash（不以显存为门槛）。实现见 [`model/runtime/tier_recommendation.py:69`](../MinerU/mineru/model/runtime/tier_recommendation.py#L69) `recommend_tiers`。

### 5.5 选型决策树（工程建议）

```text
文档是原生格式(Office/HTML/EPUB/OFD/CSV)？  -> 固定 flash（DocVortex 原生）
文档是 PDF/图片？
  只需预览/索引/发现？                     -> flash
  私有化/低资源/敏感本地？                 -> basic（小模型，无 VLM）
  常规复杂文档、默认阅读？                 -> standard（小模型 + VLM 版式引导）
  困难文档(密集公式/跨页表格/图表语义)、接受慢？ -> advanced（VLM 两步 + 图像分析）
```

---

## 6. 模型层与多模态解析

### 6.1 模型层全景（【源码事实】）

| 子目录 | 模型 | 关键类 | 职责 |
|---|---|---|---|
| `model/layout/` | PP-DocLayoutV2 | [`PPDocLayoutV2LayoutModel:54`](../MinerU/mineru/model/layout/pp_doclayoutv2.py#L54)（torch）/ [`PPDocLayoutV2LayoutModelONNX:33`](../MinerU/mineru/model/layout/pp_doclayout_v2_onnx.py#L33) | 25 类版式区域检测 + 阅读顺序后处理 |
| `model/ocr/` | PP-OCRv6 | [`TextDetectorONNX:64`](../MinerU/mineru/model/ocr/pp_ocr_v6_onnx.py#L64) / [`TextRecognizerONNX:249`](../MinerU/mineru/model/ocr/pp_ocr_v6_onnx.py#L249) | 两阶段检测+识别；`DBPostProcess` 后处理 |
| `model/mfr/` | PP-FormulaNet-Plus-M | [`PPFormulaNetPlusMONNX:35`](../MinerU/mineru/model/mfr/pp_formulanet_plus_m_onnx.py#L35) | 公式→LaTeX |
| `model/table/` | SLANet-Plus + UNet + PP-LCNet | [`PaddleTableModel:153`](../MinerU/mineru/model/table/rec/slanet_plus/main.py#L153) / [`UnetTableModel:269`](../MinerU/mineru/model/table/rec/unet_table/main.py#L269) / [`PaddleTableClsModel:12`](../MinerU/mineru/model/table/cls/paddle_table_cls.py#L12) | 表格结构→HTML（无线/有线/分类/方向） |
| `model/vlm/` | MinerU2.5-Pro-2605-1.2B | [`ModelSingleton:49`](../MinerU/mineru/model/vlm/runtime.py#L49) / [`VlmPredictor:14`](../MinerU/mineru/model/vlm/contracts.py#L14) | 高/超高档的版式理解、公式、表格、行内文本、图像分析 |
| `model/runtime/` | ONNX Runtime / torch / llama.cpp / WebGPU / Vulkan | [`HybridLocalModelContext:422`](../MinerU/mineru/model/runtime/hybrid.py#L422) | 设备选择、显存、ONNX 会话、硬件探测、档位推荐 |

版式 25 类标签见 [`pp_doclayout_v2_base.py:26`](../MinerU/mineru/model/layout/pp_doclayout_v2_base.py#L26) `PP_DOCLAYOUT_V2_LABELS`（含 `abstract / display_formula / inline_formula / table / chart / seal / header / footer / vertical_text / ...`）。

### 6.2 小模型后端选择（【源码事实】）

[`model/runtime/device.py:97`](../MinerU/mineru/model/runtime/device.py#L97) `resolve_small_model_backend`：装了 torch/transformers 且有 GPU → `torch`；否则 → `onnx`（ONNX Runtime 支持 CPU / DirectML / WebGPU）。这解释了「basic 无需 Torch」——ONNX 后端即可跑小模型。

### 6.3 VLM 多引擎（【源码事实】）

VLM 服务引擎在 [`model/vlm/runtime.py:229`](../MinerU/mineru/model/vlm/runtime.py#L229) `_create_model` 构造：`http-client`（远程）、`llama-cpp-engine`（GGUF + mmproj）、`transformers`、`mlx-engine`（macOS）、`lmdeploy-engine`（TurboMind；CUDA/Ascend/MACA/寒武纪）、`vllm-async-engine`（vLLM v1 AsyncLLM）。自动选择见 [`selector.py:28`](../MinerU/mineru/model/vlm/selector.py#L28) `resolve_vlm_engine`。

VLM 三接口（[`vlm/contracts.py:14`](../MinerU/mineru/model/vlm/contracts.py#L14) `VlmPredictor`）：

- `batch_extract_with_layout`（high：版式引导提取）
- `batch_two_step_extract`（xhigh：VLM 自检测+理解）
- `batch_recognize_text`（行内公式/文本切片识别）

### 6.4 多模态内容如何解析（【源码事实】）

| 内容类型 | 主识别器 | 兜底/差异 |
|---|---|---|
| 正文文字 | 原生 PDF 文本（txt）或 PP-OCRv6（ocr）；standard/advanced 的正文不强制走 VLM | VLM `not_extract_list` 跳过正文区 |
| 公式 | basic=小模型 MFR；standard/advanced=VLM 读公式切片 | VLM 失败切片回退 MFR（[`tiers.md:16-20`](../MinerU/docs/next/tiers.md#L16)） |
| 表格 | basic/standard=ONNX 小模型（cls+SLANet-Plus 无线+UNet 有线）+ OCR 填格；advanced=VLM 理解 | 高置信原生文本表格优先（[`tables.py:203`](../MinerU/mineru/backend/analysis/pdf/tables.py#L203)） |
| 图像/chart | 全部档位裁图并附为视觉资产；仅 xhigh 由 VLM `image_analysis=True` 产生文本解读 | chart 由 layout 检测为 `chart` 类型 |
| 印章 | 专用印章检测+多边形裁图+共享小模型 OCR（`seal_crop.py`） | 仅 basic/standard |

**关键理解**：MinerU 的「多模态」是「**主识别器 + 兜底通道**」的组合，不是通用视觉问答；图表不会转成结构化数据表，只会（在 advanced）由 VLM 给出文本级理解。

### 6.5 关键伪代码

**OCR det→rec（简化）**（对应 [`pp_ocr_v6_onnx.py:412`](../MinerU/mineru/model/ocr/pp_ocr_v6_onnx.py#L412) `ocr` / `_det_rec`）：

- `ocr(image, det=True, rec=True, mfd_res=None)`
  - `if det:`
    - `det_boxes = text_detector.predict(image)`（DB 检测 → 文本框）
    - `det_boxes = mask_formula_regions(det_boxes, mfd_res)`（掩码公式区域）
  - `if rec:`
    - `for box in sorted_boxes(det_boxes):` — [`geometry.py:58`](../MinerU/mineru/model/ocr/geometry.py#L58)（阅读顺序排序）
      - `crop = rotate_crop(image, box)`（旋转裁剪）
      - `text, score = text_recognizer.predict(crop)`（CTC 解码）
  - `return [(box, text, score), ...]`

**MFR（简化）**（对应 [`pp_formulanet_plus_m_onnx.py:221`](../MinerU/mineru/model/mfr/pp_formulanet_plus_m_onnx.py#L221) `batch_predict`）：

- `batch_predict(formula_crops)`
  - `imgs = [UniMERNetImgDecode(crop) for crop in crops]`（384×384 归一化）
  - `token_ids = onnx_session.run(imgs)`（自回归内置于 ONNX 图）
  - `latex = [UniMERNetDecode(ids) for ids in token_ids]`（token → LaTeX）
  - `return [post_process_formula(l) for l in latex]` — [`post_process.py:28`](../MinerU/mineru/model/mfr/post_process.py#L28)（清洗）

**表格识别（简化）**（对应 [`tables.py:898`](../MinerU/mineru/backend/analysis/pdf/tables.py#L898) `_apply_medium_table_recognition`）：

```text
recognize_table(crop):
    kind = table_cls.predict(crop)          # 有线 wired / 无线 wireless
    if kind == wireless:
        html = slanet_plus.predict(crop)    # SLANet-Plus -> <html><body><table>...
    else:
        lines = unet.predict(crop)          # TSRUnet 线检测
        html = table_recover(lines)          # 线 -> 表格结构
    fill_cells_with_ocr(html)                # OCR 填单元格
    return html
```

---

## 7. 工程化设计流程（借鉴 EGM 思想）

MinerU 的工程化可归纳为五条可借鉴的机制（全部可在仓库内核对）：

### 7.1 显式 ownership 边界

用「唯一实现归属」消除重复实现（见 [2.3](#23-docvortex--mineru-边界源码事实)）。MinerU 与 DocVortex 各管一段，通过公开接口 + 严格协议交互，不反向依赖、不导入私有实现。参见 [`AGENTS.md`](../MinerU/AGENTS.md) 的「DocVortex 与 MinerU 的文档架构」。

### 7.2 ADR 决策记录

[`docs/next/decisions/`](../MinerU/docs/next/decisions/README.md) 维护 **36 条 ADR**（0001–0036），每条按模板「Status / 日期 / 背景 / 决策 / 替代方案 / 影响 / 后续动作」记录。触发条件（[`README.md:8-15`](../MinerU/docs/next/decisions/README.md#L8)）：涉及 API/CLI/SDK/middle_json 兼容、模块/数据/进程/存储边界、多方案取舍、回滚成本高时才写。

代表性 ADR：

- [`0001-json-output-formats.md`](../MinerU/docs/next/decisions/0001-json-output-formats.md)：统一输出格式命名。
- [`0022-doclib-file-type-tier-remote-semantics.md`](../MinerU/docs/next/decisions/0022-doclib-file-type-tier-remote-semantics.md)：文件类型 × tier × remote 语义矩阵，用显式报错取代静默降级。
- [`0036-process-runtime-device.md`](../MinerU/docs/next/decisions/0036-process-runtime-device.md)：进程级设备快照不可变。

### 7.3 不变量（invariants）

[`docs/next/invariants.md`](../MinerU/docs/next/invariants.md) 记录必须守住的约束：隐私（不显式授权不上传）、DocVortex ownership、MiddleJson schema 身份规则、API/错误稳定性、locator/缓存稳定性、**静态可追踪依赖**（relative import、显式 `__all__`、惰性加载重依赖）。

### 7.4 编码规范（确定性优先）

见 [`AGENTS.md`](../MinerU/AGENTS.md)：relative import、`__all__` 导出、公开函数完整类型注解、无隐式模块级副作用、重依赖惰性加载、ruff 格式化（行宽 128）。核心是「**让 agent 能静态追踪代码**」——避免运行时注册/猴子补丁，用显式映射（如 `TIER_TO_EFFORT` 字典而非 `registry.register`）。

### 7.5 协议版本化与回归

MiddleJson 协议有明确 `schema` 身份与版本（2.0），兼容只收敛在 Doclib 缓存读取边界（[`doclib/core/middle_json.py`](../MinerU/mineru/doclib/core/middle_json.py) `read_cached_middle_json`），不扩散为通用承诺。性能/回归用固定输出的 **tape 回放**（[`tests/benchmarks/pdf_cpu_gaps.py`](../MinerU/tests/benchmarks/pdf_cpu_gaps.py) `--record/--compare`），无需重跑模型即可发现回归。

---

## 8. 技术选型时间线与选型原因

按「何时可用 / 为什么换 / 代价」逐场景梳理（【历史声明】，源自 changelog + 源码现状）：

### 8.1 OCR：PaddleOCR → PaddleOCR2Pytorch → PP-OCRv6 → ONNX

| 时间 | 选型 | 原因 |
|---|---|---|
| 1.3.0 (2025-04) | 移除 paddle/paddleocr，改用 paddleocr2torch | 摆脱 PaddlePaddle 运行时依赖，统一到 PyTorch |
| 3.4 (2026-06) | PP-OCRv6 | OmniDocBench v1.6 OCR +11% |
| 4.x | 双后端：torch（有 GPU）/ ONNX（CPU/DML/WebGPU） | 跨平台 CPU 可跑、免 Torch；见 [`device.py:97`](../MinerU/mineru/model/runtime/device.py#L97) |

### 8.2 版式：doclayout_yolo → PP-DocLayoutV2

| 时间 | 选型 | 原因 |
|---|---|---|
| 0.9.0 (2024-10) | doclayout_yolo | 早期 YOLO 版式 |
| 3.0.0 (2026-03) | 移除 doclayout_yolo（AGPL 模型）→ PP-DocLayoutV2 | 许可证合规 + 25 类版式 + 内置阅读顺序 |

### 8.3 公式：unimernet → PP-FormulaNet-Plus-M

unimernet 0.2.1（0.9.0）→ 2503（1.3.0）→ PP-FormulaNet-Plus-M（3.x，随 AGPL 模型清理统一替换）。MFR 在 4.x 定位为「basic 全量 / standard+advanced 的 VLM 兜底」。

### 8.4 VLM 引擎：sglang → vLLM → 多引擎

| 时间 | 选型 | 原因 |
|---|---|---|
| 2.0.0 (2025-06) | MinerU2.0-0.9B + sglang | 首个 VLM |
| 2.5.2 (2025-09) | 1.2B + vLLM（弃 sglang） | vLLM 生态/吞吐更优 |
| 2.6.5 (2025-11) | + LMDeploy | 国产 GPU/Windows TurboMind |
| 4.x | + llama.cpp(GGUF)/mlx/transformers/http | 跨平台（macOS/CPU/远程）统一抽象，见 [`selector.py:28`](../MinerU/mineru/model/vlm/selector.py#L28) |

### 8.5 单 VLM → hybrid 后端（2.7.0, 2025-12）

早期「一把 VLM 全包」，2.7.0 引入 **hybrid**：小模型（layout/OCR/MFR/table）负责确定性结构化，VLM 只负责「理解类」任务（版式语义、公式/表格高难识别、图像分析）。这带来「速度和准确率兼顾」的核心手段——**能用确定性强的小模型就不上大 VLM**。实现见 [`runtime/hybrid.py:422`](../MinerU/mineru/model/runtime/hybrid.py#L422)。

### 8.6 AGPL 模型移除 + 许可证变更（3.0.0 / 3.1.0, 2026）

移除 AGPL 模型（doclayout_yolo/mfd_yolov8/layoutreader），许可证从 AGPLv3 改为 MinerU OSS License（基于 Apache-2.0）——**合规驱动的技术选型**，而非纯性能。

### 8.7 DocVortex 抽取 + 四档 tier 化（4.0）

把「原生格式解析 + schema + 确定性后处理 + 通用渲染」抽成独立 DocVortex，MinerU 聚焦推理与产品；同时把「一把 effort」显式化为四个面向用户的 `tier`。这是「职责边界清晰 + 面向用户分级」的工程化收官。

### 8.8 选型原则总结（工程建议）

1. **确定性优先**：能静态度量/回放的部分（版式、OCR、表格结构）用小模型，交给「确定性后处理」。
2. **理解交给 VLM**：语义/阅读顺序/困难公式表格/图像理解才上 VLM。
3. **多引擎抽象**：VLM 引擎可替换（vLLM/LMDeploy/llama.cpp/mlx），硬件绑定由 runtime 层隔离。
4. **许可证是硬约束**：AGPL 依赖一律清除，避免商用风险。

---

## 9. 准确率：定义、测量、诊断与提升

### 9.1 准确率在哪里计算（【源码事实】）

**本仓库不内置准确率指标计算**（grep 无 `edit_distance/teds/BLEU/f1_score` 命中）。准确率由外部基准 **OmniDocBench**（`opendatalab/OmniDocBench`）评估，指标为 **Edit Distance（文本）、BLEU、TEDS（表格结构）、F1** 等。仓库内只有：

- 文档/徽章引用 OmniDocBench（[`README_zh-CN.md:1094`](../MinerU/README_zh-CN.md#L1094)）；
- changelog 引用分数（如 pipeline 86.2 / OmniDocBench v1.5、PP-OCRv6 +11% / v1.6）；
- **回归基准**：固定输出的 tape 回放（[`tests/benchmarks/pdf_cpu_gaps.py`](../MinerU/tests/benchmarks/pdf_cpu_gaps.py)）与 golden JSON/Markdown fixtures，用于发现「输出变化」，不是计算准确率。

> 结论：**4.2.3 没有公开的实时准确率表，也没有校准过的逐块置信度**（内部会算 OCR 检测/识别置信度，但仅用于 0.5 阈值过滤、不暴露到 MiddleJson，见 [9.4](#94-置信度与人工复核门禁)）。企业/个人要评估准确率，必须自建金标集。

### 9.2 如何评估解析准确率（工程方法）

1. **选基准**：用 OmniDocBench（通用文档）或自建语料（按业务分层：学术论文/财报/合同/扫描件/手写）。
2. **建金标**：人工标注 ground-truth（文本、公式 LaTeX、表格 HTML、阅读顺序）。
3. **分层算指标**：
   - 文本：Edit Distance / CER / WER；
   - 公式：LaTeX Edit Distance / BLEU；
   - 表格：TEDS（树编辑距离相似度）；
   - 阅读顺序：块顺序一致率。
4. **分档/分模式 A/B**：跑 basic/standard/advanced × txt/ocr 矩阵，看「升档收益 vs 成本」。
5. **建回归门禁**：把金标 + 指标接入 CI，用 tape 回放做快速回归。

### 9.3 准确率低时怎么办（诊断 → 提升）

**先分层定位**（是版式、OCR、公式、表格还是阅读顺序错）：

| 症状 | 诊断线索 | 对应手段 |
|---|---|---|
| 正文错字/漏字 | 扫描件或低质扫描 | `ocr_mode="ocr"` 强制 OCR；换 PP-OCRv6 语言（[`language.py:57`](../MinerU/mineru/model/ocr/language.py#L57)） |
| 公式错 | 复杂/行内公式 | 升到 standard/advanced（VLM 识别 + MFR 兜底） |
| 表格结构错 | 跨页/合并单元格 | advanced 的 VLM 表格理解；开 LLM 跨页合并（`llm_cell_merge.py`） |
| 阅读顺序乱 | 多栏/复杂版式 | standard/advanced 的 VLM 版式理解；layout 阅读顺序后处理 |
| 图像/chart 无语义 | 需要图解读 | advanced + `image_analysis=True` |

**提升手段（由低到高成本）**：

1. **路由层**：`ocr_mode` 切换、正确选 tier（见 [5.5](#55-选型决策树工程建议)）。
2. **确定性后处理**：标题层级、跨页表格合并等，可开关（[`config.py`](../MinerU/mineru/config.py) `LLMAidedFeaturesConfig`，默认关闭）。
3. **LLM 增强**：`title_leveling` + `cross_page_table_cell_merge`（[`llm_aided.py:80`](../MinerU/mineru/backend/postprocess/llm_aided.py#L80)）。
4. **模型/引擎**：换 VLM 引擎（vLLM 高吞吐 / LMDeploy 国产平台 / llama.cpp CPU）或换硬件（GPU/显存）。
5. **数据侧**：用困难样本微调或补充金标集；参考 MinerU 的 DataFlow 数据准备管线。

> 关键判断：**准确率低时先改「路由和后处理」，而不是盲目升档**。升档是成本最高的杠杆，且 Advanced 不是 Standard 的超集。

### 9.4 置信度与人工复核门禁

**先分清：置信度 ≠ 准确率。** 置信度是模型对**单条预测**的自评概率，准确率是在有 ground-truth 的数据集上算的整体正确率。**没有任何置信度分数能保证 100% 准确**；100% 只能靠人工复核本身，或对结构化字段加正则/字典等强规则校验。

**(1) 各工具置信度来源**

| 工具 | 置信度来源 | 能否直接拿到 | 是否校准 |
|---|---|---|---|
| MinerU | OCR 检测 DB box score + 识别 CTC 平均概率 | 否（仅内部过滤） | 否 |
| PaddleOCR | `ocr.ocr()` 返回 `[box, (text, score)]` | 是 | 否 |
| PP-Structure | 表格结构检测 score、KIE 字段置信度 | 部分（按组件） | 否 |
| PaddleOCR-VL / PP-StructureV3 | VLM 生成 token 概率/logprob 均值 | 通常不直接暴露 | 否 |

**(2) MinerU 的置信度（【源码事实】）**

- 识别置信度 = 非空字符 softmax 均值：`conf = float(prob[selection].mean())`（[`pp_ocr_v6_onnx.py:295`](../MinerU/mineru/model/ocr/pp_ocr_v6_onnx.py#L295)），默认 `drop_score=0.5`（[:263](../MinerU/mineru/model/ocr/pp_ocr_v6_onnx.py#L263)）。
- 检测置信度 = DB box score（[`db_postprocess.py:173`](../MinerU/mineru/model/ocr/db_postprocess.py#L173)）。
- 过滤阈值 `min_confidence=0.5`（[`results.py:18`](../MinerU/mineru/model/ocr/results.py#L18)），竖排噪声 `<0.8` 丢弃（[`ocr.py:232`](../MinerU/mineru/backend/analysis/pdf/ocr.py#L232)）。
- **不暴露到输出**：score 只在内部流转（[`results.py:92`](../MinerU/mineru/model/ocr/results.py#L92)、[`ocr.py:261`](../MinerU/mineru/backend/analysis/pdf/ocr.py#L261)），不进 MiddleJson——InlineSpan「不携带 bbox、score、字体」（[`current-medium.md:82`](../MinerU/docs/next/middle-json/current-medium.md#L82)）。

**(3) 正确做法：校准 + 分桶 + 抽检（不要找绝对阈值）**

```text
1. 建金标集（200~500 条，按业务分层）
2. 跑模型，记录每条预测的 score
3. 按 score 分桶，统计每桶真实 precision（得到校准曲线）
4. 定两个阈值：
     高置信阈值：precision ≥ 目标（如 99%）→ 自动通过，抽 5~10% 审计
     低置信阈值：全量人工复核；中间区间按风险抽样
5. 上线后持续抽检，回灌错例更新阈值
```

经验起点（**必须在自己数据上重新校准**）：`≥0.95` 大概率自动通过、`0.5~0.95` 抽检、`<0.5` 全量人工。厂商默认 0.5 只是「丢弃垃圾」的过滤线，不是「可靠线」。

**(4) MinerU 用户的落地路径**

| 路径 | 做法 | 适用 |
|---|---|---|
| A 改 MinerU 透传 score | `need_ocr_res["score"]` 已存在，在 MiddleJson `extensions["mineru"]` 加 per-block score 带出 | 控制源码、需与 MinerU 结果对齐 |
| B 直接调 PaddleOCR | `ocr.ocr(img, cls=False)` 拿 `[box, (text, score)]` 自建门禁 | 只需 OCR 置信度 |
| C 整体准确率+规则+抽检 | OmniDocBench/自建金标 + 正则/字典强校验 + 人工抽检 | 无逐条置信度、审计级验收 |

---

## 10. Demo 入口与运行

### 10.1 唯一可运行 demo

[`demo/demo.py`](../MinerU/demo/demo.py)（36 行，【源码事实】）：在项目根运行 `python -m demo.demo`，遍历 `demo/pdfs/*.pdf`，用 SDK 解析并保存。

核心逻辑（[`demo.py:21-30`](../MinerU/demo/demo.py#L21)）：

```python
result = parse(pdf_path, tier="standard", ocr_mode="auto", page_range="all")
result.save(FileBasedDataWriter(str(output_dir)))   # 输出 markdown + JSON
```

- 输入：`demo/pdfs/demo1.pdf`、`demo/pdfs/demo2.pdf`。
- 输出：`demo/output/<pdf-stem>/`（Markdown + JSON）。
- SDK 入口：`mineru.parser.parse`（[`parser/__init__.py`](../MinerU/mineru/parser/__init__.py)）。

### 10.2 SDK 最小示例（工程建议）

```python
from mineru.parser import parse
result = parse("paper.pdf", tier="standard", ocr_mode="auto", page_range="all")
print(result.markdown())                 # 惰性渲染 Markdown
print(result.to_dict())                  # MiddleJson 字典
```

### 10.3 其它入口

- CLI：`mineru-kit parse doc.pdf -o doc.md --tier standard`、`mineru parse doc.pdf --json`（Agent 渐进阅读）。
- HTTP：`/v1/tasks`（异步）、`/v1/file_parse`（可恢复同步）。
- WebUI：`mineru-kit webui`。
- 注意：`projects/` 已归档，无其它可运行示例项目（[`projects/README.md`](../MinerU/projects/README.md)）。

---

## 11. 速查表

一页回查：路径 → 职责 → 关键符号（均为【源码事实】）。

### 11.1 流水线

| 文件 | 关键符号 |
|---|---|
| [`mineru/backend/analyze.py`](../MinerU/mineru/backend/analyze.py) | `doc_analyze:32` `aio_doc_analyze:95` `_build_model_json:154` |
| [`mineru/backend/analysis/pdf/pipeline.py`](../MinerU/mineru/backend/analysis/pdf/pipeline.py) | `_prepare_analysis:44` `analyze_pdf:86` `_build_pdf_analysis_result:147` |
| [`mineru/backend/analysis/pdf/window.py`](../MinerU/mineru/backend/analysis/pdf/window.py) | `process_pdf_windows:791` `_process_pdf_window:619` `_prepare_pdf_window:362` `_finish_pdf_window:529` `_process_text_and_formulas:188` `_process_flash_ocr:133` |
| [`mineru/backend/postprocess/document.py`](../MinerU/mineru/backend/postprocess/document.py) | `model_json_to_middle_json:12` |
| [`mineru/backend/postprocess/llm_aided.py`](../MinerU/mineru/backend/postprocess/llm_aided.py) | `apply_llm_aided_postprocess:80` |

### 11.2 tier 与 parser

| 文件 | 关键符号 |
|---|---|
| [`mineru/parser/tier.py`](../MinerU/mineru/parser/tier.py) | `_EFFORT_BY_TIER:12` `effort_for_tier:20` `resolve_runtime_options:51` |
| [`mineru/types.py`](../MinerU/mineru/types.py) | `Tier:87` `TIERS:94` `TIER_ORDER:101` `DeploymentTier:137` |
| [`mineru/parser/mineru_parser.py`](../MinerU/mineru/parser/mineru_parser.py) | `MinerUParser:45` `parse:67` `_prepare_input:145` |
| [`mineru/parser/base.py`](../MinerU/mineru/parser/base.py) | `ParseResult:21` `DocumentParser:104` |
| [`mineru/integrations/docvortex.py`](../MinerU/mineru/integrations/docvortex.py) | `MinerUMetadata:48` `build_metadata:56` |

### 11.3 模型层

| 文件 | 关键符号 |
|---|---|
| [`mineru/model/layout/pp_doclayout_v2_base.py`](../MinerU/mineru/model/layout/pp_doclayout_v2_base.py) | `PP_DOCLAYOUT_V2_LABELS:26` `PPDocLayoutV2PostProcessor:133` |
| [`mineru/model/ocr/pp_ocr_v6_onnx.py`](../MinerU/mineru/model/ocr/pp_ocr_v6_onnx.py) | `TextDetectorONNX:64` `TextRecognizerONNX:249` `PPOCRv6ONNX:353` |
| [`mineru/model/mfr/pp_formulanet_plus_m_onnx.py`](../MinerU/mineru/model/mfr/pp_formulanet_plus_m_onnx.py) | `PPFormulaNetPlusMONNX:35` |
| [`mineru/model/table/rec/slanet_plus/main.py`](../MinerU/mineru/model/table/rec/slanet_plus/main.py) | `PaddleTableModel:153` |
| [`mineru/model/table/rec/unet_table/main.py`](../MinerU/mineru/model/table/rec/unet_table/main.py) | `UnetTableModel:269` |
| [`mineru/model/vlm/runtime.py`](../MinerU/mineru/model/vlm/runtime.py) | `ModelSingleton:49` `_create_model:229` |
| [`mineru/model/vlm/selector.py`](../MinerU/mineru/model/vlm/selector.py) | `resolve_vlm_engine:28` |
| [`mineru/model/runtime/device.py`](../MinerU/mineru/model/runtime/device.py) | `get_device:17` `resolve_small_model_backend:97` |
| [`mineru/model/runtime/hybrid.py`](../MinerU/mineru/model/runtime/hybrid.py) | `HybridLocalModelContext:422` |
| [`mineru/model/registry.py`](../MinerU/mineru/model/registry.py) | `MINERU_4_MODELS_TORCH:15` `MINERU_4_MODELS_ONNX:42` `model_repos_for_tier:133` |

### 11.4 文档与评估

| 文件 | 内容 |
|---|---|
| [`docs/next/architecture.md`](../MinerU/docs/next/architecture.md) | 架构与 ownership |
| [`docs/next/code-map.md`](../MinerU/docs/next/code-map.md) | 模块→职责 |
| [`docs/next/tiers.md`](../MinerU/docs/next/tiers.md) | 四档与默认选择 |
| [`docs/next/decisions/README.md`](../MinerU/docs/next/decisions/README.md) | 36 条 ADR + 模板 |
| [`docs/next/middle-json/current-medium.md`](../MinerU/docs/next/middle-json/current-medium.md) | MiddleJson schema 2.0 事实标准 |
| [`docs/en/reference/changelog.md`](../MinerU/docs/en/reference/changelog.md) | 完整版本历史 |
| [`docs/archive/performance/benchmarks/`](../MinerU/docs/archive/performance/benchmarks/) | 性能基准 JSON |
| [`tests/benchmarks/pdf_cpu_gaps.py`](../MinerU/tests/benchmarks/pdf_cpu_gaps.py) | 回归基准（tape 回放） |
| [`demo/demo.py`](../MinerU/demo/demo.py) | 唯一 demo |

---

## 附录：本手册与仓库的关系

- 本手册位于仓库外 `analysis/` 目录，不改动仓库任何文件。
- 源码链接为本地相对路径（`../MinerU/...`），在 VSCode Markdown 预览中可点击跳转定位。
- 与仓库外的另一份企业向报告 `MinerU-4.2.3-深度解析.md` 互补：那份用 GitHub 固定 commit 链接、面向企业落地；本手册用本地跳转链接、面向技术选型与工程借鉴。
