# GLM decode ISL split — BLIS execution status

**Date:** 2026-12-23  
**Repos:** `/home/itaijj/inference-sim`, `/home/itaijj/inference-sim-llm-d-router`  
**Plan:** `docs/glm-decode-isl-split-blis-bottom-up-plan.md`

**Working branches:**

- `curvebender-tools`: `glm-decode-isl-split-blis-bottom-up-plan`
- `inference-sim`: `glm-isl-split-blis`, commit `bb15ae124`
- `inference-sim-llm-d-router` PR branch: `glm-prompt-band`, commit `d58e7898`
- `inference-sim-llm-d-router` BLIS-base branch: `glm-prompt-band-blis-base`, commit `cb9c1df`

Two fork branches are pushed:

- `glm-prompt-band` is the clean PR branch, based on `itaijj/main`; its diff is only the
  `prompt-band` plugin and its runner registration.
- `glm-prompt-band-blis-base` is the BLIS fork base. BLIS pins this one by pseudo-version because
  it contains `blisembed`, `pkg/embed` and the audited-plugin list:

```text
replace github.com/llm-d/llm-d-router => github.com/itaijj/llm-d-router v0.0.0-20261223125947-cb9c1dfa85a1
```

That is a temporary pin. Before a BLIS PR, move it to an `inference-sim/llm-d-router` `-blis.N` tag.

## Status

The bottom-up path now runs:

1. colocated BLIS baseline — pass;
2. P/D BLIS baseline — pass;
3. minimal custom `prompt-band` llm-d plugin — pass;
4. per-instance `llm-d.ai/isl-range` labels — pass;
5. the branch's `context-length-aware` decode class split — pass.

## Alarms / corrections

- BLIS has **no `--isl` / `--osl` flags**; use `--prompt-tokens` / `--output-tokens`.
- A P/D run needs **`--num-instances`**; prefill + decode counts alone exceed the default 1.
- A scenario that states `router.epp_flags` replaces the default flags. It must repeat
  `--endpoint-selector=llm-d.ai/inference-serving=true` and `--endpoint-target-ports=8000`.
  Without them every request is `routing_rejected`.
- An Alpha custom plugin needs **`--allow-experimental-plugins`**.
- A P/D scenario needs a **`disagg-profile-handler`** router config, not `single-profile-handler`.
- The branch's **H100 / TP8 GLM-5.3** shape does not fit BLIS's catalog:
  `one rank's weights alone are 88.2 GiB` on a 79.2 GiB H100.
  The runnable proxy uses **H200, `max_model_len: 262144`**, and long range `16385-262144`.
  This is a simulator catalog limitation, not a policy failure.

## Routing result

Mixed workload: `prompt-tokens 20000`, stdev 12000, min 1024, max 40000; 64 requests;
1 prefill + 4 decode instances.

| Instance | Label | Short requests | Long requests |
| --- | --- | ---: | ---: |
| `instance_1` | `0-16384` | 29 | 0 |
| `instance_2` | `16385-262144` | 0 | 13 |
| `instance_3` | `16385-262144` | 0 | 11 |
| `instance_4` | `16385-262144` | 0 | 11 |

Reversing the labels moved the short requests to `instance_2` and the long requests to
`instance_1`, proving the split follows the label.

## Performance

At this low concurrency the mixed-workload p99 numbers did **not** improve:

| Run | short TTFT p99 | long TTFT p99 | output tok/s/GPU |
| --- | ---: | ---: | ---: |
| all decode instances long (control) | 12,737 ms | 13,438 ms | 3.573 |
| split short/long | 12,743 ms | 13,433 ms | 3.564 |

So the policy is working, but the performance hypothesis is not yet demonstrated. The next
experiment needs a higher-concurrency short-class saturation test, plus a decode-concurrency
filter so overflow is exercised.

## Tests

- fork `promptband` tests: pass
- fork `pkg/embed` tests: pass
- fork `hosting-lint`: pass
- BLIS `sim/llmd` tests: pass
- BLIS deployment contract tests: pass
- focused `cmd` router tests: pass
- full `cmd` package test: exceeded a 600 s command timeout; no failure observed

## Known limitations

- one decode pool, not two separate engine pools;
- no coordinator, Envoy or separate prefill/decode EPPs;
- no DisaggregatedSet revision gating;
- no production MTP k=1/k=3 split;
- H200/262k proxy, not H100/1M.
