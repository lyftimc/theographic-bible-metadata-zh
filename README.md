# Theographic Bible Metadata — Simplified Chinese Edition (简体中文 · 和合本对齐)

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Upstream Commit](https://img.shields.io/badge/upstream-4886c5adb7-blue)](https://github.com/robertrouse/theographic-bible-metadata/tree/4886c5adb73e2237463cc35d3e97cb4a8614fabd)
[![Release](https://img.shields.io/badge/release-v1.0.0-green)](https://github.com/lyftimc/theographic-bible-metadata-zh/releases/tag/v1.0.0)

基于 [robertrouse/theographic-bible-metadata](https://github.com/robertrouse/theographic-bible-metadata)（锁定上游提交 `4886c5adb7`）构建的高精度简体中文圣经时空知识图谱外挂语言包（`i18n/zh-Hans/`）与开箱即用 SQLite 检索库（`theographic_zh.sqlite`）。

A publication-grade Simplified Chinese localization overlay (`i18n/zh-Hans/`) and ready-to-query SQLite knowledge graph (`theographic_zh.sqlite`) built on top of [robertrouse/theographic-bible-metadata](https://github.com/robertrouse/theographic-bible-metadata) (pinned at commit `4886c5adb73e2237463cc35d3e97cb4a8614fabd`), aligned 100% to the 1919 Public Domain Chinese Union Version (CUV / 和合本).

---

## 快速下载 / Quick Download

前往 **[Releases v1.0.0](https://github.com/lyftimc/theographic-bible-metadata-zh/releases/tag/v1.0.0)** 直接下载成品文件：

- **`theographic_zh.sqlite`**（26.02 MB）：开箱即用的只读 SQLite 知识图谱数据库（含 18 张规范化关联表、29,704 条联合圣经公会 UBS 官方中文语义词典词义与 SQLite FTS5 全文索引）。
- **`theographic-bible-metadata-zh-v1.0.zip`**（4.75 MB）：完整简体中文 JSON 叠加层（`i18n/zh-Hans/*.json`）与质检元数据归档。

---

## 构建方法与质检保证 / Methodology & Quality Assurance

为避免机器翻译在圣经专有名词、神名称谓和年代学上的幻觉误差，本数据集采用多源确定性锚定 + 受约束翻译 + 全量自动化核验流程构建：

1. **全本经文无损对齐与安全 `{{GOD}}` 开关**：
   - 将上游 66 卷、1,189 章、**31,102 节**经文与 1919 年公有领域《圣经和合本》100% 对齐（`missing: 0`），显性标注和合本原生合节与节号差异。
   - 依据 1919 和合本原版敬称标记（`\u3000神`），在经文、事件与百科正文中植入边界安全的 `{{GOD}}` 占位符，可一键无损切换「神」/「上帝」版本，对「神迹」「假神」「外邦神」「诸神」「女神」等 30 余类复合词**零误伤**。
2. **4,387 个专有名词 100% 确定性锁定（零 AI 自由译名）**：
   - 全部 **3,068 个人物**、**1,296 个地点**与 **23 个族群**的主译名在翻译正文前即完成权威锁定：综合 [STEPBible Data (TIPNR)](https://github.com/STEPBible/STEPBible-Data)、[联合圣经公会开放许可中文词典 (UBS SDBH / SDGNT)](https://github.com/ubsicap/ubs-open-license)、[信望爱 Strong's 索引 (FHL)](https://www.fhl.net/main/fhl/fhl8.html) 及 1919 和合本逐节回溯三重交叉锚定，并辅以 118 条人工逐条核定。
   - 同步保留**思高本别名**与和合本异体字搜索索引（支持搜索「达味」「梅瑟」直达「大卫」「摩西」）。
3. **历史事件与年代学透明标注**：
   - 501 条历史事件标题与 25 条上游备注全部人工精译；原库采用 Floyd Nolen Jones 传统纪年体系，特在 8 个核心争议历史节点附注主流圣经学界对照说明（`scholarly_chronology_note`）。
4. **百科正文受约束译校与全量回检**：
   - 4,863 条人物/地理/事件百科正文均在注入锁定和合本专名映射表的强约束下完成翻译与清洗。
   - 自动化回检指标：人物正文包含自身标准和合本主名 **3,067 / 3,067（100.0%）**，地点正文包含自身标准和合本主名 **1,295 / 1,295（100.0%）**，24 组常见非和合本/思高本译名在正文出现次数为 **0**，错误「上帝」复合词为 **0**，外键断链为 **0**。
5. **非侵入式叠加架构（Non-Invasive Overlay）**：
   - 所有 JSON 均按上游 `osisRef`、`personLookup`、`placeLookup`、`eventID` 稳定键索引，保留完整关系骨架，便于跟踪上游勘误或衍生繁体中文版（`zh-Hant`）。

---

## 数据规模与表结构 / Dataset & SQLite Schema (`theographic_zh.sqlite`)

| Table / 数据表 | Rows / 行数 | Description / 说明 |
|---|---:|---|
| `books` | 66 | 66 卷书目、中英文缩写与旧新约分类 |
| `chapters` | 1,189 | 章节标题与出场人物/地点统计 |
| `verses` | 31,102 | OSIS 经节索引、1919 和合本经文、`{{GOD}}` 模板与传统年代 |
| `people` | 3,068 | 人物主名、消歧、生卒年、思高别名、Strong's、原文字根与深度传记 |
| `places` | 1,296 | 地点主名、地貌类型、经纬度、考古可信度与地理百科 |
| `people_groups` | 23 | 圣经主要民族/族群概览 |
| `events` | 501 | 历史事件、传统年代、时长与学界纪年对照注记 |
| `verse_people` | 28,272 | 经节 ↔ 人物双向关联表 |
| `verse_places` | 7,536 | 经节 ↔ 地点双向关联表 |
| `event_verses` | 18,659 | 历史事件 ↔ 经节关联表 |
| `event_participants` | 4,152 | 历史事件 ↔ 参与人物（人物一生时间线） |
| `event_locations` | 2,431 | 历史事件 ↔ 发生地点（地点历史事件轴） |
| `person_relations` | 8,927 | 人物家族关系网（父、母、配偶、子女、同胞等） |
| `person_groups` | 843 | 人物 ↔ 所属族群 |
| `place_hierarchy` | 755 | 地理空间层级（所属区域、下属地点、周边地点） |
| `person_chapters_written` | 1,192 | 圣经作者 ↔ 所著章节 |
| `ubs_lexicon` | 29,704 | 联合圣经公会官方简体中文希伯来/希腊语语义词典（4 位补零 Strong's） |
| `entity_search_fts` | 4,865 | SQLite FTS5 多译名全文检索虚表 |

---

## 使用示例 / Quick Usage

```python
import sqlite3

con = sqlite3.connect("theographic_zh.sqlite")

# 1. 查询撒母耳记上 17:1 出场的人物
for row in con.execute("""
    SELECT p.zh_name, p.en_name, p.verse_count
    FROM verse_people vp JOIN people p ON vp.person_slug = p.slug
    WHERE vp.osis_ref = '1Sam.17.1'
"""):
    print(row)

# 2. 按「上帝版」渲染经文或传记（零误伤神迹/假神等复合词）
text_shen, tmpl = con.execute(
    "SELECT text_shen, text_template FROM verses WHERE osis_ref = 'Gen.1.1'"
).fetchone()
text_shangdi = (tmpl or text_shen).replace("{{GOD}}", "上帝")
print(text_shen, "->", text_shangdi)
```

---

## 目录结构 / Repository Layout

```text
.
├── i18n/zh-Hans/              # 8 份标准简体中文 JSON 叠加层
│   ├── books.json
│   ├── chapters.json
│   ├── verses.json
│   ├── people.json
│   ├── places.json
│   ├── peopleGroups.json
│   ├── events.json
│   └── definitions.json
├── manifest.json              # 数据清单与上游 Commit 锁定信息
├── qa_report.json             # 自动化质检报告
├── ATTRIBUTION.md             # 完整开源数据源与署名说明
├── LICENSE                    # CC BY-SA 4.0 协议
└── README.md
```

---

## 协议与致谢 / License & Attribution

本衍生数据集与 SQLite 数据库遵循 **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** 协议开源。完整上游项目与版权声明请查阅 [ATTRIBUTION.md](./ATTRIBUTION.md)。

This derivative dataset is licensed under **CC BY-SA 4.0**. Full credits for [Theographic Bible Metadata](https://github.com/robertrouse/theographic-bible-metadata), [STEPBible Data (TIPNR)](https://github.com/STEPBible/STEPBible-Data), [United Bible Societies Open License Dictionaries](https://github.com/ubsicap/ubs-open-license), [FHL Bible Resources](https://www.fhl.net/main/fhl/fhl8.html), 1919 CUV (Public Domain), and OpenBible.info / Pleiades are documented in [ATTRIBUTION.md](./ATTRIBUTION.md).
