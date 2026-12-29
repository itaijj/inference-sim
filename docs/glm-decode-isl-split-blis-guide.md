# Running custom or forked llm-d code with BLIS

This guide explains how to run the routing idea from the `glm-decode-isl-split` branch in BLIS, what BLIS can consume directly, and what is required to run custom or forked llm-d router code.

## Short answer

There are **two different things** people mean by "run custom/forked llm-d code with BLIS":

1. **Run a custom llm-d configuration/manifests** — for example a new EPP config, pod labels, `InferencePool`, or router flags. BLIS can do this from a scenario.
2. **Run custom llm-d Go code** — a new plugin or a fork of the router. BLIS cannot load an arbitrary router container or fork. The code must be ported into `inference-sim/llm-d-router`, audited for BLIS's hosting runtime, and allow-listed by BLIS.

The `glm-decode-isl-split` branch is mostly case 1, not case 2. It adds Kubernetes manifests and EPP configuration, and points at a prebuilt EPP image. It does **not** add BLIS code or change the llm-d router source in that branch.

BLIS is also a simulator, not an OpenAI/vLLM HTTP server. You cannot point a real llm-d deployment at BLIS as a model backend. You either simulate the router inside BLIS, or use BLIS to choose a configuration and then deploy real llm-d + vLLM. This is also stated in `curvebender-tools/docs/long-context-traces-and-blis.md`.

---

## What BLIS actually runs

BLIS does **not** run your `llm-d-router-endpoint-picker` image, Helm chart, Envoy, coordinator, or `kustomize` output. It compiles a specific fork of the router into the simulator and calls it in-process.

A `blis run` / `blis replay` router is configured only from the scenario:

- `router.epp_flags` — EPP command-line flags
- `router.endpoint_picker_config` — the `EndpointPickerConfig` YAML
- `router.manifests` — mainly `InferencePool`, `InferenceObjective`, `InferenceModelRewrite`
- `pools[].labels` — pod labels the router reads

Those are mapped in `inference-sim/cmd/router.go`. BLIS imports only:

- `github.com/llm-d/llm-d-router/blisembed` — the hosting contract
- `pkg/embed.New` — the one constructor
- the reference-config `FS`

The import guard is `sim/llmd/imports_test.go`; the policy is `.github/agent-prompts/llm-d-router-fork.md`.

So a router image digest in a Kubernetes manifest is irrelevant to BLIS except as provenance. BLIS runs the router source pinned in `stack.json` / `go.mod`.

---

## What the `glm-decode-isl-split` branch changes

The branch diff has 21 files and no Go code. It changes the GLM-5.3 H100 deployment:

- Adds a third model-server role, `decode-short`, next to `prefill` and `decode`.
- Both decode classes still carry `llm-d.ai/role: decode`, so they stay in the same `InferencePool`.
- Adds labels:
  - `llm-d.ai/isl-class: short|long`
  - `llm-d.ai/isl-range: 0-16384` or `16385-1048576`
- Adds `epp-config-g2-decode.yaml`, which uses the llm-d plugin `context-length-aware` with weight `6`, `enableFiltering: false`.
- Adds `epp-config-g2-prefill.yaml`, new g2 Helm values, and rollout guards for `decode-short`.
- The branch is **staged but not cut over**: the client `Service` still selects the g1 Envoys.

The actual custom router code is **not in this branch**. The manifests pin an EPP image digest built from a `project-cb-lab/llm-d-router`/fork build. `build/router/version` currently names a different fork commit for the image-build workflow. For BLIS, the important question is whether the pinned BLIS router fork contains the same plugin and behavior.

The branch's own report, `reports/glm-decode-isl-split-open-questions.md` Q5, already says: **the branch contains no BLIS integration, and BLIS does not model this specific class scorer or the `decode-short` split.**

---

## Path 1: Run the branch's routing idea through BLIS without changing BLIS

This is the quick path. You translate the Kubernetes/EPP inputs into a BLIS `Scenario` + `Deployment` YAML.

### What BLIS can use directly

From the branch you can reuse the **EPP plugin configuration** and the **pod labels**, after removing plugins BLIS refuses.

The plugin `context-length-aware` **is currently allow-listed** in BLIS:

```go
// inference-sim/sim/llmd/support.go
"context-length-aware": true,
```

So BLIS already has the scorer. You do not need to rebuild BLIS just to use that plugin type.

### What BLIS will refuse from the branch configs

The branch g2 EPP configs contain plugins that BLIS cannot host or whose signals BLIS does not produce. Examples:

- `disaggregatedset-rollout-screener` — BLIS pods do not have the DisaggregatedSet name/revision/role labels it reads.
- `k8s-peer-discovery` — not allow-listed / not audited for the hosted runtime.
- `p2p-syncer` — BLIS runs one router replica, so there is no cross-replica state.
- `kv-events-source` — BLIS feeds KV events only through the hosted `precise-prefix-cache-producer`; the source opens its own ZMQ subscriptions.
- `p2p-source-producer` — peer KV pulls are not modeled by the simulated engines.
- `agent-identity` — the simulated workload carries no agent identity.

So the branch's `epp-config-g2-decode.yaml` and `epp-config-g2-prefill.yaml` **as-is will be refused by BLIS**. You must make a BLIS-specific reduced config.

### A BLIS-compatible shape

A scenario is two YAML documents: `Scenario` and `Deployment`. Roughly:

```yaml
kind: Scenario
name: glm53-isl-split
engine: {kind: vllm}
model: glm-5.3
coefficients:
  - cost-model-primitives
  - cost-model-collectives
  - cost-model-host-overheads
  - cost-model-attention
  - cost-model-recurrent
  - cost-model-memory
  - cost-model-fabric

cluster:
  hardware: h100
  fabric: roce-200g
  nodes: 8
  gpus_per_node: 8
---
kind: Deployment
name: glm53-isl-split

pools:
  - role: prefill
    nodes: 4
    parallel: {tp: 8, pp: 1, dp: 1, enable_expert_parallel: false}
    engine:
      block_size: 64
      max_num_seqs: 256
      max_num_batched_tokens: 8192
      max_model_len: 1048576
      gpu_memory_utilization: 0.9

  - role: decode
    nodes: 4
    parallel: {tp: 8, pp: 1, dp: 1, enable_expert_parallel: false}
    engine:
      block_size: 64
      max_num_seqs: 64
      max_num_batched_tokens: 8192
      max_model_len: 1048576
      gpu_memory_utilization: 0.9
    labels:
      llm-d.ai/isl-range: "16385-1048576"

pd_transfer:
  connector: NixlConnector

router:
  endpoint_picker_config: routing/isl-split.yaml
```

The router config should be the branch decode config with the unsupported plugins removed, for example keeping the supported parts:

- `single-profile-handler`
- `token-producer`
- `endpoint-notification-source`
- `precise-prefix-cache-producer`
- `inflight-load-producer`
- `concurrency-detector`
- `active-request-scorer`
- `max-score-picker`
- `prefix-cache-scorer`
- `context-length-aware`
- `metrics-data-source`
- `core-metrics-extractor`
- `round-robin-fairness-policy`
- `fcfs-ordering-policy`

Then run:

```bash
cd inference-sim
go build -o blis .
./blis run --scenario my-glm53-isl-split.yaml --scenarios ./scenarios \
  --rate 10 --num-requests 100
```

For long-context traces, set `max_model_len: 1048576` explicitly; BLIS defaults to `32768`, and the branch report notes that at the default almost all AgentX traces are dropped. See `docs/long-context-traces-and-blis.md` in `curvebender-tools`.

The `blis-sweep` tool in `curvebender-tools/tools/blis-sweep/` can drive this. Its `--llmd-version` selects the BLIS release that models the llm-d version you care about:

```bash
cd tools/blis-sweep
.venv/bin/python -m blis_sweep.search setup --llmd-version v1.1.0
```

### The hard limitation: BLIS cannot exactly model the branch's two decode classes

This is the key gap.

BLIS derives pod labels from the **pool role**, not from the individual pool. In `cmd/router.go`, `poolPodLabels` maps a label to either every pod or to `decode:<key>`, `prefill:<key>`, etc. If you create two decode pools with different `llm-d.ai/isl-range` values, the second value overwrites the first for **all** decode pods. BLIS's `podLabelFunc` only receives the instance ID and the role.

So with the current CLI:

- You can run one prefill pool and one decode pool.
- You cannot give two decode pools different `llm-d.ai/isl-range` labels.
- `context-length-aware` therefore cannot reproduce the branch's short/long class split.

There is a second topology gap: the branch uses a **coordinator** and **separate prefill and decode EPPs**. BLIS's scenario has **one** `router` block and one in-process router. You would have to combine the prefill and decode configs into one disaggregating config using `disagg-profile-handler`, which is not the same as the branch's two-EPP/coordinator path.

So, exactly reproducing the branch needs at least one of:

1. A small BLIS change to carry **per-pool labels** instead of only role-scoped labels, or
2. A custom BLIS embedding/driver that supplies its own `llm.Options.PodLabels` function, or
3. A custom plugin variant that reads a signal BLIS can distinguish per pool.

Without one of those, Path 1 is an approximation, not the branch's policy.

---

## Path 2: Run custom/forked llm-d **code** with BLIS

This is the real "forked code" path. The requirements are strict.

### 1. The code must live in a BLIS-compatible router fork

Start from `inference-sim/llm-d-router`, branch `llm-d-r`. That fork already contains the hosting seam and the `blisembed` contract.

You generally **cannot** point BLIS at an arbitrary llm-d fork such as `project-cb-lab/llm-d-router` or `praveingk/llm-d-router` and expect it to compile. Those forks may not contain:

- `blisembed`
- `pkg/embed.New`
- the `hosting` runtime seam
- the hosted versions of KV events, flow control, pickers, etc.

The branch's EPP image is built from such a fork, but BLIS does not run that image. If you need that exact code, you must merge/port its changes into `inference-sim/llm-d-router`.

### 2. The plugin must be registered in the fork and reachable through `pkg/embed.New`

BLIS only constructs the router through the fork's `pkg/embed.New`. A new plugin type must be registered in the fork's EPP runner/config path and constructible through that embedding.

BLIS also refuses every plugin type it has not audited. The allow-list is:

```go
// inference-sim/sim/llmd/support.go
var supported = map[string]bool{ ... }
```

A new type runs only when **both** are true:

- the fork can host it, and
- BLIS's signal policy allows it.

`TestSupportedTypesAreHostedByTheFork` checks that every BLIS-allowed type is within what the fork can host. If you add a plugin, add it to the fork's audited set and to BLIS's `supported` map, with a test and a regenerated `sim/llmd/testdata/refusals.golden`.

### 3. The plugin must use only the hosted runtime

The fork's rule is: **the fork changes how the router is hosted, never what it decides.** A plugin that directly does any of these will not work or will be rejected by the hosting lint:

- `time.Now` / wall-clock reads
- `time.After` / timers / deadlines
- raw `go func()` goroutines
- blocking waits without `rt.Park`
- global random draws
- unsynchronized map iteration
- direct outbound HTTP
- direct ZMQ subscriptions for KV events

They must go through the runtime:

- `rt.Now()`
- `rt.Go`, `rt.Park`
- `rt.NewTimer` / `rt.NewTicker`
- `rt.Rand`
- sorted or seeded-shuffled order
- `hosting.Transport`
- hosted KV-event producers

The fork's checks are:

```bash
cd llm-d-router
go run ./hack/hosting-lint
go run ./hack/hosting-lint -budget
```

A release must also pass the fork's `apidiff`, conformance, determinism, and test suites. BLIS's `.claude/skills/blis-llmd-upgrade/SKILL.md` is the full procedure.

### 4. Every signal the plugin reads must exist in BLIS

This is often the real blocker. BLIS simulates engines and workloads, but it does not produce every real-world signal.

Examples:

- Prompt token counts, active requests, concurrency, KV metrics, prefix-cache events, pod labels — generally available.
- Output-length estimates — not exposed/used by the branch.
- Multimodal inputs — not modeled.
- Peer KV pulls — not modeled.
- DCGM GPU telemetry — not modeled.
- DisaggregatedSet revision labels — not on simulated pods.
- Coordinator headers — no coordinator in BLIS.
- Custom endpoint attributes — not on simulated pods.

A plugin that depends on one of those gets a reason in `signalReasons` and is refused at startup.

### 5. Pin the fork correctly

BLIS has exactly one permitted `replace`:

```go
replace github.com/llm-d/llm-d-router => github.com/inference-sim/llm-d-router vX.Y.Z-blis.N
```

While a fork PR is open, a temporary pseudo-version to an exact pushed head is allowed and marked `TEMPORARY`; the BLIS PR stays draft. Once merged and tagged, move to the `-blis.N` tag.

Typical changes:

```bash
cd inference-sim

# temporary while the fork PR is open
go mod edit -replace github.com/llm-d/llm-d-router=github.com/<you>/llm-d-router@<pseudo-version>
go mod tidy

# after the fork is tagged
go mod edit -replace github.com/llm-d/llm-d-router=github.com/inference-sim/llm-d-router@vX.Y.Z-blis.N
go mod tidy
```

Then update `stack.json` / `cmd/blismain/stack.json` with `go run ./internal/stack/cmd/stackgen`, run:

```bash
go test ./...
golangci-lint run ./...
go build -o blis .
```

The relevant guides are:

- `inference-sim/.github/agent-prompts/llm-d-router-fork.md`
- `inference-sim/.github/agent-prompts/cross-repo-changes.md`
- `inference-sim/.github/agent-prompts/extension-recipes.md`
- `inference-sim/.claude/skills/blis-llmd-upgrade/SKILL.md`

---

## Bottom line for `glm-decode-isl-split`

- **You cannot feed the branch's Kubernetes manifests, Helm values, coordinator, Envoy config, or EPP image to BLIS.** BLIS does not run those.
- **You can reuse the idea and the supported parts of the EPP config** — especially `context-length-aware` — by writing a BLIS `Scenario` + `Deployment`.
- **The branch's exact policy is not currently expressible in BLIS** because:
  - BLIS labels pods by role, so two decode pools cannot carry different `llm-d.ai/isl-range` values.
  - BLIS has one router config per run, not a prefill EPP + decode EPP + coordinator.
  - Several branch plugins (`disaggregatedset-rollout-screener`, `k8s-peer-discovery`, `p2p-syncer`, `kv-events-source`, `p2p-source-producer`, `agent-identity`) are refused.
- **To run the exact fork code**, port the needed router changes into `inference-sim/llm-d-router`, make them use the hosted runtime, add them to BLIS's allow-list, and pin the fork. That is a router-fork + BLIS change, not a manifest change.
- **To close the branch-specific modeling gap**, the smallest BLIS change is likely to support labels per pool, not just per role, so two decode pools can carry different `llm-d.ai/isl-range` labels. That plus a combined/adapted EPP config would let BLIS test the class-scoring policy, though still not the real coordinator/two-EPP topology.
