**What type of PR is this?**

/kind feature

**What this PR does / why we need it**:

Adds a minimal `prompt-band` scheduling scorer and registers it in the EPP runner.

The plugin scores every candidate endpoint identically:

- `1.0` when the request's tokenized prompt length is inside the inclusive `[min, max]` band;
- `0.0` otherwise.

It reads only `TokenizedPromptDataKey`, which the tokenizer producer already supplies. It has no
endpoint-label dependency, no Kubernetes discovery, no KV-event subscription, no timers, no
goroutines and no randomness.

This is intentionally a small plugin, not the final routing policy. It exists to validate the
custom-plugin path in BLIS before exercising an endpoint-label-aware short/long policy:

1. BLIS baseline runs already work with stock llm-d configurations.
2. This PR adds a minimal custom plugin that BLIS can host and allow-list.
3. The follow-up BLIS work adds per-instance endpoint labels and runs the existing
   `context-length-aware` scorer as the actual short/long decode-class policy.

Keeping this plugin separate means the BLIS change does not need to carry a new router plugin, and
this router change does not need to carry simulator-specific code.

Configuration:

```yaml
plugins:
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

The plugin is registered at `StabilityAlpha`, so a configuration that uses it must also pass
`--allow-experimental-plugins`.

**Which issue(s) this PR fixes**:

Fixes #

**Special notes for your reviewer**:

- This PR contains only the plugin, its unit test, and the runner registration.
- It does not add BLIS hosting code, endpoint labels, the short/long policy, or a simulator pin.
- The plugin is a smoke-test scorer; the intended production policy remains
  `context-length-aware` with `llm-d.ai/isl-range`.

Testing performed:

```sh
go test ./pkg/epp/framework/plugins/scheduling/scorer/promptband/...
go test ./cmd/epp/runner -run '^$'
```

Both pass. The plugin was also built and exercised through the BLIS router fork as a custom-plugin
bring-up test.

**Release note** _(write `NONE` if no user-facing change)_:
```release-note
NONE
```
