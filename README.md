# ML Learning

机器学习 & 深度学习算法学习项目 + LLM 工程作品集。

19 个 numpy 手写算法（18 个 ML / DL + 1 个因果推断）+ 18 个环境模型脚本 + 90+ 篇科普文章（AI 史 / 算法 / LLM 工程 / 工程 / 环境 / 因果推断），多数模型配有对应文章与可复现代码。

> 求职叙事与发文计划：见 `_local/plan.md`（本地文件，未跟踪）。
>
> **当前展示项目**：3 个大模型应用项目并排——生态环境法典智能问答（RAG）+ 环保申报智能助手（Agent）+ 环境违法严重程度识别（微调）。三者平级，不设主旗舰。

## 项目结构

```
├── models/              # 19 个手写算法 + 18 个环境模型脚本
├── notebooks/           # 训练 & 可视化 Jupyter notebook
├── projects/
│   ├── ml_playground/          # FastAPI + Gradio 统一平台（已登记 15 个算法）
│   ├── lora_finetune/          # QLoRA 微调演示（Qwen2.5-0.5B + 4-bit）  ← 简历项目 3
│   ├── env_agent/              # LangGraph Agent（5 工具编排）             ← 简历项目 2
│   ├── evals/                  # 三个主项目的契约测试 + 一条命令复现
│   ├── llm_streaming/          # 流式输出复现（llm/17 配套）
│   ├── llm_injection_guard/    # Prompt Injection 6 层防线（llm/18 配套）
│   ├── quality_compliance_assistant/  # QMS 质量合规助手（本机专属，暂无文章）
│   ├── env_standards_mcp/      # GB 36600-2018 标准查询 MCP server（本机专属，暂无文章）
│   ├── power_bi_recall_dashboard/     # Power BI 召回作品（本机专属，暂无文章）
│   ├── rust_dbscan/            # Rust 重写 DBSCAN（本机专属，暂无文章）
│   ├── rust_pyo3_dbscan/       # PyO3 绑定层（本机专属，暂无文章）
│   ├── rust_embedding_service/ # Qwen2.5 embedding 微服务（本机专属，暂无文章）
│   ├── wali_cmd/               # 微信小程序（源码在独立仓库）
│   └── gb15618/                # 行业案例（源码在独立仓库）
├── 环境法律法规智能问答系统/   # RAG 法典智能问答（ChromaDB + BGE）        ← 简历项目 1
├── articles/            # 学习记录（独立 git 仓库）
├── scripts/             # 封面图 / 出图 / notebook 生成脚本（按系列子目录）
├── tools/               # 统一检查入口（check_all.py）
├── docs/
│   ├── adr/             # 决策记录（一条一文件，约束 → 裁定 → 后果）
│   └── agents/          # 新项目开工清单
├── GLOSSARY-MAP.md      # 术语地图，指向 4 份 context 术语表
├── data/                # 数据集
├── 环保类知识库LLM Wiki/      # YoudaoNote LLM Wiki
├── _local/              # 发文计划 + 求职叙事（gitignored）
├── requirements.txt
└── .gitignore
```

> 外部仓库（独立 git 项目，不在本仓里）：
> - `gb15618` 源码：[github.com/HuangWuwutelling/gb15618](https://github.com/HuangWuwutelling/gb15618)
> - `fund-tracker` 源码：[github.com/HuangWuwutelling/fund-tracker](https://github.com/HuangWuwutelling/fund-tracker)
> - `battle-city` 源码：[github.com/HuangWuwutelling/battle-city](https://github.com/HuangWuwutelling/battle-city)
> - `boundary-file-maker` 源码：[github.com/HuangWuwutelling/boundary-file-maker](https://github.com/HuangWuwutelling/boundary-file-maker)
> - `parcel-area-checker` 源码：[github.com/HuangWuwutelling/parcel-area-checker](https://github.com/HuangWuwutelling/parcel-area-checker)

## 仓库边界

这个仓只放公开内容：

- **文章正文不在这里**。文章在 `articles/`（本机独立仓），发布走公众号流程。
- **进 GitHub 的**：README、术语表、ADR 与开工清单、`tools/` 检查入口、
  `models/` `notebooks/` `data/`、有已发布文章支撑的项目、**文章引用到的复现脚本**
  （`scripts/` 里只放行这 13 个文件，白名单见 `docs/agents/publish-rules.md`）。
- **不进 GitHub 的**：本机私有目录 `_local/`、`docs/superpowers/`、封面与出图脚本，
  以及 6 个还没发文章的副线项目（上面的树里标了「本机专属」）。

一句话判定：**一个项目进 GitHub 的条件是有一篇已发布文章支撑它。**
副线项目写出文章后再转正，规则见 `docs/agents/publish-rules.md`。

## 文章系列

### AI 大模型知识线 (`articles/ai-history/`)

千字科普短文，不涉及代码。三段：00-11 大模型怎么走过来的（历史与通识）；12-13 模型内部怎么工作（算力 / 显存约束）；14 起怎么把它装进产品（应用工程判断）。

| # | 文章 | 说明 |
|---|------|------|
| 00 | **WALL·E 的学习曲线**——从拾荒机器人到 AI 笔记 | 用 WALL·E 的进化弧线引出 AI 发展的主线 |
| 01 | **AI 70 年：从图灵到大模型时代** | 一张时间线串起 11 个关键节点 |
| 02 | **AI 三起两落：同一个剧本，三个变量** | 三次热潮的重复模式，以及三个改变剧本的变量 |
| 03 | 当 AI 走出科技公司：ChatGPT 与 DeepSeek 的启示 | 普及的两个层级：交互 + 成本 |
| 04 | 从词向量到大模型：NLP 进化路线图 | One-hot → Word2Vec → RNN → Transformer → BERT/GPT |
| 05 | 从 28% 到 2%：一场计算机视觉的革命 | LeNet → AlexNet → VGG/ResNet → ViT → 多模态；ImageNet 错误率从 28% 跌到 2% |
| 06 | **深度学习三巨头的三十年**：Hinton、LeCun、Bengio 的坚持与分野 | 2018 图灵奖 + 2024 诺奖；30 年寒冬坚持 |
| 07 | AlphaGo → AlphaFold：AI 改变科学的两次证明 | 1997 深蓝"算"出胜利、2024 诺奖"发现"科学 |
| 08 | **Hassabis 传：从国际象棋神童到诺贝尔化学奖** | 4 岁学棋 → 创办 DeepMind → AlphaGo → AlphaFold → 2024 诺奖 |
| 09 | **Token：LLM 的最小单元** | 从字符到 BPE：LLM 看到了什么、读懂了什么 |
| 10 | **RLHF 的 5 年：1.3B 模型怎么打败 175B** | SFT → Reward Model → PPO 三阶段 |
| 11 | **Scaling Law 走到头：越大≠越聪明** | 从 Kaplan 到 Chinchilla，三面墙堵住 scaling |
| 12 | **上下文越长越占显存：KV Cache 这笔账怎么算** | 从重算到缓存：一个 token 占多少、为什么随上下文线性涨 |
| 13 | **4-bit 量化：显存省 2.75 倍，这笔账怎么算** | 官方说省 4 倍、实算 2.75 倍：省几倍 = 16 ÷ 平均每权重占几位 |
| 14 | **规则还是模型？先看能不能判对错** | 先看输出能不能被规则自动判对错：能，交给规则；不能，交给模型，人读结果 |
| 15 | **上下文窗口塞得下，模型就用得上吗** | 窗口只看装不装得下；装得下不等于用得上，五段内容按来源定可信与去留 |
| 16 | **有了 1M token 上下文，为什么还要 RAG** | 窗口够大只让整个语料库能塞进去；RAG 的作用是筛选出相关的几块，筛选有收益也有代价，有些活儿筛选不出来 |

### 算法线 (`articles/ml/`) — 已实现算法

从 numpy 手写到深度学习，每个算法包含原理推导与代码实现。

| # | 算法 | 模型文件 |
|---|------|----------|
| 00 | ML 算法选型指南 + ML Playground 介绍 | — |
| 01 | 线性回归（单变量 → 多变量） | `models/linear_regression.py` |
| 02 | 岭回归与 Lasso（L1/L2 正则化） | `models/ridge_regression.py` / `models/lasso_regression.py` |
| 03 | 逻辑回归（二分类） | `models/logistic_regression.py` |
| 04 | 决策树（CART 分类树） | `models/decision_tree.py` |
| 05 | 随机森林（Bagging + 随机特征） | `models/random_forest.py` |
| 06 | GBDT（梯度提升，串行回归树） | `models/gradient_boosting.py` |
| 07 | K-Means（Lloyd 算法） | `models/kmeans.py` |
| 08 | DBSCAN（密度聚类） | `models/dbscan.py` |
| 09 | SVM（SMO + 核技巧） | `models/svm.py` |
| 10 | PCA（主成分分析，SVD 分解） | `models/pca.py` |
| 11 | MLP（多层感知机，反向传播） | `models/mlp.py` |
| 12 | CNN（卷积神经网络，im2col） | `models/cnn.py` |
| 13 | RNN / LSTM（循环神经网络，BPTT） | `models/rnn.py` |
| 14 | Word2Vec（Skip-gram + Negative Sampling） | `models/word2vec.py` |
| 15 | Transformer（Decoder-only，自注意力） | `models/transformer.py` |
| 16 | AutoEncoder（编码器-解码器，无监督降维） | `models/autoencoder.py` |
| 17 | kNN（k 近邻分类，懒惰学习） | `models/knn.py` |

> 倾向得分匹配（PSM）属因果推断方法，文章见因果推断线 `01`（代码 `models/propensity_score_matching.py`）。

### LLM 工具链线 (`articles/llm/`)

RAG、AI Agent、Prompt Engineering、Fine-tuning 等 LLM 工程实践。

| # | 文章 | 涉及概念 |
|---|------|---------|
| 01 | AI Agent 入门 | Agent, Tool Calling |
| 02 | RAG 实战：环境法典智能问答 | RAG, ChromaDB, DeepSeek |
| 03 | LLM Wiki：用 AI 构建知识库 | LLM Wiki, YoudaoNote |
| 04 | ML 入门 | ML 基础概念 |
| 05 | 你写的 Prompt 为什么不 work？5 个反模式自查 | Prompt Engineering |
| 06 | 从 Chain 到 Graph：一个环境申报 Agent 怎么把流程画成图 | LangChain, LangGraph, Tracing, env_agent |
| 07 | LoRA 微调：用 4GB 显卡微调大模型 | LoRA/QLoRA, PEFT, Qwen2.5-0.5B |
| 08 | 向量数据库：不只是 RAG 的存储 | Vector DB, Embedding, BGE, ChromaDB |
| 09 | 我给 AI 请了个环保顾问（LangGraph 构建排污许可申报 Agent） | Agent + RAG + Tools + Gradio |
| 10 | 让 AI 学会"一次只问一个问题"（System Prompt 中的决策状态机） | Prompt Engineering, System Prompt |
| 11 | 把法规喂给 AI（从 HTML 到向量检索的全链路实现） | RAG, ChromaDB, BGE |
| 12 | RAG 评估实战（RAGAS） | RAG Evaluation, RAGAS |
| 13 | 向量数据库进阶：Hybrid+Rerank 让法典问答 context_recall 从 0.35 推到 0.40 | Hybrid Search, BM25, RRF, Cross-Encoder, HNSW |
| 14 | MCP 协议：统一 LLM 工具调用的标准接口 | MCP, JSON-RPC 2.0, stdio / HTTP+SSE |
| 15 | 从 demo 到生产，你的 LLM 项目卡在哪一层？ | System Design, 3 层级（demo/上线/撑量）, 决策树（RAG / Agent / 微调）, 8 件事清单 |
| 16 | 让 LLM 必返回 JSON：3 种方法把输出约束为 JSON | Structured Output, Function Calling, JSON Schema, Constrained Decoding, Pydantic, retry 循环 |
| 17 | 为什么 ChatGPT 逐 token 输出：LLM 流式输出的本质与拼装 | SSE, FastAPI streaming, fetch+ReadableStream, transformers TextIteratorStreamer, TTFT, TPOT |
| 18 | 为什么 ChatGPT 会被骗：6 层防线抵御 Prompt Injection | 输入预处理, 攻击检测, Prompt 隔离, System 加固, 输出验证, 行动沙盒, Qwen2.5-0.5B |
| 19 | RAG 评测能信几分：4 件事读 RAGAS 数字（分母/步长/噪声/复现性） | RAGAS, 23 题集分母实为 20, 聚合步长 0.05, 同配置重跑噪声 0.033, 四模式召回判定完全相同 |

### 项目工程线 (`articles/engineering/`)

从项目实战中总结的工程经验。

| # | 文章 |
|---|------|
| 01 | FastAPI 入门（以 ML Playground 为例） |
| 02 | Linux 服务器部署：从 SSH 到 systemd |
| 03 | Docker 容器化：一次构建，到处运行 |
| 04 | Docker Compose：多服务编排实战 |
| 05 | 一个人用 vibe coding 做小程序：步骤与架构 |
| 06 | 139 条数据的小程序搜索，真的需要向量数据库吗 |
| 07-08 | fund-tracker：工具架构（4 层 + 5 个核心选型）+ 工具介绍（4 个核心功能 + 4 步上手）。外部仓库 [HuangWuwutelling/fund-tracker](https://github.com/HuangWuwutelling/fund-tracker) |
| 09 | Vibe coding 复刻坦克大战：0 张图片、0 个音频文件。三条纯代码解法（程序化绘制 fillRect / 双坐标系 13×13 tile + 26×26 cell / Web Audio 现合成），4573 行 TypeScript。外部仓库 [HuangWuwutelling/battle-city](https://github.com/HuangWuwutelling/battle-city) |

### 环境工程线 (`articles/env/`)

利用环境工程专业背景 + 编程能力，展示跨领域建模与分析。

| # | 文章 | 模型文件 |
|---|------|----------|
| 01 | 河流底泥镉污染分布 | `models/river_sediment_cd.py` |
| 02 | 大气镉沉降模拟 | `models/atmo_cd_deposition.py` |
| 03 | 洪水底泥镉农田输入 | `models/floodplain_cd_deposition.py` |
| 04 | 室内甲醛通风模型 | `models/indoor_formaldehyde.py` |
| 05 | 废石清理后底泥镉去哪了 | `models/floodplain_recovery.py` |
| 06 | 杜邦 C-8 污染案：科学如何论证工厂与健康的因果链 | — |
| 07 | 科学能排除因果吗？泡花碱厂调查的解读（C8 姊妹篇） | — |
| 08 | 电镀厂酸雾：从工艺产污到大气扩散与沉降 | `models/electroplating_acid_mist.py` |
| 09 | 电镀厂铬（Cr(VI)）：大气沉降与健康风险 | `models/electroplating_cr.py` |
| 10 | 甲酰胺是什么，它可能从哪里来 | — |
| 11 | 邻苯二甲酸酯：用了八十年的增塑剂，二十年监管路 | — |
| 12 | 微塑料：除了食物，外卖盒还给你加了什么料 | — |
| 13 | 从 PFOA 到 GenX：PFAS 家族为什么禁不完 | — |
| 14 | 一块农用地到底算不算污染？GB 15618-2018 的判定逻辑 | — |
| 15 | GB 15618 自动化评价工具：不用装 Python，exe 双击就能跑 | — |
| 16 | 麻疹为什么必须打疫苗，普通感冒不用：SEIR 与 R0 | `models/seir.py` |
| 17 | 屋顶光伏装多少，末端电压会越限？ | `models/pv_distribution.py` |
| 18 | 三氯乙烯/四氯乙烯：地下水看不见的羽流 | `models/groundwater_tce_pce.py` |
| 19 | 为什么西电东送，必须升到 ±1100 kV 直流？ | `models/uhvdc.py` |
| 20 | 从没在极地用过，POPs 是怎么到的北极？ | `models/pops_lrt.py` |
| 21 | 半衰期：为什么布洛芬 4-6 小时吃一次，而不是 24 小时 | `models/ibuprofen_pk.py` |
| 22 | 同一罐奶粉，为什么冲出来不一样？一个方程讲清溶解的原理 | `models/milk_powder.py` |
| 23 | 免费高速实施 14 年，几个值得看的数字 | — |
| 24 | 加宽道路不解堵：密度决定速度 | — |
| 25 | 没有事故高速也会堵车？NaSch 仿真验证密度决定速度 | — |
| 26 | 同样测出底泥高镉，为什么处置会分出三路？先定数、再定名、最后判源 | `models/sediment_cd_attribution.py` |
| 27 | 从坐标表到污染地块边界文件，三步生成 | — |
| 28 | 四步批量核对地块边界文件：面积和台账对得上吗，点落在边界里吗 | — |

> 另有图件脚本：`models/multi_metal_comparison.py`、`models/multi_metal_spatial.py`（多金属迁移对比与空间分布图）。

### 因果推断线 (`articles/causal/`)

经典论文配实际数据，每篇从零跑通一个因果推断方法。文章讲思路和结果，完整代码放 GitHub。

| # | 文章 | 涉及概念 |
|---|------|---------|
| 00 | 相关不等于因果：怎么从数据里找到因果关系？ | 因果推断概念、Pearl 因果阶梯、confounder |
| 01 | 推荐 v2 上线，业务组说 GMV 涨了 30%，这是 v2 带来的吗？ | PSM 倾向得分匹配、SMD 平衡性检验、ATT |
| 02 | 涨最低工资反而不裁员？DID 怎么算出 +2.75 FTE | DID 双重差分、平行趋势、ATT |
| 03 | 只差高考 1 分：一本线背后，断点回归如何识别精英大学入学的因果效应 | RDD 断点回归、带宽 ±20 分、LATE at cutoff |
| 04 | 加州人均卷烟 12 年腰斩，但同期全国都在降，合成控制法怎么把这层「背景」扣掉？ | SCM 合成控制、pre-treatment fit、post-ATT、placebo |
| 05 | 推荐系统 v2 上线 GMV 涨了 30%，因果图怎么挑出该调的变量？ | DAG 因果图、backdoor 准则 |
| 06 | 涨最低工资，出口复杂度反而升了？因果推断告诉你为什么 | DID 双重差分、企业出口复杂度、异质性效应 |

> **关于 notebook**：causal 系列 4 个 notebook（01/02/04/05）均 self-contained，clone 后在仓库根目录跑 nbconvert 即可复现；03 RDD 纯概念文无 notebook。

## 项目

| 项目 | 描述 | 类别 |
|------|------|------|
| **生态环境法典智能问答** | ChromaDB + BGE-small-zh-v1.5，法典 5 编 1242 条切 445 文本块；三层检索（BM25 + RRF + Cross-Encoder 重排）已落库，默认仍走向量检索；RAGAS 评估 + Web 界面 | 大模型应用 |
| **环保申报智能助手** | LangGraph ReAct 驱动 5 个工具（查法规 / 算排放 / 填表 / 出报告）+ Gradio 界面；12 条端到端用例工具选择 12/12 | 大模型应用 |
| **环境违法严重程度识别** | QLoRA 微调 Qwen2.5-0.5B，4-bit + LoRA r=16，4GB 显卡可跑；34 条留出集准确率 91.2% | 大模型应用 |
| **ML Playground** | FastAPI + Gradio 统一演示平台，已登记 15 个算法（`models/` 另有 RNN / Word2Vec / Transformer / AutoEncoder / PSM 未接入 demo） | 演示 |
| **GB 15618 评价工具** | 农用地土壤污染风险评价，库 + GUI + exe 三种分发 | 行业案例 |
| **地块边界文件制作工具** | 污染地块边界文件：坐标表转 Shapefile ZIP + 边界图片 JPG，CGCS2000 3 度带，浏览器本地处理；在线版 + 命令行版 | 行业案例 |
| **地块面积核对工具** | 边界文件批量核对：矢量面积 vs 台账面积（差异比阈值）+ 经纬度落区，13 位地块编码匹配，坏几何与重复另列清单；Windows 本地 exe，数据不出本机 | 行业案例 |
| **瓦力命令行速查** | 微信小程序，Linux/Windows 命令速查（139 条），含语法/示例/说明/类目浏览 | 副线 |
| LLM Wiki 知识库 | AI 自动构建的环保知识库（YoudaoNote） | 工具 |
| **fund-tracker** | 个人投资记录工具：4 层架构 + 5 个核心选型（无后端 + Zustand 单 store + 东方财富 JSONP + GitHub Pages + localStorage），纯前端；GitHub Pages 部署；源码在 [外部仓库 HuangWuwutelling/fund-tracker](https://github.com/HuangWuwutelling/fund-tracker) | 工程案例 |

## 快速复现

> 通用依赖安装与 notebook 启动命令见 `CLAUDE.md`「Quick Start」节。本节只列项目级启动命令。

```bash
# 静态一致性检查（命名规范 / 文章口径 / 术语表 / ADR / 契约测试）
python tools/check_all.py

# 三个主项目的契约测试（只读产物，秒级，不需要 key 和 GPU）
python projects/evals/run_all.py

# ML Playground（演示平台）
uvicorn projects/ml_playground.app:app

# RAG 法典智能问答（已定稿；详见子项目 CLAUDE.md）
cd "环境法律法规智能问答系统" && python app.py

# 环保申报智能助手（Agent；详见 projects/env_agent/README.md）
cd projects/env_agent && python init_chromadb.py && python app.py

# 环境违法严重程度识别（QLoRA 微调；详见 projects/lora_finetune/README.md）
python projects/lora_finetune/train.py

# GB 15618 评价工具（外仓，库 + GUI）
git clone https://github.com/HuangWuwutelling/gb15618.git
cd gb15618 && pip install -e . && python -m gb15618
# 或下载 Windows exe：https://github.com/HuangWuwutelling/gb15618/releases/latest

# fund-tracker 投资记录工具（外仓，纯前端 + GitHub Pages）
git clone https://github.com/HuangWuwutelling/fund-tracker.git
cd fund-tracker && npm install && npm run dev
# 或直接访问 https://huangwuwutelling.github.io/fund-tracker/
```