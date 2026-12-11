<div align="center">

# WearableDeviceAgents

**面向可穿戴设备健康数据分析的任务驱动型多智能体研究框架**

Multi-Intent Recognition · Task Decomposition · Explicit Dependencies · Structured Retrieval

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-2-E92063)
![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-4D6BFE)
[![License](https://img.shields.io/badge/License-MIT-2F855A)](LICENSE)

**简体中文** | [English](README_EN.md)

[项目概述](#项目概述) · [核心方法](#核心方法) · [合成数据集](#合成数据集) · [实验结果](#实验结果) · [快速开始](#快速开始)

</div>

<p align="center">
  <img src="assets/tables/zh-01-project-overview.svg" width="780" alt="项目概况: 项目关键指标：查询准确率、Token 降幅、意图覆盖率与意图多重集合 Jaccard。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table align="center">
  <tbody>
    <tr>
      <td align="center" width="25%"><h2>98.33%</h2><strong>查询准确率</strong><br><sub>1,500 个问题</sub></td>
      <td align="center" width="25%"><h2>54.35%</h2><strong>平均 Token 降幅</strong><br><sub>相对直接 LLM 查询基线</sub></td>
      <td align="center" width="25%"><h2>100.00%</h2><strong>意图覆盖率</strong><br><sub>180 个问题</sub></td>
      <td align="center" width="25%"><h2>94.37%</h2><strong>意图多重集合 Jaccard</strong><br><sub>180 个问题</sub></td>
    </tr>
  </tbody>
</table>

</details>

<sub>以上来自仓库历史实验输出的重新统计。查询准确率由 LLM 判分；意图覆盖率衡量参考意图类型的覆盖情况，不属于临床性能指标。</sub>

## 项目概述

WearableDeviceAgents 是一个面向结构化可穿戴设备健康记录的 LLM 多智能体研究框架，旨在通过自然语言完成复杂的健康数据查询、分析和健康支持建议生成任务。

与默认将全部记录交给单一 LLM 的方式不同，本框架将复杂问题拆分为独立意图与可执行任务，通过专业 Agent 协作完成任务，并聚合各意图的结果。

项目重点研究四项技术：

- **多意图识别与任务分解：** 识别查询、分析和建议意图，构建带任务类型的执行序列。
- **显式任务依赖建模：** 隔离不同意图的任务结果，默认仅传递当前任务显式依赖的前序结果。
- **结构化时间检索：** 将自然语言时间约束转换为日期列表，通过 Python 选择相关记录。
- **可追踪的多智能体执行：** 保留任务描述、依赖信息、中间回答、最终回答及 Token 使用量。

## 总体框架

<p align="center">
  <img src="assets/framework.png" width="900" alt="WearableDeviceAgents 总体框架示意">
</p>

<sub>原有总体框架示意图；当前代码中的显式依赖执行机制见核心方法章节。</sub>

<p align="center">
  <img src="assets/tables/zh-02-agent-roles.svg" width="780" alt="智能体职责: Manager、Query、Analyse 与 Advice Agent 的职责和源码入口。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">Agent</th><th align="left">核心职责</th><th align="left">实现</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><strong>Manager Agent</strong></td><td align="left" valign="middle">多意图识别、任务分解、依赖校验、专业 Agent 调度与结果聚合</td><td align="left" valign="middle"><a href="agent_s/manager_agent.py">manager_agent.py</a></td></tr>
    <tr><td align="left" valign="middle"><strong>Query Agent</strong></td><td align="left" valign="middle">时间约束解析、结构化记录选择与查询回答</td><td align="left" valign="middle"><a href="agent_s/query_agent.py">query_agent.py</a></td></tr>
    <tr><td align="left" valign="middle"><strong>Analyse Agent</strong></td><td align="left" valign="middle">结合查询证据与用户背景进行数据分析和多指标趋势总结</td><td align="left" valign="middle"><a href="agent_s/analyse_agents.py">analyse_agents.py</a></td></tr>
    <tr><td align="left" valign="middle"><strong>Advice Agent</strong></td><td align="left" valign="middle">根据用户背景及依赖任务结果生成结构化健康支持建议</td><td align="left" valign="middle"><a href="agent_s/advice_agent.py">advice_agent.py</a></td></tr>
  </tbody>
</table>

</details>

## 核心方法

### 1. 多意图识别

将用户问题 $Q$ 分解为有序的独立意图序列：

$$
Q\longrightarrow (I_1,I_2,\ldots,I_n)
$$

意图类型包括 `query`（查询）、`analyse`（分析）和 `advice`（建议）。Manager Agent 在任务描述中保留意图内容、时间条件与相关指标要求。

### 2. 显式任务依赖建模

对每个意图，任务序列构成有向无环依赖图 $G_i=(V_i,E_i)$，其中节点表示任务，有向边由前置任务指向依赖它的任务。

每个任务包含 `task_id`、`task_type`、`task_description` 和 `dependencies` 四个字段。

任务序列示例（非实际运行记录）：

```text
Intent: analyse activity and sleep trends
  t1: query   | Retrieve activity records | dependencies: []
  t2: query   | Retrieve sleep records    | dependencies: []
  t3: analyse | Compare activity and sleep trends
              | dependencies: [t1, t2]
```

当前 Manager Agent 对任务结构进行校验：

- 同一意图内任务 ID 唯一，依赖只能指向本意图中此前定义的任务。
- Query Task 无依赖；Analyse Task 至少依赖一个 Query Task，且只能依赖查询任务。
- 最终任务类型与原始意图类型一致。
- 每个意图维护独立的任务结果存储。

任务按校验后的顺序串行执行，根据任务类型确定性地选择专业 Agent。默认 `explicit` 模式下，非查询任务接收用户背景和明确依赖的前序任务结果；`all_previous` 模式提供同一意图中全部前序结果，为依赖传递模式对照实验提供接口。

Manager Agent 聚合各意图的最终任务回答，返回最终回答（`co_output`）、累计报告的 Token 数（`tokens_used`）、中间任务结果（`answer_dict_s`）与执行结构（`agent_tree_dict`）。

[Manager Agent 源码](agent_s/manager_agent.py)

## Query Agent

<p align="center">
  <img src="assets/query_agent.png" width="850" alt="Query Agent 查询流程示意">
</p>

Query Agent 将 LLM 时间语义解析与 Python 结构化数据筛选结合：

1. 以用户最后一条记录的日期作为相对时间表达的参考日期。
2. 通过 LLM 将自然语言问题中的时间约束解析为结构化日期列表。
3. 通过 Python 筛选对应日期记录，并将其与用户画像转换为可读上下文。
4. 基于筛选后的上下文生成自然语言查询回答。

当解析出的日期列表为空时，当前实现使用完整记录。日期筛选由 Python 完成，回答生成与分析仍由模型负责。

这一机制能够在识别出时间子集时避免向模型发送无关日期记录。历史查询评价表明，在保持较高 LLM 判分准确率的同时，平均 Token 消耗大幅下降。

[Query Agent 源码](agent_s/query_agent.py) · [数据转换](utils/convert_data.py)

## 合成数据集

仓库包含由 LLM 生成的智能手表用户画像与结构化可穿戴设备记录，用于研究实验。

<p align="center">
  <img src="assets/tables/zh-03-dataset-scale.svg" width="780" alt="合成数据集规模: 合成用户画像、用户记录文件、日期条目数量和覆盖日期范围。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">数据组成</th><th align="center">规模</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><a href="data/role_list_en_10000.json">合成用户画像</a></td><td align="center" valign="middle"><strong>10,000</strong></td></tr>
    <tr><td align="left" valign="middle"><a href="data/roles_data_en_10000/">用户记录文件</a></td><td align="center" valign="middle"><strong>1,000</strong></td></tr>
    <tr><td align="left" valign="middle">已公开记录中的日期条目</td><td align="center" valign="middle"><strong>29,561</strong></td></tr>
    <tr><td align="left" valign="middle">日期范围</td><td align="center" valign="middle">2026 年 3 月 1—31 日</td></tr>
  </tbody>
</table>

</details>

不同用户的记录数量有所不同；数据目录名称不代表实际公开的文件数量。

<p align="center">
  <img src="assets/tables/zh-04-data-categories.svg" width="780" alt="数据维度: 用户画像、日常活动、运动、睡眠和健康监测数据内容。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">数据维度</th><th align="left">内容</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">用户画像</td><td align="left" valign="middle">人口属性、生活习惯与病史</td></tr>
    <tr><td align="left" valign="middle">日常活动</td><td align="left" valign="middle">步数、热量、久坐次数</td></tr>
    <tr><td align="left" valign="middle">运动记录</td><td align="left" valign="middle">运动类型、持续时间、时间与能量消耗</td></tr>
    <tr><td align="left" valign="middle">睡眠</td><td align="left" valign="middle">入睡时间、睡眠时长与睡眠评分</td></tr>
    <tr><td align="left" valign="middle">健康监测</td><td align="left" valign="middle">血氧及房颤、早搏、睡眠呼吸暂停等合成事件指标</td></tr>
  </tbody>
</table>

</details>

所有数据为合成研究数据，不是真实患者记录或经过临床验证的数据集。数据集包含的字段与各 Agent 实际使用的字段不必完全一致。

[记录示例](data/roles_data_en_10000/role_data_1.json) · [用户画像生成](agent_s/generate_role_agent.py) · [可穿戴记录生成](agent_s/generate_data_agent.py)

## 实验结果

以下结果均由仓库保存的历史 JSON 输出重新统计，而非重新运行模型所得。直接 LLM 基线直接使用用户记录进行回答。已有输出不能确定历史实验的具体模型版本或依赖传递模式，因此不能将其作为当前显式依赖机制的消融结果。

### 1. 查询准确率与 Token 效率

**300 个合成用户、1,500 个问题**，查询准确率由 LLM 判分。

<p align="center">
  <img src="assets/tables/zh-05-query-efficiency.svg" width="780" alt="查询准确率与 Token 效率: Query Agent 与直接 LLM 基线的查询准确率和平均 Token 消耗对比。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">指标</th><th align="center">Query Agent</th><th align="center">直接 LLM</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">查询准确率</td><td align="center" valign="middle"><strong>98.33%</strong></td><td align="center" valign="middle">97.87%</td></tr>
    <tr><td align="left" valign="middle">平均每次查询 Token 数</td><td align="center" valign="middle"><strong>3,135.73</strong></td><td align="center" valign="middle">6,869.12</td></tr>
  </tbody>
</table>

</details>

在这组实验中，平均报告的 Token 消耗降低 **54.35%**，查询准确率提高 0.47 个百分点。

[评价代码](experiment/query_agent_evaluation/) · [历史判分数据](experiment/query_agent_evaluation/query_answer_judge.json)

### 2. 多意图识别

**30 个合成用户、180 个问题。**

<p align="center">
  <img src="assets/tables/zh-06-intent-metrics.svg" width="780" alt="多意图识别指标: 意图覆盖率 MIC 与意图多重集合 Jaccard 指标。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">指标</th><th align="center">结果</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">意图覆盖率（MIC）</td><td align="center" valign="middle"><strong>100.00%</strong></td></tr>
    <tr><td align="left" valign="middle">意图多重集合 Jaccard</td><td align="center" valign="middle"><strong>94.37%</strong></td></tr>
  </tbody>
</table>

</details>

设 $P$ 和 $R$ 分别为预测和参考意图集合（允许重复类型），意图覆盖率衡量不同参考意图类型的覆盖情况：

$$
\mathrm{MIC}=\frac{|\operatorname{set}(P)\cap\operatorname{set}(R)|}{|\operatorname{set}(R)|}
$$

多重集合 Jaccard 进一步考虑重复类型与额外预测，$c_k$ 表示类型 $k$ 的出现次数：

$$
J_{\mathrm{multi}}=\frac{\sum_k\min(c_k^P,c_k^R)}{\sum_k\max(c_k^P,c_k^R)}
$$

指标按问题取平均。覆盖率为 100% 并不代表每个预测意图集合都与参考完全一致。

[评价代码](experiment/mult_intent_task_evaluation/) · [历史预测结果](experiment/mult_agents_evaluation/mult_agent_answer_s.json)

### 3. 多智能体回答质量

**30 个合成用户、180 个问题**，采用 LLM 在 1–5 分量表上的平均评分。

<p align="center">
  <img src="assets/tables/zh-07-answer-quality.svg" width="780" alt="多智能体回答质量: 可信度、透明度和可操作性评分对比。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">评价维度</th><th align="center">WearableDeviceAgents</th><th align="center">直接 LLM</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">Trustworthiness（可信度）</td><td align="center" valign="middle"><strong>3.77</strong></td><td align="center" valign="middle">3.45</td></tr>
    <tr><td align="left" valign="middle">Transparency（透明度）</td><td align="center" valign="middle"><strong>3.94</strong></td><td align="center" valign="middle">3.06</td></tr>
    <tr><td align="left" valign="middle">Actionability（可操作性）</td><td align="center" valign="middle">3.00</td><td align="center" valign="middle"><strong>3.17</strong></td></tr>
  </tbody>
</table>

</details>

其中透明度评分差异最为突出。多智能体评价输入包含最终回答、提取的证据与任务执行轨迹，评分反映这一评价协议下的表现，而非仅对最终回答的比较。

[评分代码](experiment/mult_agents_evaluation/score_mult_agents.py) · [历史评分](experiment/mult_agents_evaluation/mult_agent_scores.json)

### 4. 多维趋势分析

**10 个合成用户、100 个问题**，采用相同的 LLM 评分量表。

<p align="center">
  <img src="assets/tables/zh-08-trend-analysis.svg" width="780" alt="多维趋势分析: 多维趋势分析中可信度、透明度和可操作性评分对比。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">评价维度</th><th align="center">WearableDeviceAgents</th><th align="center">直接 LLM</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">Trustworthiness（可信度）</td><td align="center" valign="middle"><strong>4.50</strong></td><td align="center" valign="middle">4.33</td></tr>
    <tr><td align="left" valign="middle">Transparency（透明度）</td><td align="center" valign="middle"><strong>4.14</strong></td><td align="center" valign="middle">3.92</td></tr>
    <tr><td align="left" valign="middle">Actionability（可操作性）</td><td align="center" valign="middle"><strong>1.65</strong></td><td align="center" valign="middle">1.62</td></tr>
  </tbody>
</table>

</details>

多智能体评分输入同样包含证据与任务轨迹。上述评分为研究评价指标，不代表医学诊断准确率或临床有效性。

[评分代码](experiment/mult_agents_evaluation/score_mult_dim_trend.py) · [历史评分](experiment/mult_agents_evaluation/mult_dim_trend_scores.json)

## 快速开始

### 安装环境

建议使用 Python 3.12（仓库指定 3.12.13）及独立虚拟环境。当前依赖清单面向 Windows，包含 `pywin32`，使用腾讯云 PyPI 镜像；其他平台可能需要调整平台相关依赖。

```bash
git clone https://github.com/yangkunpeng-coder/WearableDeviceAgents.git
cd WearableDeviceAgents
python -m pip install -r requirements.txt
```

### 模型配置

启动 Python 前设置进程环境变量。

Windows PowerShell：

```powershell
$env:DEEPSEEK_API_KEY = "YOUR_API_KEY"
```

Linux / macOS（准备好兼容依赖后）：

```bash
export DEEPSEEK_API_KEY="YOUR_API_KEY"
```

<p align="center">
  <img src="assets/tables/zh-09-environment-variables.svg" width="780" alt="模型环境变量: DeepSeek 与 AgentScope 模型配置所需的环境变量。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">环境变量</th><th align="left">用途</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><code>DEEPSEEK_API_KEY</code></td><td align="left" valign="middle">下方示例所用 DeepSeek brain 的 API 密钥</td></tr>
    <tr><td align="left" valign="middle"><code>DASHSCOPE_API_KEY</code></td><td align="left" valign="middle">可选，用于 AgentScope 配置中的 Qwen 模型</td></tr>
  </tbody>
</table>

</details>

当前 [DeepSeek brain](brain_s/deepseek_v4_pro.py) 调用 `https://api.deepseek.com` 的 `deepseek-v4-pro`。独立的 [AgentScope 配置](agent_s/agent_config.py) 使用 `deepseek-chat` 或 `qwen3-max`，也用于查询判分。上述为现有源码配置，不代表历史输出已确认使用这些模型。密钥通过进程环境变量读取。

### 调用多智能体分析

在仓库根目录执行以下 Python 示例，使用仓库内合成记录并调用模型 API。

```python
import json

from agent_s.manager_agent import ManagerAgent
from brain_s.deepseek_v4_pro import DeepseekV4ProBrain

with open(
    "data/roles_data_en_10000/role_data_1.json",
    encoding="utf-8",
) as f:
    role_data = json.load(f)

agent = ManagerAgent(
    brain=DeepseekV4ProBrain(),
    dependency_mode="explicit",
)

result = agent.run_agent(
    role_data_dict=role_data,
    content=(
        "Analyze my exercise frequency and sleep "
        "quality over the past three weeks."
    ),
)

print(result.co_output)
print("Tokens:", result.tokens_used)
print(json.dumps(result.agent_tree_dict, ensure_ascii=False, indent=2))
```

## 实验复现

仓库提供历史预测、评价脚本、评分输出和统计代码。安装依赖后，在仓库根目录运行以下命令，无需调用模型 API 即可统计已有查询、意图和趋势评价结果：

```bash
python -c "import os, runpy, sys; sys.path.insert(0, os.getcwd()); os.chdir('experiment/query_agent_evaluation'); runpy.run_module('experiment.query_agent_evaluation.statistics_query_result', run_name='__main__')"
python -c "import os, runpy, sys; sys.path.insert(0, os.getcwd()); os.chdir('experiment/mult_intent_task_evaluation'); runpy.run_module('experiment.mult_intent_task_evaluation.statistics_intent_result', run_name='__main__')"
python -c "import os, runpy, sys; sys.path.insert(0, os.getcwd()); os.chdir('experiment/mult_agents_evaluation'); runpy.run_module('experiment.mult_agents_evaluation.statistics_score', run_name='__main__')"
```

三个命令分别输出查询准确率及平均 Token 数、意图覆盖率及多重集合 Jaccard、趋势质量评分。通用回答质量均值可由 [mult_agent_scores.json](experiment/mult_agents_evaluation/mult_agent_scores.json) 中相应字段聚合计算。

重新运行推理或评分需要 API 密钥，并可能产生费用。实验脚本支持从已有输出继续运行，执行前请确认输入输出路径及续跑行为。

## 项目结构

<p align="center">
  <img src="assets/tables/zh-10-repository-structure.svg" width="780" alt="项目结构: 主要目录、实验模块、资源与依赖文件的职责索引。">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">路径</th><th align="left">职责</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><a href="agent_s/">agent_s/</a></td><td align="left" valign="middle">Manager、Query、Analyse、Advice 及合成数据生成 Agent</td></tr>
    <tr><td align="left" valign="middle"><a href="brain_s/">brain_s/</a></td><td align="left" valign="middle">LLM 适配接口</td></tr>
    <tr><td align="left" valign="middle"><a href="base_class/">base_class/</a></td><td align="left" valign="middle">Agent、Brain 与 Memory 基础抽象</td></tr>
    <tr><td align="left" valign="middle"><a href="data/">data/</a></td><td align="left" valign="middle">合成用户画像与可穿戴记录</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/query_agent_evaluation/">experiment/query_agent_evaluation/</a></td><td align="left" valign="middle">查询问题生成、直接基线、判分与统计</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/mult_intent_task_evaluation/">experiment/mult_intent_task_evaluation/</a></td><td align="left" valign="middle">多意图问题生成与评价指标</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/mult_agents_evaluation/">experiment/mult_agents_evaluation/</a></td><td align="left" valign="middle">多智能体回答、趋势实验、基线与评分</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/visual/">experiment/visual/</a></td><td align="left" valign="middle">任务结构可视化工具</td></tr>
    <tr><td align="left" valign="middle"><a href="assets/">assets/</a> · <a href="utils/">utils/</a></td><td align="left" valign="middle">框架图片与数据处理工具</td></tr>
    <tr><td align="left" valign="middle"><a href="requirements.txt">requirements.txt</a></td><td align="left" valign="middle">环境依赖</td></tr>
  </tbody>
</table>

</details>


README 排版规范见 [公式与表格样式指南](docs/README_VISUAL_STYLE.md)。

## 许可证

仓库代码采用 [MIT License](LICENSE)。外部模型与服务遵循各自的许可和使用条件。

## 免责声明

WearableDeviceAgents 是研究原型，不是医疗器械。合成数据、模型生成建议及实验评分不应用于疾病诊断、治疗或专业医疗决策。
