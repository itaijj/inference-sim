# Bottom-up plan: running the GLM short/long policy on BLIS

**Status:** design and code plan. No changes have been applied to `inference-sim` or the
`inference-sim/llm-d-router` fork yet.

**Goal:** build in three independently testable steps:

1. a simple BLIS baseline run;
2. a minimal custom llm-d plugin that runs inside BLIS;
3. the branch's `context-length-aware` short/long policy running in BLIS.

The third step is an **approximation** of production: BLIS still has one prefill and one decode
pool, no coordinator, no Envoy, and no separate g2 EPP/Helm release. The plan closes the one
modeling gap that matters for this policy: per-instance endpoint labels.

---

## Phase 0 — Preconditions

### 0.1 Build and verify BLIS

```sh
cd /home/itaijj/inference-sim
go version                  # 1.27.2+
go build -o blis .
./blis version
./blis router-configs --json | head
```

### 0.2 Confirm the router fork and plugin policy

The EPP config is not read from Kubernetes. It is read from the scenario:

- `router.endpoint_picker_config`
- `router.epp_flags`, including `--config-file=...`
- `router.manifests`
- `pools[].labels`

BLIS passes the config text to its embedded router fork. It does not run the branch's EPP image.

Before adding code, record the pinned versions:

```sh
grep 'llm-d-router' go.mod
grep -n 'DefaultEPPFlags' sim/llmd/gateway.go
grep -n 'supported = map' sim/llmd/support.go
```

**Acceptance:** `blis run` works on a committed baseline scenario and `blis router-configs`
prints its embedded reference configs.

---

## Phase 1 — Simple BLIS baseline run

### 1.1 Use an existing scenario first

Do not start with the GLM branch. Start with a committed example:

```sh
cd /home/itaijj/inference-sim
./blis run \
  --scenarios examplescenarios \
  --scenario gpt-oss-120b-h100-fp4-vllm-tp2.yaml \
  --concurrency 8 \
  --num-requests 64 \
  --prompt-tokens 1024 \
  --output-tokens 128 \
  --seed 1 \
  --log error \
  --output /tmp/blis-baseline.json
```

### 1.2 Check the Result

```sh
jq '{name, requests: .requests, latency: .latency, throughput: .throughput}' /tmp/blis-baseline.json
```

Things that must be true:

- the run completes and produces one Result;
- `requests.completed > 0`;
- no gateway or engine refusal;
- re-running with the same seed gives the same Result (or only the documented noise fields differ);
- the same command with `--scenario` changed but everything else fixed gives a different Result.

### 1.3 Minimal GLM/P-D baseline

After the colocated example works, run the committed P/D example:

```sh
./blis run \
  --scenarios examplescenarios \
  --scenario glm-5-h200-3p1d-ib.yaml \
  --num-instances 4 \
  --prefill-instances 3 \
  --decode-instances 1 \
  --concurrency 8 \
  --num-requests 64 \
  --prompt-tokens 1024 \
  --output-tokens 128 \
  --seed 1 \
  --log error \
  --output /tmp/blis-pd-baseline.json
```

**Acceptance:** both a colocated and a P/D run work before any plugin code is written.

---

## Phase 2 — A minimal custom llm-d plugin that runs on BLIS

The smallest useful plugin is a prompt-length band scorer. It reads only the tokenized prompt
length, which BLIS already produces, and it has no Kubernetes, KV-event, peer or coordinator
dependency.

### 2.1 Plugin code

In the **BLIS router fork** (`inference-sim/llm-d-router`, branch `llm-d-r`), add:

`pkg/epp/framework/plugins/scheduling/scorer/promptband/prompt_band.go`

```go
package promptband

import (
	"context"
	"encoding/json"
	"fmt"

	"github.com/llm-d/llm-d-router/pkg/epp/framework/interface/plugin"
	"github.com/llm-d/llm-d-router/pkg/epp/framework/interface/scheduling"
	tokenproducer "github.com/llm-d/llm-d-router/pkg/epp/framework/plugins/requestcontrol/dataproducer/tokenizer"
)

const PromptBandType = "prompt-band"

type parameters struct {
	Min int `json:"min"`
	Max int `json:"max"`
}

type PromptBand struct {
	typedName plugin.TypedName
	min, max  int
}

var _ scheduling.Scorer = &PromptBand{}

func Factory(name string, raw *json.Decoder, _ plugin.Handle) (plugin.Plugin, error) {
	p := parameters{Min: 0, Max: 1 << 30}
	if raw != nil {
		if err := raw.Decode(&p); err != nil {
			return nil, fmt.Errorf("prompt-band: %w", err)
		}
	}
	if p.Min < 0 || p.Max < p.Min {
		return nil, fmt.Errorf("prompt-band: invalid range %d-%d", p.Min, p.Max)
	}
	return &PromptBand{
		typedName: plugin.TypedName{Type: PromptBandType, Name: name},
		min:       p.Min,
		max:       p.Max,
	}, nil
}

func (p *PromptBand) TypedName() plugin.TypedName { return p.typedName }

func (p *PromptBand) Category() scheduling.ScorerCategory {
	return scheduling.Affinity
}

func (p *PromptBand) Consumes() plugin.DataDependencies {
	return plugin.DataDependencies{
		Required: map[plugin.DataKey]any{
			tokenproducer.TokenizedPromptDataKey: scheduling.TokenizedRequest{},
		},
	}
}

func (p *PromptBand) Score(
	_ context.Context,
	req *scheduling.InferenceRequest,
	endpoints []scheduling.Endpoint,
) map[scheduling.Endpoint]float64 {
	n := 0
	if req != nil && req.Body != nil && req.Body.TokenizedRequest != nil {
		n = req.Body.TokenizedRequest.TokenCount()
	}
	in := n >= p.min && n <= p.max

	out := make(map[scheduling.Endpoint]float64, len(endpoints))
	for _, ep := range endpoints {
		if in {
			out[ep] = 1.0
		} else {
			out[ep] = 0.0
		}
	}
	return out
}
```

This deliberately differs from `context-length-aware`: it is a scalar request-side band, not an
endpoint-label matcher. That makes Phase 2 a pure plugin smoke test.

### 2.2 Register the plugin in the fork

In `cmd/epp/runner/runner.go`:

```go
import promptband "github.com/llm-d/llm-d-router/pkg/epp/framework/plugins/scheduling/scorer/promptband"

// in the registration block:
fwkplugin.Register(promptband.PromptBandType, fwkplugin.StabilityAlpha, promptband.Factory)
```

### 2.3 Allow it in BLIS

In `sim/llmd/support.go`, add to `supported`:

```go
"prompt-band": true,
```

No new signal reason is needed: `TokenizedPromptDataKey` is already produced.

### 2.4 Add an EPP config for the smoke test

`examplescenarios/router/prompt-band.yaml`:

```yaml
apiVersion: llm-d.ai/v1
kind: EndpointPickerConfig
plugins:
- type: single-profile-handler
- type: prompt-band
  name: band
  parameters: {min: 0, max: 2048}
- type: max-score-picker
schedulingProfiles:
- name: default
  plugins:
  - pluginRef: band
  - pluginRef: max-score-picker
```

Use it from a scenario:

```yaml
router:
  endpoint_picker_config: router/prompt-band.yaml
```

### 2.5 Run it

```sh
cd /home/itaijj/inference-sim
./blis run \
  --scenarios examplescenarios \
  --scenario gpt-oss-120b-h100-fp4-vllm-tp2.yaml \
  --concurrency 8 --num-requests 64 \
  --prompt-tokens 1024 --output-tokens 128 --seed 1 \
  --output /tmp/blis-prompt-band.json
```

### 2.6 Acceptance checks

- the router configuration loads; no `unknown plugin`, allow-list or hosting-lint refusal;
- `prompt-band` appears in the router's startup logs at debug level or is exercised by a unit test;
- with `max: 1`, the band never matches and routing differs from `max: 2048` if the scenario has more
  than one endpoint;
- `go test ./sim/llmd/...` still passes;
- in the fork, `go test ./pkg/epp/framework/plugins/scheduling/scorer/promptband/...` passes;
- `go run ./hack/hosting-lint` passes in the fork.

**Stop here if Phase 2 fails.** Do not debug the GLM policy on top of an unproven plugin path.

---

## Phase 3 — Run the branch's `context-length-aware` policy in BLIS

### 3.1 Key insight: the two GLM classes share one engine definition

In the branch, `decode-short` reuses `&decode-pod-spec`: identical engines, env, TP, KV cache and
JIT cache. Only the role name and `llm-d.ai/isl-range` label differ.

So BLIS does **not** need two different engine configurations for the first experiment. It needs:

- one decode pool with several instances;
- different `llm-d.ai/isl-range` labels on those instances;
- the existing `context-length-aware` plugin in the decode profile.

This avoids the much larger change of supporting two decode pools with separate engines.

### 3.2 Add per-instance labels to a single pool

The current `cmd/router.go` compresses pool labels to role scope:

```text
decode:llm-d.ai/isl-range: "16385-1048576"
```

Two decode instances in the same role therefore collide.

Add a router-level, instance-scoped label input. This is the smallest change:

In the BLIS scenario contract, `deployment.Router`:

```go
type Router struct {
    // existing fields ...
    InstanceLabels []InstanceLabel `yaml:"instance_labels,omitempty"`
}

type InstanceLabel struct {
    Instance string            `yaml:"instance"`
    Labels   map[string]string `yaml:"labels"`
}
```

Scenario example:

```yaml
router:
  endpoint_picker_config: router/isl-split.yaml
  instance_labels:
    - instance: instance_1
      labels:
        llm-d.ai/isl-range: "0-16384"
    - instance: instance_2
      labels:
        llm-d.ai/isl-range: "16385-1048576"
```

In `cmd/router.go`, merge them into the existing `PodLabels` map with an instance prefix:

```go
for _, il := range r.InstanceLabels {
    for k, v := range il.Labels {
        if in.PodLabels == nil {
            in.PodLabels = map[string]string{}
        }
        in.PodLabels[il.Instance+":"+k] = v
    }
}
```

Extend `podLabelFunc` so `instance_<n>:<key>` applies only to that instance:

```go
for k, v := range extra {
    if owner, key, ok := strings.Cut(k, ":"); ok &&
        strings.HasPrefix(owner, "instance_") && cluster.InstanceID(owner) == id {
        labels[key] = v
        continue
    }
    // existing unscoped and role-scoped handling
}
```

Do not replace the existing role-scoped path; keep it for `prefill:key` / `decode:key`.

### 3.3 BLIS-compatible decode EPP config

Start from the branch's `epp-config-g2-decode.yaml`, but extract the inner
`EndpointPickerConfig` and remove what BLIS will not host:

Remove:

- `k8s-peer-discovery`
- `p2p-syncer`
- `kv-events-source`
- `p2p-source-producer`
- `agent-identity`
- `disaggregatedset-rollout-screener`

Keep the parts the policy needs:

- `single-profile-handler`
- `token-producer` or the automatic tokenizer producer
- `endpoint-notification-source`
- `precise-prefix-cache-producer` only if the scenario’s engines publish KV events
- `inflight-load-producer`
- `concurrency-detector`
- `decode-prefix-scorer`
- `active-request-scorer`
- `context-length-aware`
- `max-score-picker`
- flow-control policies if the scenario needs them

The first policy run should use the smallest config that contains `context-length-aware` and
`max-score-picker`, then add prefix/load/flow-control back one at a time.

Example minimal config:

```yaml
apiVersion: llm-d.ai/v1
kind: EndpointPickerConfig
plugins:
- type: single-profile-handler
- type: context-length-aware
  name: decode-isl-class
  parameters:
    label: llm-d.ai/isl-range
    enableFiltering: false
- type: max-score-picker
schedulingProfiles:
- name: default
  plugins:
  - pluginRef: decode-isl-class
    weight: 6
  - pluginRef: max-score-picker
```

### 3.4 First policy run: one class only

Run with every decode instance labelled long. This proves the plugin is active and does not crash:

```yaml
router:
  endpoint_picker_config: router/isl-split.yaml
  instance_labels:
    - {instance: instance_1, labels: {llm-d.ai/isl-range: "16385-1048576"}}
```

Expected: short requests still get routed; the class scorer is neutral or out-of-range for the
short ones; no refusal; no request errors.

### 3.5 Second policy run: split labels

Use one short instance and several long instances:

```yaml
pools:
  - role: prefill
    nodes: 1
    parallel: {tp: 8, pp: 1, dp: 1}
    engine: {max_model_len: 1048576, block_size: 64, max_num_seqs: 256, max_num_batched_tokens: 8192}
  - role: decode
    nodes: 4
    parallel: {tp: 8, pp: 1, dp: 1}
    engine: {max_model_len: 1048576, block_size: 64, max_num_seqs: 64, max_num_batched_tokens: 256}

pd_transfer:
  connector: NixlConnector

router:
  endpoint_picker_config: router/isl-split.yaml
  instance_labels:
    - {instance: instance_1, labels: {llm-d.ai/isl-range: "0-16384"}}
    - {instance: instance_2, labels: {llm-d.ai/isl-range: "16385-1048576"}}
    - {instance: instance_3, labels: {llm-d.ai/isl-range: "16385-1048576"}}
    - {instance: instance_4, labels: {llm-d.ai/isl-range: "16385-1048576"}}
```

Run with a mixed long-context replay, not a uniform synthetic load:

```sh
./blis replay \
  --scenario glm53-isl-split.yaml \
  --scenarios ./scenarios \
  --workload agentx \
  --max-context-length 1048576 \
  --concurrency 8 \
  --output /tmp/glm53-isl-split.json
```

The exact replay flag spelling must be taken from `blis replay --help` in the pinned build. The
important settings are: mixed AgentX traces, 1M max context, enough decode instances for both
classes.

### 3.6 What is still not modeled

Even after per-instance labels:

- one router, not the branch's coordinator + prefill EPP + decode EPP;
- no Envoy proxy;
- no `decode-short` as a separate engine pool (same engine settings only);
- no DisaggregatedSet revision gating;
- no precise KV-event subscription except the hosted producer;
- no production MTP k=1/k=3 split unless the scenario sets it.

The result validates the **class-scoring policy**, not the production deployment.

---

## Execution log and corrections (2026-12-23)

The plan was executed against `/home/itaijj/inference-sim` and
`/home/itaijj/inference-sim-llm-d-router` (both `go1.27.4`).

### Corrections found before the policy ran

1. **BLIS has no `--isl` / `--osl` flags.** Use `--prompt-tokens` and `--output-tokens`.
2. **A P/D run needs `--num-instances`.** `--prefill-instances 3 --decode-instances 1` alone
   fails: `3 + 1 ... exceeds num-instances (1)`. Add `--num-instances 4`.
3. **A custom `epp_flags` list replaces the default flags.** If a scenario sets
   `--allow-experimental-plugins`, it must also repeat
   `--endpoint-selector=llm-d.ai/inference-serving=true` and
   `--endpoint-target-ports=8000`; otherwise the router has no endpoints and every request is
   `routing_rejected`.
4. **An Alpha custom plugin needs `--allow-experimental-plugins`.** The first `prompt-band`
   run failed at plugin stability validation until that flag was added.
5. **A P/D scenario cannot use a single-profile EPP config.** BLIS refuses it with
   `the router configuration has no disagg-profile-handler`. The config must include
   `always-disagg-pd-decider`, `disagg-profile-handler`, and `prefill-filter` / `decode-filter`.
6. **The branch's H100 shape does not fit BLIS's GLM-5.3 catalog at TP8.** BLIS refuses:
   `one rank's weights alone are 88.2 GiB` on a 79.2 GiB H100. The runnable proxy uses H200,
   `max_model_len: 262144`, and a long label `16385-262144`. This is a hardware/context
   limitation of the simulator catalog, not a policy failure.

### Results

- Colocated baseline: 64/64 completed.
- P/D baseline: 64/64 completed after adding `--num-instances 4`.
- `prompt-band` plugin: 64/64 completed after the flags were corrected.
- Fork plugin tests and `hosting-lint`: pass.
- BLIS `sim/llmd` tests: pass (79 s).
- BLIS `substrate/contracts/spec/deployment` tests: pass.
- Focused `cmd` router tests: pass.
- The full `cmd` package test exceeded the 600 s command timeout; it was not observed to fail.

### Policy routing result

Scenario: `glm53-isl-split-h200-proxy`, 1 prefill + 4 decode instances, mixed prompts
(`prompt-tokens 20000`, stdev 12000, min 1024, max 40000), 64 requests.

| Instance label | Short requests | Long requests |
| --- | --- | --- |
| `instance_1` short | 29 | 0 |
| `instance_2` long | 0 | 13 |
| `instance_3` long | 0 | 11 |
| `instance_4` long | 0 | 11 |

Reversing the labels moved the short requests to `instance_2` and the long requests to
`instance_1`, proving the split follows `llm-d.ai/isl-range`, not the instance number.

At this low concurrency the mixed-workload p99 numbers did not improve: short TTFT p99 was
12,743 ms with the split versus 12,737 ms with all-long labels, and throughput/GPU was 3.564 vs
3.573. The routing policy is working; the performance hypothesis is not yet demonstrated. A
higher-concurrency run is needed before claiming a latency benefit.

## Evaluation plan

### E1 — Baseline correctness

| Test | Command | Pass condition |
| --- | --- | --- |
| Colocated baseline | existing gpt-oss scenario | one Result, completed > 0, no refusal |
| P/D baseline | `glm-5-h200-3p1d-ib.yaml` | prefill and decode both used, no dropped-at-decode |
| Determinism | same seed twice | Result equality apart from declared noise fields |

### E2 — Minimal plugin correctness

| Test | Pass condition |
| --- | --- |
| Plugin loads | no unknown-plugin/allow-list refusal |
| Band `max: 0` vs `max: 2048` | routing distribution changes only when there is more than one endpoint |
| Hosting lint | `go run ./hack/hosting-lint` passes |
| Unit test | plugin returns 1.0 in band, 0.0 out of band, neutral for missing token data as chosen |
| BLIS tests | `go test ./sim/llmd/...` passes |

### E3 — Policy correctness

Run the same scenario four ways:

1. **Control A:** no scorer, one decode pool.
2. **Control B:** scorer present, all decode labels identical.
3. **Treatment:** scorer present, 1 short + N long decode instances.
4. **Reverse control:** swap which instance is short, to prove the result follows the label, not
   the instance number.

Checks:

- all decode endpoints remain selectable (`enableFiltering: false`);
- no request errors increase;
- short prompts are routed to the short-labelled instance when it has capacity;
- when the short instance is saturated, short prompts still complete on long instances;
- long prompts go to long instances;
- results are stable across two seeds / two repeats.

### E4 — Performance comparison

Metrics to collect from each Result:

| Metric | Why |
| --- | --- |
| TTFT p50/p90/p99, short-prompt bucket | primary policy benefit |
| TTFT p50/p90/p99, long-prompt bucket | guardrail |
| ITL p50/p90/p99, both buckets | interference check |
| request e2e p99, both buckets | user-visible tail |
| output tokens/s and output tokens/s/GPU | throughput guardrail |
| requests completed / dropped / rejected | correctness and starvation |
| per-instance request count | verify the split actually happened |
| class overflow count | verify `enableFiltering: false` works |

### E5 — Success criteria

Proposed, to be agreed before coding the policy:

- **Primary:** short-prompt TTFT p99 improves by at least 10% versus Control A on the same
  scenario and seed, with at least 95% confidence over repeats (or a clear median shift if
  repeats are few).
- **Guardrail 1:** long-prompt TTFT p99 and ITL p99 do not regress by more than 5%.
- **Guardrail 2:** total output tokens/s/GPU does not drop by more than 5%.
- **Guardrail 3:** dropped/rejected requests do not increase.
- **Fairness:** no class is starved when its own instance is saturated; overflow keeps completing.
- **Operational:** no plugin refusal, no increased gateway rejection, no host-lint regression.

If BLIS cannot show the short-prompt improvement, do not tune the weight in BLIS; use BLIS only for
shape/selection and move to a real cluster measurement.

### E6 — Ablations

1. Class scorer weight: `0`, `1`, `6`, `20`.
2. `enableFiltering: true` versus `false` — expect true to fail overflow and potentially starve
   short requests when the short instance is full.
3. Prefix scorer on/off with the class scorer, to see whether class affinity or cache affinity
   dominates.
4. 1 short + 3 long versus 2 short + 2 long versus 1 short + 7 long, if the scenario is scaled.

### E7 — Reporting

Record for every run:

- BLIS commit / router fork tag;
- scenario file hash and labels;
- workload corpus and max context;
- seed, concurrency, repeats;
- the router config file hash;
- the exact instance-label map;
- all metrics above.

Label every number as **simulation**, not measurement.

---

## Implementation order

1. Phase 0 + Phase 1: no code changes.
2. Phase 2: fork plugin + BLIS allow-list + tests. Stop and review.
3. Phase 3.2: per-instance labels in BLIS. Stop and review.
4. Phase 3.3: reduced decode EPP config. Stop and review.
5. Phase 3.4–3.6: run one class, then split, then evaluate.
6. Only after that, consider a real `decode-short` decode pool with separate engine support.

## Files this plan will eventually touch

| Repo | File | Change |
| --- | --- | --- |
| `llm-d-router` fork | `pkg/epp/framework/plugins/scheduling/scorer/promptband/prompt_band.go` | new minimal plugin |
| `llm-d-router` fork | `cmd/epp/runner/runner.go` | register plugin |
| `llm-d-router` fork | plugin tests | unit tests |
| `inference-sim` | `sim/llmd/support.go` | allow `prompt-band` |
| `inference-sim` | `substrate/contracts/spec/deployment/deployment.go` | router `instance_labels` |
| `inference-sim` | `cmd/router.go` | instance-scoped `PodLabels` |
| `inference-sim` | `cmd/scenario_router_test.go` | per-instance label tests |
| `curvebender-tools` | `examples/glm53-isl-split/*.yaml` | BLIS scenario and EPP config |
| `curvebender-tools` | evaluation report | results and conclusions |
