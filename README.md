# cn-law-hub — 中国法条与法律法规检索技能

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-blue.svg)](LICENSE)
[![Upstream: Apache 2.0](https://img.shields.io/badge/Upstream-Apache%202.0-lightgrey.svg)](LICENSE-APACHE-2.0)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-green.svg)](requirements.txt)

面向 AI Agent 与命令行的中国官方法律法规检索工具，直连 **10 个官方数据源**，支持法条精准定位、现行有效核验与批量采集导出。提供 **Agent Skill + CLI（主路径）** 与 **MCP Server（可选路径）** 两种接入方式，任选其一即可。

---

## 核心能力

- **10 个官方数据源直连检索与详情抽取**：覆盖法律、行政法规、规章、政策文件、党内法规、国防法规、税收法规、生态环境规章、司法发布文件与国际条约。
- **精准法条定位**：支持中文数字（含 `1010–1019` 与“二十万”等复杂写法）、阿拉伯数字、`第X条之一` 后缀以及条文内关键词过滤（`--grep`），采用精确归一化匹配。
- **时效状态核验与文档下载**：支持查看“有效 / 已修改 / 已废止 / 尚未生效”等状态，并可直接下载或解析官方 `.docx` / `.pdf` / `.doc` 文档。
- **跨多部法律条文检索**：`scripts/article_search.py` 支持按关键词跨多部法律检索条文，提供上下文展示、分页（`--offset`）、断点续传（`--resume`）与 JSON 输出。
- **安全与稳定性内置**：默认开启 SSL 证书校验与官方域名 SSRF 校验；内置分层本地缓存、限速器与请求重试机制。

---

## 支持的 10 个官方数据源

| 数据源 | MCP `source` | 脚本 | 官方站点 | 检索与过滤能力 |
|---|---|---|---|---|
| 国家法律法规数据库 | `npc` | `scripts/download.py` | `flk.npc.gov.cn` | 标题/正文检索、精确匹配、时效状态、条文定位与下载 |
| 国家规章库 | `gov_rules` | `scripts/gov_rules_crawler.py` | `www.gov.cn` | 部门规章 / 地方政府规章分类检索、分页与详情下载 |
| 外交条约库 | `treaty` | `scripts/treaty_crawler.py` | `treaty.mfa.gov.cn` | 全部 / 双边 / 多边条约库检索、分页与详情下载 |
| 国务院政策文件库 | `gov_policy` | `scripts/gov_policy_library.py` | `sousuo.www.gov.cn` | 标题/正文检索、相关性/时间排序、分类/年份/发文部门过滤 |
| 司法部行政法规库 | `moj` | `scripts/moj_law_crawler.py` | `xzfg.moj.gov.cn` | 标题/正文检索、状态过滤（全部/有效/废止）与详情抽取 |
| 党内法规库 | `party` | `scripts/party_law_crawler.py` | `www.12371.cn` | 关键词与分类检索、详情抽取 |
| 国防部法规文库 | `mod` | `scripts/mod_law_crawler.py` | `www.mod.gov.cn` | 关键词与分类检索、详情抽取（站点使用 HTTP） |
| 国家税务总局税务法规库 | `tax` | `scripts/tax_law_crawler.py` | `fgk.chinatax.gov.cn` | 关键词与分类检索、多页采集与详情抽取 |
| 生态环境部法规规章 | `mee` | `scripts/mee_law_crawler.py` | `www.mee.gov.cn` | 关键词与分类检索、详情抽取 |
| 最高人民法院发布栏目 | `court` | `scripts/court_law_crawler.py` | `www.court.gov.cn` | 关键词与分类检索、多页采集与详情抽取 |

> **说明**：`mod.gov.cn` 因标准 TLS 证书链校验无法通过，`scripts/mod_law_crawler.py` 默认使用 `http://` 访问。其余数据源默认使用 HTTPS 并开启 SSL 证书校验。

---

## 安装与接入

### 环境要求

- Python **3.10+**
- `.docx` 文件由 Python 标准库（ZIP + XML）直接解析，无需 `python-docx`。
- 如需解析旧版 `.doc` 文件，可按需安装系统工具 `antiword` 或 `catdoc`（Linux：`apt-get install antiword catdoc`；macOS：`brew install antiword catdoc`）。

### 获取代码与安装依赖

```bash
git clone https://github.com/wx-ls/cn-law-hub.git
cd cn-law-hub
pip install -r requirements.txt
```

### 方式一：Agent Skill（主路径，推荐）

将以下运行所需文件复制到你的 Agent skills 目录（例如 `~/.agents/skills/cn-law-hub/` 或 `~/.codex/skills/cn-law-hub/`）：

- `SKILL.md`
- `scripts/`
- `references/`
- `requirements.txt`
- `LICENSE`
- `LICENSE-APACHE-2.0`
- `NOTICE`

> 请务必一并保留 `LICENSE`、`LICENSE-APACHE-2.0` 和 `NOTICE`，以满足开源许可署名与声明要求。

环境配置与多 Agent 适配说明请参阅：

- [references/setup.md](references/setup.md)
- [references/codex_adapter.md](references/codex_adapter.md)
- [references/kimi_bridge_adapter.md](references/kimi_bridge_adapter.md)

### 方式二：MCP Server（可选路径）

MCP（Model Context Protocol，模型上下文协议）为可选接入方式，底层直接复用同一套爬虫与检索函数。安装依赖并启动 stdio 服务：

```bash
pip install "mcp>=2.0.0"

# macOS / Linux
python3 scripts/mcp_server.py

# Windows
python scripts/mcp_server.py
```

注册的 5 个 MCP 工具：

| 工具 | 说明与主要约束 |
|---|---|
| `search_laws(source, keyword, category, size)` | 统一检索 10 个官方数据源；`gov_rules`（部门规章 / 地方政府规章）与 `treaty`（全部 / 双边 / 多边）必传 `category`；`size` 范围 `1–200` |
| `get_law_detail(source, url)` | 拉取单条记录详情（`npc` 传 `bbbs` ID，其余传官方详情 URL） |
| `query_article(bbbs_id, query?, grep?)` | 按条文号或关键词检索国家法律法规数据库中的具体法条 |
| `preview_law(bbbs_id)` | 预览一部法律的结构、条数与编号格式 |
| `article_search(keyword, law_keyword?, max_laws?, context?)` | 跨多部法律检索条文关键词；`max_laws` 范围 `1–50`，`context` 范围 `0–5` |

MCP 服务默认使用 `fixed` 限速模式（5 req/s）。仓库根目录已提供 [.mcp.json](.mcp.json)；在 Windows 或非仓库根目录使用个人 MCP 配置时，建议将 `command` 改为 `python`（或虚拟环境 `python.exe` 绝对路径），并将脚本路径设为绝对路径。详见 [references/mcp_setup.md](references/mcp_setup.md)。

---

## 命令行常用示例

以下示例在 Windows 下可将 `python3` 替换为 `python`。

### 1. 国家法律法规数据库（`scripts/download.py`）

```bash
# 按标题检索并显示时效状态
python3 scripts/download.py --search "数据安全法" --range title --status

# 精确检索并仅输出详情链接
python3 scripts/download.py --search "民法典" --exact --urls-only

# 查看元数据或预览条文结构
python3 scripts/download.py --info <bbbs_id>
python3 scripts/download.py --preview <bbbs_id>

# 定位具体法条或按关键词过滤法条
python3 scripts/download.py --article "第三十八条" <bbbs_id>
python3 scripts/download.py --article "1010" <bbbs_id>
python3 scripts/download.py --grep "违约责任" <bbbs_id>

# 下载指定格式文档（注意输出扩展名为 .docx）
python3 scripts/download.py --download <bbbs_id> --format docx output.docx

# 限制每秒请求数
python3 scripts/download.py --search "劳动法" --rps 2
```

### 2. 跨多部法律条文检索（`scripts/article_search.py`）

```bash
python3 scripts/article_search.py "个人信息" --law "数据" --range title --max-laws 10 --context 1 --status

# 分页、断点续传与 JSON 输出
python3 scripts/article_search.py "行政处罚" --offset 10 --max-laws 10 --resume --rate-limit polite --json --no-cache
```

### 3. 国家规章库与外交条约库

```bash
# 国家规章库（部门规章 / 地方政府规章）
python3 scripts/gov_rules_crawler.py --search "网络安全" --categories 部门规章 --size 20 --max-pages 5 --page-size 10 --no-download -o gov_rules.json
python3 scripts/gov_rules_crawler.py --info <detail_url>

# 外交条约库（全部 / 双边 / 多边）
python3 scripts/treaty_crawler.py --search "引渡" --collections 双边 --size 20 --max-pages 5 --download -o treaties.json
python3 scripts/treaty_crawler.py --info <detail_url>
```

### 4. 国务院政策文件库与司法部行政法规库

```bash
# 国务院政策文件库
python3 scripts/gov_policy_library.py --search "人工智能" --range title --sort time --category <分类> --year 2025 --department <部门> --size 20 -o policies.json
python3 scripts/gov_policy_library.py --info <detail_url>

# 司法部行政法规库（--status: all / effective / invalid）
python3 scripts/moj_law_crawler.py --search "著作权" --range title --status effective --size 20 -o moj.json
python3 scripts/moj_law_crawler.py --info <detail_url>
```

### 5. 其余 5 个数据源爬虫

`party`、`mod`、`mee`、`tax`、`court` 均支持 `--search`、`--category`、`--size`、`--info`、`-o/--output`；其中 `tax` 与 `court` 额外支持 `--max-pages`（默认 `20`）。

```bash
python3 scripts/party_law_crawler.py --search "纪律处分" --size 10 -o party.json
python3 scripts/mod_law_crawler.py --search "国防" --size 10 -o mod.json
python3 scripts/tax_law_crawler.py --search "增值税" --size 10 --max-pages 5 -o tax.json
python3 scripts/mee_law_crawler.py --search "大气污染" --size 10 -o mee.json
python3 scripts/court_law_crawler.py --search "司法解释" --size 10 --max-pages 5 -o court.json
```

### 6. 地区与层级分类工具（`scripts/region_classifier.py`）

```bash
python3 scripts/region_classifier.py --classify "北京市海淀区"
python3 scripts/region_classifier.py --matrix output.csv
python3 scripts/region_classifier.py --test
```

---

## 缓存、限速与环境变量

通用 CLI 参数（适用于各爬虫脚本与 `download.py`）：

- `--rate-limit`：控制请求限速策略。
- `--no-cache`：跳过本地缓存直接请求源站。
- `--cache-stats`：查看本地缓存统计。
- `--cache-clear`：清空本地缓存。
- `--rps`（仅 `download.py`）：设置每秒请求上限。

| 环境变量 | 作用 |
|---|---|
| `CN_LAW_NO_CACHE=1` | 禁用本地缓存（兼容旧变量名 `NPC_LAW_NO_CACHE=1`） |
| `CN_LAW_CACHE_DIR=<path>` | 覆盖默认缓存目录（默认为用户主目录下的 `~/.cache/...`） |
| `CN_LAW_VERIFY_SSL=0` | 仅在特殊网络环境下关闭 SSL 证书校验（默认开启） |
| `CN_LAW_RUN_LIVE=1` | 允许运行直连 10 个官方数据源的实时冒烟测试 |

---

## 测试与验证

安装开发依赖并运行离线单元测试（未安装 `mcp>=2.0.0` 时，MCP 相关用例会自动跳过）：

```bash
pip install -r requirements-dev.txt
pytest -v
```

运行 10 个官方数据源的实时冒烟测试：

```bash
# macOS / Linux
CN_LAW_RUN_LIVE=1 CN_LAW_NO_CACHE=1 pytest tests/test_live_sources.py -v
```

```powershell
# Windows PowerShell
$env:CN_LAW_RUN_LIVE="1"; $env:CN_LAW_NO_CACHE="1"; pytest tests/test_live_sources.py -v
```

---

## 项目结构

```text
cn-law-hub/
├─ .gitignore
├─ .mcp.json
├─ CHANGELOG.md
├─ CITATION.cff
├─ LICENSE                      # 本衍生版本协议：MITNC-1.1
├─ LICENSE-APACHE-2.0           # 上游原始协议：Apache-2.0
├─ NOTICE                       # 上游与衍生权属声明
├─ README.md
├─ SKILL.md                     # Agent Skill 主入口说明
├─ pytest.ini
├─ requirements.txt
├─ requirements-dev.txt
├─ scripts/
│  ├─ download.py               # 国家法律法规数据库
│  ├─ article_search.py         # 跨法条关键词检索
│  ├─ gov_rules_crawler.py      # 国家规章库
│  ├─ treaty_crawler.py         # 外交条约库
│  ├─ gov_policy_library.py     # 国务院政策文件库
│  ├─ moj_law_crawler.py        # 司法部行政法规库
│  ├─ party_law_crawler.py      # 党内法规库
│  ├─ mod_law_crawler.py        # 国防部法规文库
│  ├─ tax_law_crawler.py        # 税务法规库
│  ├─ mee_law_crawler.py        # 生态环境部法规规章
│  ├─ court_law_crawler.py      # 最高人民法院发布栏目
│  ├─ region_classifier.py      # 地区与层级分类器
│  ├─ mcp_server.py             # 可选 MCP stdio 服务
│  └─ common/
│     ├─ __init__.py
│     ├─ cache.py
│     ├─ chinese_numerals.py
│     ├─ cli_utils.py
│     ├─ constants.py
│     ├─ docx_utils.py
│     ├─ file_io.py
│     ├─ logger.py
│     ├─ ratelimit.py
│     └─ text_utils.py
├─ references/
│  ├─ api_reference.md
│  ├─ batch_collection.md
│  ├─ codex_adapter.md
│  ├─ gov_policy_api_reference.md
│  ├─ gov_rules_api_reference.md
│  ├─ kimi_bridge_adapter.md
│  ├─ mcp_setup.md
│  ├─ page_structure.md
│  ├─ setup.md
│  └─ treaty_api_reference.md
└─ tests/
   ├─ conftest.py
   ├─ test_article_search.py
   ├─ test_cache.py
   ├─ test_common.py
   ├─ test_court_law_crawler.py
   ├─ test_download.py
   ├─ test_gov_policy_library.py
   ├─ test_gov_rules_crawler.py
   ├─ test_live_sources.py
   ├─ test_mcp_tools.py
   ├─ test_mee_law_crawler.py
   ├─ test_mod_law_crawler.py
   ├─ test_moj_law_crawler.py
   ├─ test_new_sources_contract.py
   ├─ test_party_law_crawler.py
   ├─ test_region_classifier.py
   ├─ test_tax_law_crawler.py
   └─ fixtures/
      ├─ court/
      ├─ gov_policy/
      ├─ mee/
      ├─ mod/
      ├─ moj/
      ├─ party/
      └─ tax/
```

---

## 致谢

- 上游项目：[ZongziForu/cn-law-hub](https://github.com/ZongziForu/cn-law-hub)（作者 `ZongziForu`）。
- 贡献者 `kasc0206`：贡献了七个官方数据源的爬虫/适配器实现。
- 参考项目 `Li2zon3`：[law-crawler-unified](https://github.com/Li2zon3/law-crawler-unified)（国家规章库与外交条约库实现参考）。

如需引用上游原始工作，请参阅仓库内的 [CITATION.cff](CITATION.cff)。

---

## 使用说明与免责声明

- 请合理控制检索频率，遵守各官方网站的服务条款与访问规范。
- 本工具仅提供公开官方法律法规数据的检索与整理能力，检索结果仅供参考，不构成正式法律意见。实际法律适用请以官方正式文本及专业法律人士意见为准。

---

## 开源协议

- 本衍生仓库（`wx-ls/cn-law-hub`）整体及 `wx-ls` 的修改部分采用 **MIT + No Capture License (`MITNC-1.1`)**（[LICENSE](LICENSE)，`SPDX-License-Identifier: LicenseRef-MITNC-1.1`）。
- 来自上游 `ZongziForu/cn-law-hub` 的原始部分仍保留 **Apache License 2.0**（[LICENSE-APACHE-2.0](LICENSE-APACHE-2.0)），第三方贡献权属与详细说明见 [NOTICE](NOTICE)。
