<div align="center">

# WearableDeviceAgents

**Task-Oriented Multi-Agent Framework for Wearable Health Analysis**

Multi-Intent Recognition · Task Decomposition · Explicit Dependencies · Structured Retrieval

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-2-E92063)
![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-4D6BFE)
[![License](https://img.shields.io/badge/License-MIT-2F855A)](LICENSE)

**English** | [简体中文](README_CN.md)

[Overview](#overview) · [Methodology](#methodology) · [Dataset](#synthetic-dataset) · [Results](#experiments--results) · [Quick Start](#quick-start)

</div>

| Query Accuracy | Token Reduction | Intent Coverage | Intent Multiset Jaccard |
| :---: | :---: | :---: | :---: |
| **98.33%** | **54.35%** | **100.00%** | **94.37%** |
| 1,500 questions | Mean query tokens vs. direct LLM | 180 questions | 180 questions |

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

| Agent | Responsibility | Implementation |
| --- | --- | --- |
| **Manager Agent** | Recognize intents, decompose tasks, validate dependencies, dispatch specialized agents and aggregate results. | [manager_agent.py](agent_s/manager_agent.py) |
| **Query Agent** | Parse temporal constraints, select structured records and generate query answers. | [query_agent.py](agent_s/query_agent.py) |
| **Analyse Agent** | Analyze retrieved evidence and user background, including multi-indicator trends. | [analyse_agents.py](agent_s/analyse_agents.py) |
| **Advice Agent** | Generate structured health-support suggestions using user context and dependent task results. | [advice_agent.py](agent_s/advice_agent.py) |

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

| Dataset component | Scale |
| --- | ---: |
| [Synthetic user profiles](data/role_list_en_10000.json) | **10,000** |
| [User record files](data/roles_data_en_10000/) | **1,000** |
| Dated entries in the released records | **29,561** |
| Date range | March 1–31, 2026 |

Record counts vary by user. The dataset directory name does not indicate the number of released record files.

| Data category | Included information |
| --- | --- |
| User profile | Demographics, lifestyle, medical history |
| Daily activity | Steps, calories, sedentary counts |
| Exercise | Activity type, duration, time and energy expenditure |
| Sleep | Sleep onset, duration and sleep score |
| Health monitoring | Blood oxygen and synthetic event indicators for atrial fibrillation, premature heartbeats and sleep apnea |

The data are synthetic, not real patient records or a clinically validated dataset. Dataset fields and the fields consumed by individual agents need not be identical.

[Example record](data/roles_data_en_10000/role_data_1.json) · [Profile generation](agent_s/generate_role_agent.py) · [Wearable record generation](agent_s/generate_data_agent.py)

## Experiments & Results

All results below are recomputed from the bundled historical JSON outputs, not a new model run. The direct LLM baseline receives the user's records without the specialized multi-agent pipeline. The saved outputs do not establish the exact model version or dependency mode used in the historical runs; they are not an ablation result for the current explicit dependency mechanism.

### 1. Query accuracy and token efficiency

**1,500 questions across 300 synthetic users.** Accuracy is determined by LLM judging.

| Metric | Query Agent | Direct LLM |
| --- | ---: | ---: |
| Query accuracy | **98.33%** | 97.87% |
| Mean tokens per query | **3,135.73** | 6,869.12 |

Mean reported token use decreased by **54.35%**, while query accuracy was 0.47 percentage points higher in this evaluation.

[Evaluation code](experiment/query_agent_evaluation/) · [Saved judgments](experiment/query_agent_evaluation/query_answer_judge.json)

### 2. Multi-intent recognition

**180 questions across 30 synthetic users.**

| Metric | Result |
| --- | ---: |
| Intent coverage (MIC) | **100.00%** |
| Intent multiset Jaccard | **94.37%** |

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

| Dimension | WearableDeviceAgents | Direct LLM |
| --- | ---: | ---: |
| Trustworthiness | **3.77** | 3.45 |
| Transparency | **3.94** | 3.06 |
| Actionability | 3.00 | **3.17** |

The largest observed score difference favors transparency. The multi-agent evaluation input includes extracted evidence and task traces alongside the final answer, so the scores reflect that evaluation protocol rather than an answer-only comparison.

[Scoring code](experiment/mult_agents_evaluation/score_mult_agents.py) · [Saved scores](experiment/mult_agents_evaluation/mult_agent_scores.json)

### 4. Multi-dimensional trend analysis

**100 questions across 10 synthetic users.** Mean LLM-assigned scores on the same 1–5 scale:

| Dimension | WearableDeviceAgents | Direct LLM |
| --- | ---: | ---: |
| Trustworthiness | **4.50** | 4.33 |
| Transparency | **4.14** | 3.92 |
| Actionability | **1.65** | 1.62 |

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

| Environment variable | Purpose |
| --- | --- |
| `DEEPSEEK_API_KEY` | Required by the example's DeepSeek brain |
| `DASHSCOPE_API_KEY` | Optional, for Qwen through the AgentScope configuration |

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

| Path | Responsibility |
| --- | --- |
| [agent_s/](agent_s/) | Manager, Query, Analyse, Advice and synthetic data generation agents |
| [brain_s/](brain_s/) | LLM adapters |
| [base_class/](base_class/) | Agent, brain and memory abstractions |
| [data/](data/) | Synthetic profiles and wearable records |
| [experiment/query_agent_evaluation/](experiment/query_agent_evaluation/) | Query generation, direct baseline, judging and statistics |
| [experiment/mult_intent_task_evaluation/](experiment/mult_intent_task_evaluation/) | Multi-intent question generation and metrics |
| [experiment/mult_agents_evaluation/](experiment/mult_agents_evaluation/) | Multi-agent answers, trend experiments, baselines and scoring |
| [experiment/visual/](experiment/visual/) | Task structure visualization utilities |
| [assets/](assets/) · [utils/](utils/) | Framework illustrations and data processing utilities |
| [requirements.txt](requirements.txt) | Environment dependencies |

## License

The repository code is available under the [MIT License](LICENSE). External models and services are subject to their respective terms.

## Disclaimer

WearableDeviceAgents is a research prototype, not a medical device. Its synthetic data, model-generated suggestions and experimental scores should not be used for diagnosis, treatment or professional medical decision-making.
