# AGENTS.md — ajaxsys/ai-news 内容公约

本仓库是个人主页的 AI 新闻公开数据（以后公开，GitHub Pages 服务）。维护本仓库的 AI Agent 须遵守以下规范。

## 目录结构

- `index.html` — 独立外壳（GitHub Pages 入口）：只含结构 + 样式 + 逻辑，不含任何新闻数据；先读 `news/manifest.json`，再按需加载对应日期 + 语言文件；数据失败时回退 jsDelivr 镜像；语言/主题偏好存 localStorage（站点共享键 `ai-news-lang` / `ai-news-theme`，主页与各专栏通用；无记录或读取失败时回退浏览器语言/跟随系统。2026-11-01 用户要求改，此前的「禁用 localStorage」是 artifact 环境的限制、Pages 不适用）
- `news/manifest.json` — 唯一可信的日期列表：latest、updated_at、dates（新到旧）、editions
- `news/<date>.<lang>.json` — 每日每语言一个文件（`zh` / `en` / `ja`），单语言扁平格式
- `radar/` — 「玩法雷达」专栏（见下节）：`radar/index.html` 独立外壳 + `radar/manifest.json` + `radar/<date>.<lang>.json` 三语数据
- `ai-trend/` — 「AI 开源周榜」专栏（见下节）：`ai-trend/index.html` 独立外壳 + `ai-trend/manifest.json` + `ai-trend/<date>.<lang>.json` 三语数据
- `ai-longevity/` — 「AI 长寿周报」专栏（见下节）：`ai-longevity/index.html` 独立外壳 + `ai-longevity/manifest.json` + `ai-longevity/<date>.<lang>.json` 三语数据
- `AGENTS.md` — 本文件
- `README.md` — 仓库说明

## 数据格式铁律

每语言文件顶层：`{"date":"YYYY-MM-DD","edition":N,"items":[...]}`。

每条资讯必须包含以下五个字段，缺一不可：

| 字段 | 说明 |
|---|---|
| `title` | 标题（该语言） |
| `summary` | 1~2 行摘要（该语言） |
| `url` | 该条新闻的真实原始出处链接，必须可溯源，**绝不编造**；缺失时用 web 搜索补上 |
| `source` | 来源名称（如 Reuters、TechCrunch） |
| `category` | 三选一，按文件语言取值：中文 `实验室` / `开发者` / `研究`；英文 `Labs` / `Developers` / `Research`；日文 `ラボ` / `開発者` / `研究` |

## 更新规则

- 每天 11:51 同步：新增当日三语文件，更新 `manifest.json`（latest、dates、editions、updated_at 用真实时间）。
- `manifest.json` 是唯一可信的日期列表；主页外壳先读 manifest，再按需加载对应日期+语言文件。
- 不要删除历史日期文件（归档保留）。

## 玩法雷达专栏（radar/，2026-10-31 开设）

- 定位：每天侦察全网，只收录具体、可动手的新玩法/新项目（AI 远程控制、多 agent 编排、组网、Apple Silicon 本地模型与家庭算力、事件驱动常驻 agent、隔离放权；偶有标 `outside` 的「圈外」项）。背景与目的写在专栏页的「关于这个专栏」一节（三语）。
- 数据格式：`radar/<date>.<lang>.json` 顶层 `{"date":"YYYY-MM-DD","items":[...]}`；每条含 `title`、`summary`、`url`（一手来源）、`source`、`outside`（布尔）。`radar/manifest.json` 为唯一可信日期列表（latest、updated_at、dates 新到旧）。
- 更新规则：由玩法雷达每日任务（约 20:51 JST）在有够格条目时同步——新增当日三语文件并更新 manifest；没有够格条目则不更新（不凑数）。历史文件不删。
- **公开版铁律**：专栏面向公众，只写「是什么 + 出处」，**绝不出现只对维护者个人的适配分析（如「为什么适合你」）、私人基础设施细节（主机名、地址、内网信息）**。聊天推送版与公开版是两套文案，勿混。
- 外壳行为与主页一致：最近 3 天日期直接展示、其余收进下拉菜单；语言为点击展开下拉切换（zh / en / ja），选择存 localStorage（站点共享键，与主页一致）。外壳只含结构+样式+逻辑，不内嵌数据，数据失败时回退 jsDelivr。

## AI 开源周榜专栏（ai-trend/，2026-11-01 开设）

- 定位：每周一期，追踪全网 AI 相关开源仓库的真实涨星：按过去 7 天新增 Star 排名，前十名上榜，逐周留档。背景与目的写在专栏页的「关于这个专栏」一节（三语）。
- 数据口径（铁律）：本周新增 Star = GitHub 官方 Trending 周榜页（github.com/trending?since=weekly 及各语言子页）统计的过去 7 天增星；累计 Star = 发榜日经 GitHub 官方 API 实测的 stargazers_count。**绝不编造或沿用第三方榜单的旧数字**；发榜前逐仓用 GitHub API 复核仓库存在与累计 Star。采集脚本在沙盒 `~/workspace/ai-trend-column/collect_trending.py`。数据源沿革：2026-11-01、11-02 两期用 OSS Insight 的 Star 事件数；该接口 2026-11-09 起持续 503、11-09 与 11-16 两期跳过；2026-11-19 经用户指示改用 GitHub 官方源（Trending 页 + API），两代口径不同、跨期数字不可直接横比。
- 数据格式：`ai-trend/<date>.<lang>.json` 顶层 `{"date":"YYYY-MM-DD","items":[...]}`；每条含 `rank`、`name`、`repo`（owner/name）、`summary`、`stars_week`、`stars_total`、`category`（按文件语言取值）、`url`（仓库地址）、`source`（固定 `GitHub`）。`ai-trend/manifest.json` 为唯一可信日期列表（latest、updated_at、dates 新到旧）。期号日期 = 发榜日（周一）。
- 收录范围：AI 相关仓库——Agent 工具与框架、本地模型与推理、AI 应用、语音与多模态、安全与审计、本地算力等。**排除**：越狱/破甲提示词类、绕过付费获取模型类、洗稿/作弊类，以及与 AI 无关的仓库（即使涨星更高也不收）。
- 更新规则：由每周任务（周一约 10:00 JST）同步——新增当期三语文件并更新 manifest，同时把主页外壳 feature4 卡的日期更新为当期日期。历史文件不删。
- **公开版铁律**：与 radar 相同——只写公开事实（是什么、数据、出处），绝不出现个人适配分析与私人基础设施细节。日语文案用规范日语词，不许中日混杂。
- 外壳行为与主页一致：最近 3 期直接展示、其余收进下拉菜单；语言为点击展开下拉切换（zh / en / ja），选择存 localStorage（站点共享键，与主页一致）；数据失败时回退 jsDelivr。

## AI 长寿周报专栏（ai-longevity/，2026-12-30 开设）

- 定位：每周一期，搜集过去 7 天 AI 生物科学在衰老与健康寿命上的最新研究进展。统一观点（2026-12-30 用户确认）：AI 长寿是 AI 生物科学在衰老与健康寿命上的应用层，方法底座同源（组学建模测量衰老、基础模型理解细胞状态、分子设计寻找干预、自动化实验验证），故按核心/底座/应用补充三层搜集。中文名「AI 长寿周报」、英文名「AI Longevity Weekly」、日文名「AI×長寿研究 週間レポート」（规范日语，绝不中日混杂）。背景与目的写在专栏页的「关于这个专栏」一节（三语）。
- 收录铁律：AI 必须是实质方法（测量/筛选/设计/预测/建模），不是文中提一句；主题限于衰老机制、生物年龄/衰老时钟、细胞重编程与再生、衰老细胞、geroprotector 靶点与药物发现、健康寿命干预、单细胞/蛋白/基因组基础模型在衰老上的应用。年龄相关疾病只在与衰老机制/时钟/干预直接相关时收。**底座层（AI 生物科学，2026-12-30 用户确认收紧版）**：蛋白结构预测与分子设计、基因组/单细胞/多组学基础模型、AI 药物发现平台、合成生物、自驱实验室与实验自动化，每期最多 3 条、排在核心层之后，summary 须写明迁移点（测量/靶点/干预/验证）。硬条件满足其一才收：①论文本身已把方法用在衰老/长寿问题上并产出结果；②是新能力且带湿实验验证、能改变衰老研究下一步能做什么。仅在摘要提及 aging、纯模拟、纯基础设施方法学一律不收。判例：SwitchCraft（可开关蛋白设计、湿实验验证）收；FuseMap（图谱整合、aging 仅为应用场景之一、无衰老新结论）不收；自驱实验室批次效应纯模拟研究不收。**补充题材（2026-12-30 用户指示）**：核心题材不足 5 条时，可补充 AI 机器人辅助老年人的进展——陪伴与认知辅助、移动与移位辅助、跌倒检测与预防、康复训练、护理搬运、居家监测等具身机器人，且须明确服务老年人；每期最多 2 条且不超过核心条目数，排在核心条目之后，category 标 `养老机器人`。须有可核查进展：同行评审/预印本、实地试点数据、监管批准、正式上市或部署规模；排除概念视频、通用人形机器人炒作、无老年人场景的一般家务/工业机器人。排除：泛健康养生、保健品营销、与衰老无关的一般医疗 AI、只有公司通稿无数据者（公司发布须有可核查数据并标注）。
- 来源铁律（最重要）：只认一手来源——期刊原文（Nature Aging/Nature/Cell/Science/Lancet Digital Health/npj Aging 等）、bioRxiv/medRxiv/arXiv 预印本原文、PubMed、大学/机构原始发布。绝不采用 SEO 聚合站/内容农场（如 immortal.info 一类重复编造「AI 鸡尾酒逆转衰老」的站点）；二手新闻转述不得作为唯一依据。每条必须打开原文核实标题、发表日期、关键数字与结论，`url` 给原文链接，绝不编造。日期以原文发表/提交日为准，不以聚合站转述日或机构宣传日为准。
- **写作铁律（普通人读得懂，2026-12-30 用户反馈首期「一头雾水」后定）**：读者不是这方面专家。每条必须用普通人读得懂的方式报道，固定四段：①问题是什么（和普通人的生活有什么关系）；②因为 AI 做了什么（AI 的具体作用，不堆方法名）；③取得了什么进展（关键数字须翻译成生活含义，如风险倍数、准确度指标要说明 0.5=瞎猜/1=完美）；④对人类有什么帮助、离实际应用还差多远。标题说人话（问题或结论），不用论文式标题；术语首次出现必须用一句话解释（如衰老细胞、虚弱）；禁止 LASSO、AUROC、C 指数、Spearman rho 等未解释的专业指标堆砌，方法细节只保留理解结论必需的。
- 证据标注（防炒作）：每条标注 `evidence`（证据等级，按文件语言取值：中文 `人体临床`/`人体队列`/`动物`/`细胞`/`计算`（养老机器人另用 `实地部署`/`人体试验`/`原型演示`）；英文 `Human Clinical`/`Human Cohort`/`Animal`/`Cells`/`Computational`（`Field Deployment`/`Human Trial`/`Prototype Demo`）；日文 `ヒト臨床`/`ヒトコホート`/`動物`/`細胞`/`計算`（`実地導入`/`ヒト試験`/`プロトタイプ実証`））、`stage`（发表类型：`同行评审`/`预印本`/`机构发布`；`Peer-reviewed`/`Preprint`/`Institutional Release`；`査読済み`/`プレプリント`/`機関発表`）、`ai_role`（AI 在哪一步，如衰老时钟建模、靶点筛选、分子设计、风险预测，三语对应）。页脚口径：预印本未经同行评审、动物/细胞结果不等于人体有效、不构成医疗建议。
- 数据格式：`ai-longevity/<date>.<lang>.json` 顶层 `{"date","window","items"}`，`window` 为覆盖区间（如 `"2026-12-17/2026-12-30"`）；每条含 `rank`（重要性序）、`title`、`summary`（普通人读得懂的四段：问题/AI 做了什么/进展/对人的意义与距离，见写作铁律）、`category`、`evidence`、`stage`、`ai_role`、`published`（原文发表日）、`url`（原文链接）、`source`（期刊/平台名）。`category` 固定集（按文件语言取值）：`衰老时钟`/`Aging Clocks`/`生物学的年齢推定`、`靶点与药物发现`/`Target & Drug Discovery`/`標的・創薬探索`、`重编程与再生`/`Reprogramming & Regeneration`/`リプログラミング・再生`、`基础模型`/`Foundation Models`/`基盤モデル`、`临床与队列`/`Clinical & Cohorts`/`臨床・コホート`、`数据与平台`/`Data & Platforms`/`データ・プラットフォーム`、`养老机器人`/`Eldercare Robotics`/`高齢者支援ロボット`（应用补充层专用）、`分子设计`/`Molecular Design`/`分子設計`、`实验自动化`/`Lab Automation`/`実験自動化`（底座层）。`ai-longevity/manifest.json` 为唯一可信日期列表（latest、updated_at 用真实 JST 时间、dates 新到旧）。期号日期 = 出刊日（周三）。
- 更新规则：由每周任务（周三约 10:51 JST）同步，覆盖过去 7 天；够格条目不足 3 条则跳过该周、不凑数。首期（2026-12-30）因圣诞周研究发布稀疏，覆盖近两周（2026-12-17~2026-12-30）并在 window 与专栏说明中明示，此后每周覆盖过去 7 天。去重：与往期各日期文件比对 url/DOI，不重复收录同一研究（预印本转正式发表且有实质新数据时可作进展更新并注明前情）。历史文件不删。
- **公开版铁律**：与 radar 相同——只写公开事实（是什么、数据、出处、证据标注），绝不出现个人适配分析与私人基础设施细节。三语文件内部绝不混杂语言，来源标注按版本语言写。
- 外壳行为与主页一致：最近 3 期直接展示、其余收进下拉菜单；语言为点击展开下拉切换（zh / en / ja），选择存 localStorage（站点共享键，与主页一致）；数据失败时回退 jsDelivr。

## 外壳（index.html）

- 外壳不内嵌新闻数据；改 UI 只改 `index.html`，不动 `news/` 数据格式。
- 外壳的特集卡片（Issue 01/02）为硬编码内容，更新时随外壳一起改。
- 外壳的生成工具存私有仓库 `ajaxsys/muse` 的 `projects/ai-news-program/` 下（`build_shell.py` + `shell.js` + `test-harness.js`）；改完工具后重新生成并推送 `index.html`。

## 铁律

- **绝不 push 机密信息**：token、密钥、凭证等绝不写入本仓库（本仓库以后要公开）。
- 处理程序不在本仓库，存私有仓库 `ajaxsys/muse` 的 `projects/ai-news-program/` 下。
- 推送语言按文件语言（zh/en/ja）；专有名词不必硬译。
