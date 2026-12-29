# Long-context trace replay, AgentX/weka, and BLIS with llm-d

This guide answers three questions together:

1. How do we run very long-context agent traces?
2. Do AgentX and `weka_traces` contain very large and very small requests?
3. Can we deploy llm-d with BLIS as the backend?

The short answer to (3): **BLIS is a simulator, not an OpenAI/vLLM HTTP backend.** You can either
simulate an llm-d router in BLIS, or use BLIS to choose a config and then deploy that config on a
real llm-d + vLLM cluster. You cannot point llm-d at a BLIS process as if it were a model server.

Relevant sources:

- [llm-d Benchmark guide](../.github/workflows/docs/llmd-benchmark.md)
- [AgentX reference](../.claude/skills/cb-llmd-benchmark-ci/references/agentx.md)
- [weka_traces reference](../.claude/skills/cb-llmd-benchmark-ci/references/weka-traces.md)
- [BLIS sweep README](../tools/blis-sweep/README.md)
- [BLIS bundle format](../tools/blis-sweep/docs/bundle-format.md)
- [BLIS cluster profile](../tools/blis-sweep/docs/cluster-format.md)

## 1. Trace sizes: AgentX and weka

Both are SemiAnalysis Claude Code / coding-agent traces, but they are **different corpora** and
must not be compared with each other.

### AgentX (`inferencex_agentx_mvp`)

AgentX is aiperf's `inferencex-agentx-mvp` scenario. It replays
`semianalysisai/cc-traces-weka-062126`.

| Property | Value |
| --- | --- |
| Traces | 393 |
| Model requests | 68,266 |
| Total input tokens in the corpus | 6,891,228,864 |
| Total output tokens | 58,728,807 |
| Full-context peak | about 996,579 tokens |
| Eligible at `max-context-length=262144` | 220 of 393 |
| Eligible at `max-context-length=100000` | 42 of 393 |
| Eligible below 44,048 | none |

So AgentX is **mostly very large requests**, not a small-request benchmark. At full context it
replays prompts near 900k tokens. The 256k-capped corpus variant
(`semianalysis_cc_traces_weka_062126_256k`) caps each request at 256,000 input + output tokens;
the workflow option

```text
-f overrides=public-dataset=semianalysis_cc_traces_weka_062126_256k
```

drops only the requests over that cap. It is the safer choice on a shared production gateway.

There are also many small **turns** inside a trace: the conversation grows turn by turn, and
subagent requests can be shorter. What matters for scheduling is the trace's peak context, which
is large.

### `weka_traces`

`weka_traces` uses inference-perf's SemiAnalysis weka replay and takes the first 64 sessions from
the Hugging Face dataset the profile points at.

| Property | Value |
| --- | --- |
| Sessions | 64 |
| Sessions with at least one request over 200k tokens | 43 of 64 |
| Largest request | about 886k tokens |

So yes: 43 of the 64 sessions contain a very large request. The sessions also contain smaller
early-turn requests; prompt size grows over the conversation. A model whose context is too short
fails those sessions, and the stage runs short.

**Do not mix AgentX and `weka_traces` results.** They use different corpus snapshots, different
harnesses, different request filtering, and different scenarios (`inferencex-agentx-mvp` versus
inference-perf trace replay).

## 2. Running long-context traces

### AgentX through GitHub Actions

Full-context AgentX, one submission-valid run at concurrency 2 for 15 minutes:

```bash
gh workflow run llmd-benchmark.yaml -R project-cb-lab/curvebender-tools \
  -f model=<gateway-model> -f gateway=prod \
  -f harness=aiperf -f workload=inferencex_agentx_mvp \
  -f concurrent_sessions=2 -f duration=900 -f run_budget=1500
```

The job reads the model's `max_input_tokens` from the gateway (`/v1/model/info`). On a 1M-context
model this keeps all 393 traces. If you want to avoid near-900k prompts on a shared gateway, add
the 256k cap:

```bash
  -f overrides=public-dataset=semianalysis_cc_traces_weka_062126_256k
```

Rules that matter for long runs:

- One `concurrent_sessions` value is one aiperf run. A comma list is several runs.
- A run under 900 seconds is marked `submission_valid: false` by aiperf.
- `run_budget = total duration + 480 x number of runs + 120`.
- Setting `num_sessions` or `stage_timeout` stops the job: they mean nothing for AgentX.
- Do not put `concurrency` or `benchmark-duration` in `overrides`; use the workflow inputs.

### `weka_traces` through GitHub Actions

One 900-second stage at concurrency 2:

```bash
gh workflow run llmd-benchmark.yaml -R project-cb-lab/curvebender-tools \
  -f model=<gateway-model> -f gateway=staging \
  -f workload=weka_traces \
  -f concurrent_sessions=2 -f duration=900 -f run_budget=2000
```

`run_budget` for one timed stage is `duration + 155 + 900 = 1955`; 2000 is a safe value.

Replay all 64 sessions with a count-bounded stage:

```bash
  -f workload=weka_traces -f concurrent_sessions=2 -f num_sessions=64 \
  -f stage_timeout=3600 -f run_budget=4800
```

Useful `weka_traces` facts:

- The default `num_sessions` is 4, **not** the whole corpus.
- Timed stages are padded with copies of the 64 sessions; the job refuses more than 5,000.
- The model must fit the traces. If it does not, sessions fail and the stage warns that it ran
  short.
- `run_budget` for a timed stage is `duration + 155 x stages + 900`.
- For count-bounded stages, use `stage_timeout` in place of `duration`.

### Your own long-context traces

Use `custom_traces` only for OTel / captured OpenAI or Anthropic request files, one file per
session:

```bash
gh workflow run llmd-benchmark.yaml -R project-cb-lab/curvebender-tools \
  -f model=<gateway-model> -f gateway=staging \
  -f workload=custom_traces \
  -f dataset=s3://cb-ci-cd-test/llmd-benchmark-datasets/<folder>/ \
  -f num_sessions=<number-of-files> \
  -f concurrent_sessions=2 -f duration=900 -f run_budget=2000
```

The workflow does not filter your trace by context: the deployment must fit it, or requests fail.
Only one `custom_traces` run at a time is allowed because the job stages files on a shared PVC.

### Long-context replay in BLIS

BLIS replays the AgentX corpus; it does not have a `weka_traces` profile of its own. Use the full
AgentX recipe and set a context that fits the deployment:

```yaml
scenario:
  model: deepseek-v4.1-flash
  hardware: h200
  gpus: 16
  workload_spec: workloads/agentx-run-recipe.yaml   # uncapped 062126 corpus
  engine: {max_model_len: 1048576}                  # 1M deployment
  concurrency: [2, 4, 8]
  replay:
    corpus: .corpus/traces.jsonl
    corpus_cache: .corpus/cache
    grace_period: 30s
```

`workloads/agentx-run-recipe.yaml` states `max_context_length: max_model_len`, so traces longer
than the deployment's window are dropped. The default `max_model_len` in BLIS is only 32,768; at
that value the AgentX replay drops essentially everything. Always set it explicitly for long
context.

For a 256k deployment, use `max_model_len: 262144` or the catalog workload `agentx-mvp`, which
replays the 256k-capped corpus.

## 3. "Deploy llm-d with BLIS as the backend"

There is no supported way to use BLIS as a live model backend. BLIS does not implement the
OpenAI or vLLM HTTP API. It produces simulated Results, not served tokens.

There are two valid ways to use BLIS with llm-d.

### Option A: Simulate the llm-d router inside BLIS (no cluster)

BLIS models an llm-d gateway/router in front of simulated model servers. You do **not** deploy
anything; you write a BLIS scenario and run the simulator.

Minimal shape:

```yaml
name: deepseek-h200-agentx-1m

search: {method: grid, budget: 6}

scenario:
  model: deepseek-v4.1-flash
  hardware: h200
  gpus: 16
  workload_spec: workloads/agentx-run-recipe.yaml
  engine: {max_model_len: 1048576}
  concurrency: [2, 4]
  slo: {ttft_p99: 30s, itl_p99: 20ms}
  replay:
    corpus: .corpus/traces.jsonl
    corpus_cache: .corpus/cache
    grace_period: 30s

sweeps:
  - name: layouts
    narrative: Two TP8 instances should beat one TP16 instance on throughput per GPU.
    num-instances: [2]
    parallel: {tp: [8], enable_expert_parallel: [true]}
```

To exercise the router, add a `router` block. Without one, BLIS uses the router's built-in
default:

```yaml
    router:
      endpoint_picker_config: [./routing/pd.yaml]
```

or, for P/D manifests and EPP flags:

```yaml
    router:
      endpoint_picker_config: [./routing/pd-prefix-based.yaml]
      epp_flags:
        - [--pool-name=blis-pool, --pool-namespace=default, --endpoint-target-ports=8000]
      manifests:
        - [inferencepool.yaml]
```

A manifest file sits beside the spec. The examples in
[`tools/blis-sweep/examples/smoke-v0.6.0/`](../tools/blis-sweep/examples/smoke-v0.6.0/) show an
`InferencePool`, `InferenceObjective`, and EPP router configs.

Run it:

```bash
cd tools/blis-sweep
uv venv -p 3.13 .venv
uv pip install -p .venv/bin/python -e '.[test]'
.venv/bin/python -m blis_sweep.search setup --llmd-version v1.0.0
.venv/bin/python -m blis_sweep.search validate my-spec.yaml
.venv/bin/python -m blis_sweep.search run my-spec.yaml --out runs/my-search
.venv/bin/python -m blis_sweep.report --blis-only runs/my-search/<spec-name> \
  --out runs/my-report
```

Pick `--llmd-version` to match the router version you run or plan to run: `v1.0.0` (BLIS v0.25.0)
or `v1.1.0` (BLIS v0.26.0, the default). The simulator models that router; it does not produce a
real endpoint.

### Option B: Choose a config in BLIS, then deploy real llm-d + vLLM

This is the supported path to a real deployment. BLIS ranks candidate configs; the cluster
decides. The `blis-sweep` bundle deploys **real vLLM pods behind a real llm-d router**, using the
config BLIS selected. BLIS itself is not deployed.

High-level flow:

1. **Search** the config space in BLIS and get a run directory.
2. **Plan** real-cluster steps from it (`plan.yaml`).
3. **Bundle** the plan for a cluster profile (`cluster.yaml`).
4. **Run** the bundle on the cluster.
5. **Report** measured results beside BLIS predictions.

```bash
cd tools/blis-sweep

# 1. Search (or start from an existing BLIS run directory)
.venv/bin/python -m blis_sweep.search run my-spec.yaml --out runs/my-search

# 2. Write a request and let the planner produce plan.yaml
#    (the blis-sweep-plan skill, or plan_helper, does this)
.venv/bin/python -m blis_sweep.orchestrate init --request runs/my-request.yaml

# 3. Bundle the approved plan for the cluster profile
.venv/bin/python -m blis_sweep.bundle runs/my-run/plan/plan.yaml \
  --cluster clusters/my-cluster.yaml \
  --catalog /path/to/blis-catalog \
  --out runs/my-run/bundle

# 4. Operator: preflight once, then run the bundle
cd runs/my-run/bundle
./preflight.sh
cd ../../..
.venv/bin/python -m blis_sweep.run runs/my-run/bundle
```

The cluster profile supplies the real vLLM image, weights, namespace, storage, capabilities, and
the pinned llm-d router images. Anything unknown is `FILL_ME`; never guess it. The bundle's
`deploy.sh` and `deploy-llmd.sh` start the real router and model servers, then `bench.sh` sends
load through that router.

For an existing production-style deployment, the simpler path is usually the repo's own manifests
under `manifests/`, not a BLIS bundle. Use the bundle when you are deploying a BLIS-selected
experimental config on a scratch namespace.

## 4. Decision table

| You want | Use | BLIS is a backend? |
| --- | --- | --- |
| Replay AgentX at full context through a gateway | `llmd-benchmark.yaml`, `harness=aiperf`, `workload=inferencex_agentx_mvp` | No |
| Replay AgentX capped at 256k on a shared gateway | Same, plus `overrides=public-dataset=semianalysis_cc_traces_weka_062126_256k` | No |
| Replay long Claude Code weka sessions | `workload=weka_traces`, `run_budget` at least 1355 (1500+ for short runs, about 2000 for 900 s) | No |
| Simulate llm-d routing and P/D in BLIS | BLIS spec with `router:` block | No; it is simulation |
| Deploy a BLIS-selected config on real GPUs with real llm-d | BLIS search → plan → bundle → `blis_sweep.run` | No; the bundle deploys real vLLM behind llm-d |
| Point llm-d at a BLIS HTTP endpoint | Not supported | No such endpoint |

## 5. Practical warnings

- **Full-context AgentX is real load.** At 1M context it replays prompts near 900k tokens. On
  prod, cap with the 256k dataset or tell the gateway owners first.
- **`weka_traces` is not the same corpus as AgentX.** The 64-session weka replay and the 393-trace
  AgentX corpus have different sessions, dates, and filtering.
- **A 256k run is not comparable with a full-context run.** AgentX with
  `max-context-length=262144` drops whole traces; the 256k corpus drops only requests over 256k.
  Both are valid, but they measure different workloads.
- **BLIS predictions are not measurements.** Use them to rank and choose; measure on the cluster
  before claiming a result.
- **Set `max_model_len` explicitly in BLIS.** The 32k default silently drops long AgentX traces.
- **Keep the BLIS router version aligned.** The BLIS pin models a specific llm-d router version;
  `--llmd-version` and the cluster profile's router images must agree.
