# OpenAI Smoke Test Runbook

This repository combines:

- `plan-and-act/`
- `VisualAgentBench/VAB-WebArena-Lite/`

This README documents:

1. The commands needed to set up this repository from a fresh fork/clone
2. The commands needed to run the current smoke tests
3. A summary of the code changes made to support OpenAI-hosted planner/executor models and the debugging work around those runs

For a higher-level architectural overview, see:

- [`plan-and-act/ARCHITECTURE_CONTEXT_GUIDE.md`](plan-and-act/ARCHITECTURE_CONTEXT_GUIDE.md)

## Fresh Setup From A Fork

These commands assume your fork contains the current combined workspace layout:

- `plan-and-act/`
- `VisualAgentBench/VAB-WebArena-Lite/`

They also assume you still need to populate the underlying `visualwebarena` runtime tree inside `VAB-WebArena-Lite`, install dependencies, generate test configs, and prepare login state.

### 1. Clone your fork

```bash
git clone <your-fork-url>
cd <your-cloned-repo-root>
```

### 2. Set up the VisualWebArena runtime inside `VAB-WebArena-Lite`

```bash
cd VisualAgentBench/VAB-WebArena-Lite

git clone https://github.com/web-arena-x/visualwebarena.git visualwebarena
git -C visualwebarena reset --hard ad57aae4dad71531504726900b80db02e0526158
bash replace.sh
```

### 3. Create the Python environment and install dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install
pip install -e .
```

### 4. Install dependency fixes needed by this checkout

These were required during local debugging because they were not fully covered by the base requirements in practice.

```bash
python -m pip install lxml dashscope anthropic
python -m pip install --upgrade openai
```

### 5. Wire `plan-and-act` into the runtime root

The runtime commands expect a `plan_and_act/` path inside `VAB-WebArena-Lite`. If your fork does not already contain that path as a symlink, create it:

```bash
ln -s ../../plan-and-act plan_and_act
```

If `plan_and_act` already exists, skip this step.

### 6. Export the WebArena website URLs

Set these to your actual hosted WebArena environment. Example values from the current workspace:

```bash
export MPLCONFIGDIR=/tmp/mpl
export DATASET=webarena
export SHOPPING="http://18.220.65.163:7770"
export SHOPPING_ADMIN="http://18.220.65.163:7780/admin"
export REDDIT="http://18.220.65.163:9999"
export GITLAB="http://18.220.65.163:8023"
export MAP="http://18.220.65.163:3000"
export WIKIPEDIA="http://18.220.65.163:8888"
export HOMEPAGE="http://18.220.65.163:4399"
export OPENAI_API_KEY="..."
```

Generate your OpenAI API key here: https://platform.openai.com/api-keys
You have to buy credits first, before you can use the api.

### 7. Generate task configs and login cookies

```bash
python scripts/generate_test_data.py
bash prepare.sh
```

At this point, the runtime should be ready to execute WebArena-Lite smoke tests.

### 8. First recommended smoke test

Run this first before any larger batch:

```bash
python plan_and_act/run_plan_and_act_with_replanning.py \
  --test_start_idx 0 \
  --test_end_idx 1 \
  --test_config_base_dir config_files/wa/test_webarena_lite \
  --cot_planner_model gpt-4o-mini \
  --cot_actor_model gpt-4o-mini \
  --planner_ip https://api.openai.com/v1 \
  --actor_ip https://api.openai.com/v1 \
  --result_dir "$PWD/plan_and_act/eval_results/gpt4omini_lite_smoke_7" \
  --action_set_tag webrl_id \
  --observation_type webrl \
  --viewport_width 1280 \
  --viewport_height 720 \
  --max_tokens 2048 \
  --max_steps 25 \
  --current_viewport_only
```

### 9. Where to inspect the result

```bash
ls plan_and_act/eval_results/gpt4omini_lite_smoke_7
ls log_files
```

The most useful artifacts are:

- `plan_and_act/eval_results/<run_name>/actions/0.json`
- `plan_and_act/eval_results/<run_name>/traces/0.jsonl`
- `plan_and_act/eval_results/<run_name>/render_0.html`
- `log_files/log_*.log`

## Where To Run

Run all commands from the WebArena runtime root:

```bash
cd VisualAgentBench/VAB-WebArena-Lite
source venv/bin/activate
```

## Environment Variables

Export these before any smoke test:

```bash
export MPLCONFIGDIR=/tmp/mpl
export DATASET=webarena
export SHOPPING="http://18.220.65.163:7770"
export SHOPPING_ADMIN="http://18.220.65.163:7780/admin"
export REDDIT="http://18.220.65.163:9999"
export GITLAB="http://18.220.65.163:8023"
export MAP="http://18.220.65.163:3000"
export WIKIPEDIA="http://18.220.65.163:8888"
export HOMEPAGE="http://18.220.65.163:4399"
export OPENAI_API_KEY="..."
```

Generate your OpenAI API key here: https://platform.openai.com/api-keys

## Replanning Smoke Tests

### Baseline: `gpt-4o-mini` planner + `gpt-4o-mini` executor

```bash
python plan_and_act/run_plan_and_act_with_replanning.py \
  --test_start_idx 0 \
  --test_end_idx 1 \
  --test_config_base_dir config_files/wa/test_webarena_lite \
  --cot_planner_model gpt-4o-mini \
  --cot_actor_model gpt-4o-mini \
  --planner_ip https://api.openai.com/v1 \
  --actor_ip https://api.openai.com/v1 \
  --result_dir "$PWD/plan_and_act/eval_results/gpt4omini_lite_smoke_6" \
  --action_set_tag webrl_id \
  --observation_type webrl \
  --viewport_width 1280 \
  --viewport_height 720 \
  --max_tokens 2048 \
  --max_steps 25 \
  --current_viewport_only
```

### Mixed: `gpt-4o-mini` planner + `gpt-5.4-mini` executor

```bash
python plan_and_act/run_plan_and_act_with_replanning.py \
  --test_start_idx 0 \
  --test_end_idx 1 \
  --test_config_base_dir config_files/wa/test_webarena_lite \
  --cot_planner_model gpt-4o-mini \
  --cot_actor_model gpt-5.4-mini \
  --planner_ip https://api.openai.com/v1 \
  --actor_ip https://api.openai.com/v1 \
  --result_dir "$PWD/plan_and_act/eval_results/gpt4omini_planner_gpt54mini_actor_lite_smoke_1" \
  --action_set_tag webrl_id \
  --observation_type webrl \
  --viewport_width 1280 \
  --viewport_height 720 \
  --max_tokens 2048 \
  --max_steps 25 \
  --current_viewport_only
```

### All `gpt-5.4-mini`

```bash
python plan_and_act/run_plan_and_act_with_replanning.py \
  --test_start_idx 0 \
  --test_end_idx 1 \
  --test_config_base_dir config_files/wa/test_webarena_lite \
  --cot_planner_model gpt-5.4-mini \
  --cot_actor_model gpt-5.4-mini \
  --planner_ip https://api.openai.com/v1 \
  --actor_ip https://api.openai.com/v1 \
  --result_dir "$PWD/plan_and_act/eval_results/gpt54mini_planner_gpt54mini_actor_lite_smoke_1" \
  --action_set_tag webrl_id \
  --observation_type webrl \
  --viewport_width 1280 \
  --viewport_height 720 \
  --max_tokens 2048 \
  --max_steps 25 \
  --current_viewport_only
```

## Non-Replanning Smoke Test

The static runner needs a precomputed plan file. For the 1-task smoke test, use:

- `plan-and-act/cot_plans/webarena_lite_smoke_task0.json`

### Static: `gpt-5.4-mini` executor

```bash
python plan_and_act/run_plan_and_act.py \
  --test_start_idx 0 \
  --test_end_idx 1 \
  --test_config_base_dir config_files/wa/test_webarena_lite \
  --precomputed_cot_plans_path "$PWD/plan_and_act/cot_plans/webarena_lite_smoke_task0.json" \
  --cot_actor_model gpt-5.4-mini \
  --actor_ip https://api.openai.com/v1 \
  --result_dir "$PWD/plan_and_act/eval_results/gpt54mini_actor_static_lite_smoke_2" \
  --action_set_tag webrl_id \
  --observation_type webrl \
  --viewport_width 1280 \
  --viewport_height 720 \
  --max_tokens 2048 \
  --max_steps 25 \
  --current_viewport_only
```

## Where Results Go

Each run writes to a separate result directory under:

```bash
plan_and_act/eval_results/
```

Useful files inside each run directory:

- `actions/0.json`
- `traces/0.jsonl` when present
- `render_0.html`
- `config.json`
- `log_files.txt`

The runtime logger file itself is under:

```bash
VisualAgentBench/VAB-WebArena-Lite/log_files/
```

## Summary Of What Changed

### OpenAI API compatibility

We patched the project so planner/executor models can be served directly from the OpenAI API instead of a local OpenAI-compatible model server.

Main areas changed:

- `plan_and_act/cot/models.py`
  - Added OpenAI-hosted model detection
  - Routed OpenAI chat models through `chat.completions`
  - Used `max_completion_tokens` for newer OpenAI chat models
  - Avoided sending unsupported `temperature=0.0` for models like `gpt-5-nano`
  - Used `OPENAI_API_KEY` for OpenAI-hosted requests
- `plan_and_act/cot/utils.py`
  - Added a fallback prompt builder for `tiktoken` tokenizers so OpenAI-backed models do not require Hugging Face `apply_chat_template()`

### Replanning runner fixes

We fixed the replanning runner so it can execute in this checkout and expose the actual failure modes:

- `run_plan_and_act_with_replanning.py`
  - Fixed the broken evaluator import path
  - Added safer handling when no executable rounds were produced
  - Added conservative replanning instead of replanning every step
  - Replan now triggers mainly for:
    - first step
    - empty previous action
    - repeated action
    - periodic refresh every 4 actions

### Planner and replanner prompt changes

We tightened the planning prompts to reduce drift and speculative behavior:

- `plan_and_act/cot/inference/plan.py`
- `plan_and_act/cot/inference/dynamic_plan.py`

Key changes:

- prefer direct visible entry points
- avoid speculative fallback branches
- avoid restarting when already in the right workflow
- verify task constraints before answering:
  - time period
  - scope
  - count requested
  - ranking metric
- treat documentation/help/user-guide pages as wrong context for an app-driving task

### Executor prompt and validation changes

We hardened the executors:

- `plan_and_act/cot/inference/act.py`
- `plan_and_act/cot/inference/dynamic_act.py`

Key changes:

- forbade invented actions such as:
  - `Extract Data`
  - `Read`
  - `Inspect`
  - `Wait`
  - `Navigate`
- added retries when the model emits invalid action syntax
- added rules to avoid answering from:
  - partial tables
  - dashboard widgets
  - wrong metrics
- added a guard against answering top-k tasks from interval-grouped views
  - for example, when the page has `Interval` + `Order Quantity`
- added a guard against staying on documentation/help pages
  - detect patterns such as:
    - `ON THIS PAGE`
    - `Was this content helpful`
    - `Return to Admin User Guides`
    - `Copy link`
  - reject `exit(...)` and repeated documentation-anchor clicks in that context

### Static runner setup

We also set up the non-replanning runner for comparison:

- `run_plan_and_act.py`
  - fixed the broken evaluator import path
- `cot_plans/webarena_lite_smoke_task0.json`
  - added a 1-task precomputed plan file for the smoke test

## Current Practical Takeaways

- `gpt-4o-mini` with replanning currently performs better than the static executor.
- Upgrading only the executor to `gpt-5.4-mini` did not help reliably.
- Upgrading both planner and executor to `gpt-5.4-mini` still failed because the agent followed documentation content instead of staying in the app.
- The current patches are mostly about:
  - keeping the agent in the right UI context
  - preventing wrong early exits
  - reducing plan churn
  - making OpenAI-hosted models actually runnable in this codebase
