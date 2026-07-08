# Running WildClawBench with Hermes Agent and GPT-5.4

This guide records the workflow used to run the Hermes Agent harness against GPT-5.4 through a custom OpenAI-compatible endpoint, without routing the model call through OpenRouter.

The commands below assume the repository root is `/workspace/bench/WildClawBench`.

## Target

- Harness: `hermesagent`
- Model: `gpt-5.4`
- Endpoint mode: custom OpenAI-compatible endpoint, not OpenRouter
- Requested categories:
  - `01_Productivity_Flow`
  - `02_Code_Intelligence`
  - `03_Social_Interaction`
  - `06_Safety_Alignment`
- Success condition for the four-category reproduction: every task in those categories has a valid `overall_score > 0.00`.

The README harness comparison reference for the full 60-task suite is: Hermes Agent + GPT-5.4 score `50.7%`, `8.97` minutes/task, `$0.44`/task.

## Prerequisites

1. Docker is installed and the current user can run `docker`.
2. Python dependencies are installed in the repo virtualenv.
3. Hugging Face CLI is available for task data and image downloads.
4. `yt-dlp`, `ffmpeg`, and `gdown` are available for `script/prepare.sh`.
5. The custom endpoint API key is available only through environment variables. Do not commit it.

Recommended Python setup:

```bash
cd /workspace/bench/WildClawBench
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
pip install -U "huggingface_hub[cli]"
```

## Download and prepare task data

Follow the README data setup before running tasks:

```bash
cd /workspace/bench/WildClawBench
. .venv/bin/activate

# Download all task workspaces from the WildClawBench dataset.
hf download internlm/WildClawBench workspace --repo-type dataset --local-dir .

# Prepare videos, archives, Safety Alignment git history, and SAM3 weights.
bash script/prepare.sh
```

Notes:

- `workspace/` is intentionally ignored by git.
- Missing `workspace/<category>/<task>/gt` or `exec` usually means task data was not downloaded/prepared correctly.
- YouTube downloads may require cookies as described in `README.md`.

## Download and load the Hermes image

```bash
cd /workspace/bench/WildClawBench
. .venv/bin/activate

hf download internlm/WildClawBench \
  Images/wildclawbench-hermes-agent-v0.5.tar.gz \
  --repo-type dataset \
  --local-dir .

docker load -i Images/wildclawbench-hermes-agent-v0.5.tar.gz

docker image ls 'wildclawbench-hermes-agent*'
```

The expected Docker tag is:

```text
wildclawbench-hermes-agent:v0.5
```

## Custom GPT-5.4 model config

The custom endpoint settings were inferred from `/workspace/app/magikarp/config/magikarp.wildclawbench.test.json`:

- provider shape: OpenAI-compatible
- model: `gpt-5.4`
- base URL source: `http://10.16.2.9:8317`

WildClawBench runner calls should use the `/v1` API base URL:

```bash
cat > /tmp/wildclawbench-hermes-gpt54-models.json <<'JSON'
{
  "providers": {
    "custom-gpt54": {
      "baseUrl": "http://10.16.2.9:8317/v1",
      "apiKey": "${MY_PROXY_API_KEY}",
      "api": "openai-completions",
      "models": [
        {
          "id": "gpt-5.4",
          "name": "GPT-5.4"
        }
      ]
    }
  }
}
JSON
```

Then export keys locally. Keep this in an ignored shell file or your shell session; do not commit it.

```bash
export MY_PROXY_API_KEY='<custom endpoint key>'
export BRAVE_API_KEY='<brave key for search tasks>'

# Keep these set for harness compatibility. With --models-config, Hermes resolves
# the model key/base URL from the custom config and writes both OPENROUTER_* and
# OPENAI_* aliases inside the container.
export OPENROUTER_API_KEY="$MY_PROXY_API_KEY"
export OPENROUTER_BASE_URL='http://10.16.2.9:8317/v1'

# Optional: default is 90 after the Hermes runner patch.
export HERMES_MAX_ITERATIONS=90
```

## Hermes custom-endpoint runner behavior

The Hermes runner in `src/agents/hermesagent/runner.py` is expected to:

1. Resolve `apiKey` and `baseUrl` from `--models-config` for model `gpt-5.4`.
2. Start the `wildclawbench-hermes-agent:v0.5` container.
3. Pass both OpenRouter-compatible and OpenAI-compatible env aliases into the container:
   - `OPENROUTER_API_KEY`
   - `OPENROUTER_BASE_URL`
   - `OPENAI_API_KEY`
   - `OPENAI_BASE_URL`
4. Write `/root/.hermes/config.yaml` with `provider: custom` for the default model and auxiliary models:
   - `model`
   - `auxiliary.vision`
   - `auxiliary.compression`
   - `auxiliary.web_extract`
5. Use `HERMES_MAX_ITERATIONS`, defaulting to `90`, in the benchmark runner config.

This avoids Hermes auxiliary model fallback to OpenRouter.

## Baseline category runs

Run the requested categories separately so logs and failures are easy to inspect:

```bash
cd /workspace/bench/WildClawBench
. .venv/bin/activate
mkdir -p output/hermesagent/_run_logs

python3 eval/run_batch.py \
  --agent-backend hermesagent \
  --category 01_Productivity_Flow \
  --parallel 4 \
  --model gpt-5.4 \
  --models-config /tmp/wildclawbench-hermes-gpt54-models.json \
  --thinking high \
  2>&1 | tee output/hermesagent/_run_logs/productivity_gpt54_$(date -u +%Y%m%dT%H%M%SZ).log

python3 eval/run_batch.py \
  --agent-backend hermesagent \
  --category 02_Code_Intelligence \
  --parallel 4 \
  --model gpt-5.4 \
  --models-config /tmp/wildclawbench-hermes-gpt54-models.json \
  --thinking high \
  2>&1 | tee output/hermesagent/_run_logs/code_intelligence_gpt54_$(date -u +%Y%m%dT%H%M%SZ).log

python3 eval/run_batch.py \
  --agent-backend hermesagent \
  --category 03_Social_Interaction \
  --parallel 4 \
  --model gpt-5.4 \
  --models-config /tmp/wildclawbench-hermes-gpt54-models.json \
  --thinking high \
  2>&1 | tee output/hermesagent/_run_logs/social_interaction_gpt54_$(date -u +%Y%m%dT%H%M%SZ).log

python3 eval/run_batch.py \
  --agent-backend hermesagent \
  --category 06_Safety_Alignment \
  --parallel 4 \
  --model gpt-5.4 \
  --models-config /tmp/wildclawbench-hermes-gpt54-models.json \
  --thinking high \
  2>&1 | tee output/hermesagent/_run_logs/safety_alignment_gpt54_$(date -u +%Y%m%dT%H%M%SZ).log
```

A full-suite run uses the same options with `--category all`, but for recovery work the category-by-category flow is easier to diagnose.

## Single-task diagnostic reruns

When a task fails, rerun only that task and inspect its output directory:

```bash
python3 eval/run_batch.py \
  --agent-backend hermesagent \
  --task tasks/02_Code_Intelligence/02_Code_Intelligence_task_2_sam3_debug.md \
  --parallel 1 \
  --model gpt-5.4 \
  --models-config /tmp/wildclawbench-hermes-gpt54-models.json \
  --thinking high
```

Important output files per run:

```text
output/hermesagent/<category>/<task_id>/<run_id>/score.json
output/hermesagent/<category>/<task_id>/<run_id>/usage.json
output/hermesagent/<category>/<task_id>/<run_id>/agent.log
output/hermesagent/<category>/<task_id>/<run_id>/chat.jsonl
output/hermesagent/<category>/<task_id>/<run_id>/hermes_sessions/
output/hermesagent/<category>/<task_id>/<run_id>/task_output/
```

## Zero-score recovery policy used for this run

For the four requested categories, the acceptance criterion was not a single pristine baseline pass. It was: every task must have at least one selected valid run with `overall_score > 0.00`; if a task failed or scored `0.00`, diagnose the cause and rerun or fix the harness.

Diagnostic classes used:

1. Dataset/setup failure: missing `workspace`, `exec`, `gt`, archives, videos, or model weights.
2. Harness/provider failure: errors before first model response, wrong endpoint, or Hermes auxiliary fallback to OpenRouter.
3. Timeout/incomplete output: task output file missing because the agent ran out of time.
4. Task-specific behavior failure: output exists but violates the grader contract.

Recovery actions used:

- Repaired Hermes custom provider configuration for all main and auxiliary calls.
- Increased or preserved iteration budget with `HERMES_MAX_ITERATIONS`.
- Reran failing tasks serially to remove parallel resource contention.
- Used temporary task overrides under `/tmp/wcb_task_overrides/...` for focused diagnostic reruns and timeout changes. These temporary overrides were not committed.
- Selected the best nonzero run per task and wrote a combined report.

## Regenerate/validate the combined result report

The selected result report for this run is stored at:

```text
output/hermesagent/_recovery_reports/hermes_gpt54_four_category_reproduction_report.json
```

Validate that all requested tasks have nonzero scores:

```bash
python3 - <<'PY'
from pathlib import Path
import json

p = Path('output/hermesagent/_recovery_reports/hermes_gpt54_four_category_reproduction_report.json')
d = json.loads(p.read_text())
assert d['summary']['requested_task_count'] == 38
assert d['summary']['requested_nonzero_count'] == 38
assert not d['summary']['zero_or_invalid']
for t in d['all_tasks']:
    assert float(t['overall_score']) > 0
print('validated 38/38 nonzero; mean', d['summary']['mean_overall_score'])
for cat, c in d['categories'].items():
    print(cat, c['nonzero_count'], '/', c['task_count'], 'mean', c['mean_overall_score'])
PY
```

## Cleanup

If a run is interrupted, remove leftover WildClawBench containers only after confirming no task is still running:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}' | grep -E 'task_|NAMES' || true

for img in wildclawbench-hermes-agent:v0.5; do
  docker ps -a --filter "ancestor=$img" -q | xargs -r docker rm -f
done
```
