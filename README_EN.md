<div align="center">

# WearableDeviceAgents

**Task-Oriented Multi-Agent Framework for Wearable Health Analysis**

Multi-Intent Recognition · Task Decomposition · Explicit Dependencies · Structured Retrieval

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-2-E92063)
![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-4D6BFE)
[![License](https://img.shields.io/badge/License-MIT-2F855A)](LICENSE)

[简体中文](README.md) | **English**

[Overview](#overview) · [Methodology](#methodology) · [Dataset](#synthetic-dataset) · [Results](#experiments--results) · [Quick Start](#quick-start)

</div>

<p align="center">
  <img src="assets/tables/en-01-project-overview.svg" width="780" alt="Project at a Glance: Key project metrics: query accuracy, token reduction, intent coverage and intent multiset Jaccard.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table align="center">
  <tbody>
    <tr>
      <td align="center" width="25%"><h2>98.33%</h2><strong>Query Accuracy</strong><br><sub>1,500 questions</sub></td>
      <td align="center" width="25%"><h2>54.35%</h2><strong>Token Reduction</strong><br><sub>Mean query tokens vs. direct LLM</sub></td>
      <td align="center" width="25%"><h2>100.00%</h2><strong>Intent Coverage</strong><br><sub>180 questions</sub></td>
      <td align="center" width="25%"><h2>94.37%</h2><strong>Intent Multiset Jaccard</strong><br><sub>180 questions</sub></td>
    </tr>
  </tbody>
</table>

</details>

<sub>Historical results recomputed from saved experimental outputs. Query accuracy is LLM-judged; intent coverage measures recovery of reference intent types. These are not clinical performance metrics.</sub>

## Overview

WearableDeviceAgents is a task-oriented, LLM-powered multi-agent research framework for natural-language analysis of structured wearable-device health records.

Instead of always submitting complete wearable records to a single LLM, the framework decomposes complex questions into independent intents and executable tasks, coordinates specialized agents, and aggregates intent-level results.

The research focuses on four complementary capabilities:

- **Multi-intent recognition and task decomposition:** identify query, analysis, and advice intents and construct typed task sequences.
- **Explicit dependency modeling:** isolate intent-local task results and route only explicitly required preceding results in the default execution mode.
- **Structured temporal retrieval:** translate natural-language time constraints into date lists and retrieve the corresponding records in Python.
- **Traceable multi-agent execution:** retain task descriptions, dependency information, intermediate responses, final answers, and token usage.

## Framework

<p align="center">
  <img src="assets/framework.png" width="900" alt="WearableDeviceAgents framework illustration">
</p>

<sub>Original framework illustration. The explicit dependency execution mechanism in the current implementation is described in Methodology.</sub>

<p align="center">
  <img src="assets/tables/en-02-agent-roles.svg" width="780" alt="Agent Responsibilities: Responsibilities and source entry points for the Manager, Query, Analyse and Advice agents.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Agent</th><th align="left">Responsibility</th><th align="left">Implementation</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><strong>Manager Agent</strong></td><td align="left" valign="middle">Recognize intents, decompose tasks, validate dependencies, dispatch specialized agents and aggregate results.</td><td align="left" valign="middle"><a href="agent_s/manager_agent.py">manager_agent.py</a></td></tr>
    <tr><td align="left" valign="middle"><strong>Query Agent</strong></td><td align="left" valign="middle">Parse temporal constraints, select structured records and generate query answers.</td><td align="left" valign="middle"><a href="agent_s/query_agent.py">query_agent.py</a></td></tr>
    <tr><td align="left" valign="middle"><strong>Analyse Agent</strong></td><td align="left" valign="middle">Analyze retrieved evidence and user background, including multi-indicator trends.</td><td align="left" valign="middle"><a href="agent_s/analyse_agents.py">analyse_agents.py</a></td></tr>
    <tr><td align="left" valign="middle"><strong>Advice Agent</strong></td><td align="left" valign="middle">Generate structured health-support suggestions using user context and dependent task results.</td><td align="left" valign="middle"><a href="agent_s/advice_agent.py">advice_agent.py</a></td></tr>
  </tbody>
</table>

</details>

## Methodology

### 1. Multi-intent recognition

A user question $Q$ is decomposed into an ordered sequence of intents:

$$
Q\longrightarrow (I_1,I_2,\ldots,I_n)
$$

Each intent is classified as `query`, `analyse`, or `advice`. The Manager Agent retains each intent's content and its associated temporal and indicator constraints in task descriptions.

### 2. Explicit task dependencies

For each intent, the task sequence defines a directed acyclic dependency graph $G_i=(V_i,E_i)$, where vertices are tasks and directed edges point from prerequisites to dependent tasks.

Each task is represented by four fields: `task_id`, `task_type`, `task_description`, and `dependencies`.

Illustrative task sequence (not a recorded execution):

```text
Intent: analyse activity and sleep trends
  t1: query   | Retrieve activity records | dependencies: []
  t2: query   | Retrieve sleep records    | dependencies: []
  t3: analyse | Compare activity and sleep trends
              | dependencies: [t1, t2]
```

The current Manager Agent validates the following structural constraints:

- Task IDs are unique within an intent; dependencies refer only to earlier tasks within that intent.
- Query tasks have no dependencies; analysis tasks depend on one or more query tasks.
- The final task type matches the intent type.
- Each intent maintains its own task-result store.

Tasks execute sequentially in their validated order, with deterministic dispatch by task type. In the default `explicit` mode, non-query tasks receive only the preceding results explicitly named by their dependencies, alongside user background information. The `all_previous` mode exposes all earlier results in the same intent for dependency-mode comparisons.

The Manager Agent aggregates the terminal task answers across intents. Its return object contains the final answer (`co_output`), total reported tokens (`tokens_used`), intermediate task results (`answer_dict_s`), and execution structure (`agent_tree_dict`).

[Manager Agent implementation](agent_s/manager_agent.py)

## Query Agent

<p align="center">
  <img src="assets/query_agent.png" width="850" alt="Query Agent workflow illustration">
</p>

The Query Agent combines LLM-based temporal parsing with Python-based record selection:

1. Use the last recorded date as the reference date for relative temporal expressions.
2. Ask the LLM to extract a structured list of dates from the question.
3. Select the matching daily records in Python and convert the records and user profile into readable context.
4. Generate a natural-language answer from the selected context.

If the extracted date list is empty, the current implementation uses the full record. Date filtering is performed by Python; answer generation and analysis remain model-based.

This mechanism avoids supplying irrelevant dates to the LLM when a temporal subset is identified. Its historical query evaluation shows a substantial reduction in mean token consumption while maintaining a high LLM-judged accuracy.

[Query Agent implementation](agent_s/query_agent.py) · [Data conversion](utils/convert_data.py)

## Synthetic Dataset

The repository includes LLM-generated smartwatch user profiles and structured wearable records for research experiments.

<p align="center">
  <img src="assets/tables/en-03-dataset-scale.svg" width="780" alt="Synthetic Dataset Scale: Counts of synthetic profiles, user record files, dated entries and the covered date range.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Dataset component</th><th align="center">Scale</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><a href="data/role_list_en_10000.json">Synthetic user profiles</a></td><td align="center" valign="middle"><strong>10,000</strong></td></tr>
    <tr><td align="left" valign="middle"><a href="data/roles_data_en_10000/">User record files</a></td><td align="center" valign="middle"><strong>1,000</strong></td></tr>
    <tr><td align="left" valign="middle">Dated entries in the released records</td><td align="center" valign="middle"><strong>29,561</strong></td></tr>
    <tr><td align="left" valign="middle">Date range</td><td align="center" valign="middle">March 1–31, 2026</td></tr>
  </tbody>
</table>

</details>

Record counts vary by user. The dataset directory name does not indicate the number of released record files.

<p align="center">
  <img src="assets/tables/en-04-data-categories.svg" width="780" alt="Data Categories: Information represented by user profiles, daily activity, exercise, sleep and health monitoring.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Data category</th><th align="left">Included information</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">User profile</td><td align="left" valign="middle">Demographics, lifestyle, medical history</td></tr>
    <tr><td align="left" valign="middle">Daily activity</td><td align="left" valign="middle">Steps, calories, sedentary counts</td></tr>
    <tr><td align="left" valign="middle">Exercise</td><td align="left" valign="middle">Activity type, duration, time and energy expenditure</td></tr>
    <tr><td align="left" valign="middle">Sleep</td><td align="left" valign="middle">Sleep onset, duration and sleep score</td></tr>
    <tr><td align="left" valign="middle">Health monitoring</td><td align="left" valign="middle">Blood oxygen and synthetic event indicators for atrial fibrillation, premature heartbeats and sleep apnea</td></tr>
  </tbody>
</table>

</details>

The data are synthetic, not real patient records or a clinically validated dataset. Dataset fields and the fields consumed by individual agents need not be identical.

[Example record](data/roles_data_en_10000/role_data_1.json) · [Profile generation](agent_s/generate_role_agent.py) · [Wearable record generation](agent_s/generate_data_agent.py)

## Experiments & Results

All results below are recomputed from the bundled historical JSON outputs, not a new model run. The direct LLM baseline receives the user's records without the specialized multi-agent pipeline. The saved outputs do not establish the exact model version or dependency mode used in the historical runs; they are not an ablation result for the current explicit dependency mechanism.

### 1. Query accuracy and token efficiency

**1,500 questions across 300 synthetic users.** Accuracy is determined by LLM judging.

<p align="center">
  <img src="assets/tables/en-05-query-efficiency.svg" width="780" alt="Query Accuracy and Token Efficiency: Query accuracy and mean token use for Query Agent compared with the direct LLM baseline.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Metric</th><th align="center">Query Agent</th><th align="center">Direct LLM</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">Query accuracy</td><td align="center" valign="middle"><strong>98.33%</strong></td><td align="center" valign="middle">97.87%</td></tr>
    <tr><td align="left" valign="middle">Mean tokens per query</td><td align="center" valign="middle"><strong>3,135.73</strong></td><td align="center" valign="middle">6,869.12</td></tr>
  </tbody>
</table>

</details>

Mean reported token use decreased by **54.35%**, while query accuracy was 0.47 percentage points higher in this evaluation.

[Evaluation code](experiment/query_agent_evaluation/) · [Saved judgments](experiment/query_agent_evaluation/query_answer_judge.json)

### 2. Multi-intent recognition

**180 questions across 30 synthetic users.**

<p align="center">
  <img src="assets/tables/en-06-intent-metrics.svg" width="780" alt="Multi-Intent Recognition Metrics: Intent coverage (MIC) and intent multiset Jaccard metrics.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Metric</th><th align="center">Result</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">Intent coverage (MIC)</td><td align="center" valign="middle"><strong>100.00%</strong></td></tr>
    <tr><td align="left" valign="middle">Intent multiset Jaccard</td><td align="center" valign="middle"><strong>94.37%</strong></td></tr>
  </tbody>
</table>

</details>

Let $P$ and $R$ denote the predicted and reference intent collections. Coverage measures recovery of distinct reference types:

$$
\mathrm{MIC}=\frac{|\operatorname{set}(P)\cap\operatorname{set}(R)|}{|\operatorname{set}(R)|}
$$

Multiset Jaccard also accounts for repeated and extra predicted intent types, using the count $c_k$ of type $k$:

$$
J_{\mathrm{multi}}=\frac{\sum_k\min(c_k^P,c_k^R)}{\sum_k\max(c_k^P,c_k^R)}
$$

Scores are averaged across questions. Complete coverage does not imply that every predicted intent collection exactly matches its reference.

[Evaluation code](experiment/mult_intent_task_evaluation/) · [Saved predictions](experiment/mult_agents_evaluation/mult_agent_answer_s.json)

### 3. Multi-agent answer quality

**180 questions across 30 synthetic users.** Mean LLM-assigned scores on a 1–5 scale:

<p align="center">
  <img src="assets/tables/en-07-answer-quality.svg" width="780" alt="Multi-Agent Answer Quality: Comparative scores for trustworthiness, transparency and actionability.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Dimension</th><th align="center">WearableDeviceAgents</th><th align="center">Direct LLM</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">Trustworthiness</td><td align="center" valign="middle"><strong>3.77</strong></td><td align="center" valign="middle">3.45</td></tr>
    <tr><td align="left" valign="middle">Transparency</td><td align="center" valign="middle"><strong>3.94</strong></td><td align="center" valign="middle">3.06</td></tr>
    <tr><td align="left" valign="middle">Actionability</td><td align="center" valign="middle">3.00</td><td align="center" valign="middle"><strong>3.17</strong></td></tr>
  </tbody>
</table>

</details>

The largest observed score difference favors transparency. The multi-agent evaluation input includes extracted evidence and task traces alongside the final answer, so the scores reflect that evaluation protocol rather than an answer-only comparison.

[Scoring code](experiment/mult_agents_evaluation/score_mult_agents.py) · [Saved scores](experiment/mult_agents_evaluation/mult_agent_scores.json)

### 4. Multi-dimensional trend analysis

**100 questions across 10 synthetic users.** Mean LLM-assigned scores on the same 1–5 scale:

<p align="center">
  <img src="assets/tables/en-08-trend-analysis.svg" width="780" alt="Multi-Dimensional Trend Analysis: Comparative trustworthiness, transparency and actionability scores for trend analysis.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Dimension</th><th align="center">WearableDeviceAgents</th><th align="center">Direct LLM</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle">Trustworthiness</td><td align="center" valign="middle"><strong>4.50</strong></td><td align="center" valign="middle">4.33</td></tr>
    <tr><td align="left" valign="middle">Transparency</td><td align="center" valign="middle"><strong>4.14</strong></td><td align="center" valign="middle">3.92</td></tr>
    <tr><td align="left" valign="middle">Actionability</td><td align="center" valign="middle"><strong>1.65</strong></td><td align="center" valign="middle">1.62</td></tr>
  </tbody>
</table>

</details>

The multi-agent scoring input likewise includes evidence and task traces. These are research evaluation scores, not measures of medical diagnostic accuracy or clinical effectiveness.

[Scoring code](experiment/mult_agents_evaluation/score_mult_dim_trend.py) · [Saved scores](experiment/mult_agents_evaluation/mult_dim_trend_scores.json)

## Quick Start

### Installation

Use Python 3.12 (the repository specifies 3.12.13), preferably in a virtual environment. The bundled requirements target a Windows environment, include `pywin32`, and use the Tencent Cloud PyPI mirror. Other platforms may require a platform-specific dependency adjustment.

```bash
git clone https://github.com/yangkunpeng-coder/WearableDeviceAgents.git
cd WearableDeviceAgents
python -m pip install -r requirements.txt
```

### Model configuration

Set API keys in the process environment before starting Python.

Windows PowerShell:

```powershell
$env:DEEPSEEK_API_KEY = "YOUR_API_KEY"
```

Linux / macOS shell (after preparing compatible dependencies):

```bash
export DEEPSEEK_API_KEY="YOUR_API_KEY"
```

<p align="center">
  <img src="assets/tables/en-09-environment-variables.svg" width="780" alt="Model Environment Variables: Environment variables used by DeepSeek and AgentScope model configurations.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Environment variable</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><code>DEEPSEEK_API_KEY</code></td><td align="left" valign="middle">Required by the example's DeepSeek brain</td></tr>
    <tr><td align="left" valign="middle"><code>DASHSCOPE_API_KEY</code></td><td align="left" valign="middle">Optional, for Qwen through the AgentScope configuration</td></tr>
  </tbody>
</table>

</details>

The current [DeepSeek brain](brain_s/deepseek_v4_pro.py) uses `deepseek-v4-pro` at `https://api.deepseek.com`. The separate [AgentScope configuration](agent_s/agent_config.py), also used by query judging, selects `deepseek-chat` or `qwen3-max`. These are current source settings, not verified model identifiers for the historical outputs. Keys are read from process environment variables.

### Run a multi-agent analysis

Run the following example from the repository root. It uses a bundled synthetic record and calls the model API.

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

## Experiment Reproduction

The repository provides saved predictions, evaluation scripts, scoring outputs and statistics code. After installing dependencies, reproduce the bundled query, intent and trend statistics without API calls from the repository root:

```bash
python -c "import os, runpy, sys; sys.path.insert(0, os.getcwd()); os.chdir('experiment/query_agent_evaluation'); runpy.run_module('experiment.query_agent_evaluation.statistics_query_result', run_name='__main__')"
python -c "import os, runpy, sys; sys.path.insert(0, os.getcwd()); os.chdir('experiment/mult_intent_task_evaluation'); runpy.run_module('experiment.mult_intent_task_evaluation.statistics_intent_result', run_name='__main__')"
python -c "import os, runpy, sys; sys.path.insert(0, os.getcwd()); os.chdir('experiment/mult_agents_evaluation'); runpy.run_module('experiment.mult_agents_evaluation.statistics_score', run_name='__main__')"
```

The three commands report query accuracy and mean tokens, intent coverage and multiset Jaccard, and trend quality scores, respectively. The general answer quality means are available by aggregating the corresponding fields in [mult_agent_scores.json](experiment/mult_agents_evaluation/mult_agent_scores.json).

Fresh inference and scoring require API credentials and may incur costs. The experiment scripts support resuming from existing result files; review their input/output paths and resume behavior before running them.

## Repository Structure

<p align="center">
  <img src="assets/tables/en-10-repository-structure.svg" width="780" alt="Repository Structure: Index of the main directories, experiment modules, assets and dependency files.">
</p>

<details>
<summary>Show source table (copyable)</summary>

<table>
  <thead>
    <tr><th align="left">Path</th><th align="left">Responsibility</th></tr>
  </thead>
  <tbody>
    <tr><td align="left" valign="middle"><a href="agent_s/">agent_s/</a></td><td align="left" valign="middle">Manager, Query, Analyse, Advice and synthetic data generation agents</td></tr>
    <tr><td align="left" valign="middle"><a href="brain_s/">brain_s/</a></td><td align="left" valign="middle">LLM adapters</td></tr>
    <tr><td align="left" valign="middle"><a href="base_class/">base_class/</a></td><td align="left" valign="middle">Agent, brain and memory abstractions</td></tr>
    <tr><td align="left" valign="middle"><a href="data/">data/</a></td><td align="left" valign="middle">Synthetic profiles and wearable records</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/query_agent_evaluation/">experiment/query_agent_evaluation/</a></td><td align="left" valign="middle">Query generation, direct baseline, judging and statistics</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/mult_intent_task_evaluation/">experiment/mult_intent_task_evaluation/</a></td><td align="left" valign="middle">Multi-intent question generation and metrics</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/mult_agents_evaluation/">experiment/mult_agents_evaluation/</a></td><td align="left" valign="middle">Multi-agent answers, trend experiments, baselines and scoring</td></tr>
    <tr><td align="left" valign="middle"><a href="experiment/visual/">experiment/visual/</a></td><td align="left" valign="middle">Task structure visualization utilities</td></tr>
    <tr><td align="left" valign="middle"><a href="assets/">assets/</a> · <a href="utils/">utils/</a></td><td align="left" valign="middle">Framework illustrations and data processing utilities</td></tr>
    <tr><td align="left" valign="middle"><a href="requirements.txt">requirements.txt</a></td><td align="left" valign="middle">Environment dependencies</td></tr>
  </tbody>
</table>

</details>


For reusable formatting conventions, see the [README visual style guide](docs/README_VISUAL_STYLE.md).

## License

The repository code is available under the [MIT License](LICENSE). External models and services are subject to their respective terms.

## Disclaimer

WearableDeviceAgents is a research prototype, not a medical device. Its synthetic data, model-generated suggestions and experimental scores should not be used for diagnosis, treatment or professional medical decision-making.
