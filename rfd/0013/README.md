---
authors: Thomas Li
state: prediscussion
discussion: "[#12](https://github.com/zinc-sig/affairs/pull/12)"
labels: direction, infrastructure
---

# [RFD] Pipeline v3 and Formula Redesign

This RFD replaces the current pipeline configuration language (pipeline config v1 and v2 — both written in HCL but using different parser strategies — atop a Concourse-shaped runtime) and the JSONB-backed evaluation formula with a unified pipeline config v3 design. The new model decouples scoring from execution, drops the toolkit-template indirection in favour of a direct `exec` primitive, and makes examination-style grading (one config grading many exam questions) a first-class case rather than a workaround.

Throughout this RFD, "v1", "v2", "v3" refer to pipeline config versions, not to HashiCorp Configuration Language (HCL) syntax versions. All three pipeline config versions use HCL2 as the underlying syntax; what differs between them is the parser strategy, the block grammar, and the runtime contract.

Scope is the **config language**, the **scenario result-emission contract**, and the **formula data model**. Runtime concerns (the engine that actually runs `exec` blocks, container isolation, workflow orchestration) are deferred to a follow-up runtime RFD. Toolkit reusability and richer per-stage result emission via plugin/framework blocks are also deferred. Because the project is still pre-production, v3 is a full replacement: no v1/v2 compatibility is retained.

Two standalone reference configs accompany this RFD:

- [`example-pipeline.hcl`](example-pipeline.hcl) — a full pipeline config for a mixed-format examination (two coding questions plus a batched MC pipeline).
- [`example-formula.hcl`](example-formula.hcl) — the corresponding formula that aggregates the pipelines' results into a final score.

## Background

The current pipeline system has accumulated three layered problems that no incremental fix addresses cleanly:

**Scoring is welded into the pipeline.** v1 and v2 pipelines declare `group { scoring { mode = "sum"; ... } }` blocks per-stage, and reference `formula.<name>.<group>.max_score` from option strings. The pipeline therefore knows the rubric's component names, max scores, and aggregation modes. This means changing the rubric (e.g., redistributing marks between correctness and style) requires editing every pipeline that references it; it also forces a 1:1 mapping between pipeline groups and formula components, which is fine for assignments but fights the examination case where one pipeline grades many questions.

**The config language is shaped around Concourse.** Stages use `use "toolkit/compilation/gcc"` to reference task templates in a separate git repository; each toolkit task is a Concourse YAML template parameterised through Concourse's `((var))` substitution. Options are typed `map[string]string` (everything is a string), variables interpolate through two different mechanisms in v1 vs v2, and the indirection through toolkit templates means a one-line `diff` invocation involves a Git repo, a Concourse task YAML, schema fetching, and option enrichment. The complexity is justified when toolkit tasks abstract real reuse; for the many trivial cases (compile one file, diff two files, run one binary), it is overhead the instructor pays without benefit.

**The examination case is awkward.** A typical exam has 10 coding questions plus 30 MC/TF/short questions. Today, one pipeline config grades one activity; mapping the exam onto pipeline groups conflates "grading aspects" (correctness, style) with "exam questions" (q1, q2, q3). Workarounds exist — generating per-question groups via v2's `dynamic` blocks — but the resulting pipeline has unclear semantics for partial failures (if q3 fails to compile, what happens to q1's score?) and forces the formula to walk a group structure that wasn't designed for it.

[RFD 0008](../0008/README.md) and [RFD 0009](../0009/README.md) move ZINC toward an event-driven, observable, extension-based architecture. A separate forthcoming runtime RFD will replace the Concourse-based execution layer. v3 of the pipeline language is the user-facing surface that needs to be in place before that runtime change lands — both to give instructors a stable syntax to author against, and to give the new runtime a clean contract to implement.

## Scope

### In scope

- **Pipeline configuration language (v3).** HCL syntax, blocks, expressions, validation rules.
- **Formula configuration language (v3).** HCL syntax for components, scoring, dynamic component generation.
- **Result emission contract.** The schema of `exec_result` records produced by stage executions and consumed by the formula.
- **Examination integration.** A `document "examination" {}` block usable by both pipeline and formula.
- **Parse-time validation rules** for both languages.

### Out of scope (deferred to follow-up RFDs)

- **Runtime architecture.** How `exec` blocks are dispatched, what isolation environment runs them, workflow orchestration (Temporal vs alternatives), worker lifecycle, container management. Covered by a forthcoming runtime RFD.
- **Toolkit reusability.** A v3 pipeline can inline `exec` blocks directly. A future "toolkit" mechanism — reusable HCL macros that expand to `exec` blocks with parameter holes — is a separate RFD.
- **Plugin / framework blocks.** Richer per-stage result emission (e.g., parsing pytest output into structured test results, a JSON-emitter plugin) is deferred. The v3 contract emits only `exit_code`, timing, and object-storage URIs for stdio.
- **Storage column shape changes.** v3 commits only to the data contracts (HCL source for pipeline and formula, the `exec_result` schema, the `pipeline.<name>.scenarios` reshape). The precise ALTER TABLE statements — what tables hold the records, what columns get added or reshaped, what existing tables retire — are the runtime RFD's concern.

### Not retained from v1/v2 (full replacement)

- The `version = 1` and `version = 2` parsers. Existing configs do not migrate automatically; they are rewritten for v3.
- The `group { ... }` block (between stage and scenario).
- The `source { uri, ref } ` block (returns with toolkit).
- The `assets { type = ... }` block (replaced by implicit mounting + the `document` block).
- `formula "..." {}` references inside the pipeline.
- `group.scoring { mode = "sum" | "deduction" | ... }` blocks.
- The `weighted_sum` and `deduction` formula modes as first-class enums (recoverable as plain HCL expressions in `scoring.total`).

## Terminology

Anchoring the terms used throughout this RFD:

- **Config** — the HCL document stored in `pipeline.config` (or its formula counterpart in `evaluation.formula`). One row per config.
- **Pipeline** — each `pipeline "<name>" { ... }` block inside a config. A pipeline is a DAG of stages over a single conceptual grading unit (one exam question, one assignment aspect, one batched MC set).
- **Stage** — a step within a pipeline. Contains exactly one `exec` block.
- **Scenario** — a parameter set within a stage. Each scenario produces exactly one `exec_result` when the stage runs.
- **Pipeline Run** — one execution of one pipeline against one submission. A config with N pipeline blocks produces N runs per submission. (Data-model detail belongs to the runtime RFD; see [Persistence](#persistence).)
- **Submission Grading** — the umbrella concept that bundles all pipeline runs for one (config, submission) pair. Not a separate table; just a query view over `pipeline_run` grouped by `(config_id, delivery_id)`.

Within a pipeline, the relationship between blocks:

```mermaid
flowchart TD
    config["config"] --> pipeline["pipeline #quot;name#quot;"]
    pipeline --> stage["stage #quot;name#quot;"]
    stage --> exec["exec"]
    exec --> scenario1["scenario #quot;code-1#quot;"]
    exec --> scenario2["scenario #quot;code-2#quot;"]
    exec --> more["..."]
```

A pipeline can have many stages; a stage has exactly one `exec`; an `exec` can have many scenarios (or none, in which case a single implicit `scenario "default"` is assumed).

## Proposal

The v3 design rests on five organising decisions:

1. **The pipeline is score-blind.** No `scoring {}` blocks, no `formula "..."` references, no `max_score` lookups in the pipeline. The pipeline emits raw scenario results; the formula consumes them.
2. **`exec` is the canonical primitive.** Every stage contains exactly one `exec` block that runs a command. Toolkit-style reuse becomes a separate (future) sugar layer that expands to `exec`.
3. **Stdio lives in object storage, not in the database.** Captured stdin/stdout/stderr are stored as object-storage blobs; the result record contains only URIs.
4. **Execution and testing are separate stages.** There is no assertion DSL in the pipeline. A "test" is just another `exec` (typically `diff`, or a custom comparator) whose exit code feeds the formula.
5. **The formula is full HCL.** Components are declared as HCL blocks with aggregation expressions; the top-level scoring policy is a native HCL expression rather than a mode enum. Examination-aware dynamic component generation falls out of the same `dynamic` block mechanism the pipeline uses.

A worked example illustrates the shape. For a coding exam question:

```hcl
version = 3

document "examination" { id = 1 }

pipeline "programming-q1" {
  description = "Question 1"

  stage "compile" {
    exec {
      command = "gcc"
      args    = ["-o", "q1.out", "q1.c"]
      timeout = "5s"
    }
  }

  stage "execute" {
    exec {
      command = "./q1.out"
      scenario "test1" { args = ["20"];  stdout_path = "test1_out.txt" }
      scenario "test2" { args = ["50"];  stdout_path = "test2_out.txt" }
      scenario "test3" { args = ["100"]; stdout_path = "test3_out.txt" }
    }
  }

  stage "test" {
    exec {
      command = "diff"
      scenario "test1" { args = ["test1_out.txt", "test1_expected.txt"] }
      scenario "test2" { args = ["test2_out.txt", "test2_expected.txt"] }
      scenario "test3" { args = ["test3_out.txt", "test3_expected.txt"] }
    }
    visibility {
      filter { effect = "hide" until = "collection_stop" }
    }
  }
}
```

And the corresponding formula:

```hcl
version = 3

document "examination" { id = 1 }

locals {
  test_codes = ["test1", "test2", "test3"]
}

pipeline "programming-q1" {}

component "q1" {
  max_score = document.examination.questions["q1"].marks
  score     = sum([for code in local.test_codes :
                   document.examination.questions["q1"].marks / length(local.test_codes)
                   if succeeded(pipeline["programming-q1"].scenarios[code].test)])
}

scoring {
  max_score = 100
}
```

The rest of this RFD details each piece.

## Pipeline language

### Top-level structure

A pipeline config is one HCL file containing:

- **`version = 3`** — required, top-level attribute. Configs without this (or with a different value) are rejected at parse time.
- **`locals { ... }`** — optional, at most one. Declares named values usable as `local.<name>` in any expression in the file. (See [Locals](#locals) below for the declaration-order rule.)
- **`document "<type>" { id = <int> }`** — optional, at most one block per type. Resolves to a fixed snapshot of the named document at parse time. Only `"examination"` is defined in v3.
- **`pipeline "<name>" { ... }`** — one or more. Each is an independent DAG.

There are no other top-level blocks. `source` and `assets` are dropped (see [Abandoned ideas](#abandoned-ideas)). Cross-file `import`/`include` is not supported.

### Pipeline block

```hcl
pipeline "name" {
  description = "human-readable text"   # optional, UI-only
  stage "..." { ... }
  stage "..." { ... }
  # ...
}
```

- The label (here, `"name"`) is the pipeline's identifier. Labels must match `[a-zA-Z0-9_-]+` — the same character class as scenario codes — to keep names safe across HCL syntax (dotted vs bracketed access) and downstream paths. Formulas reference the pipeline's results via the reserved top-level namespace `pipeline.<name>` (or `pipeline["<name>"]` when the label isn't a bare HCL identifier — e.g., contains dashes).
- Multiple pipelines in one config are allowed and are the norm for examination cases.
- Pipelines are independent: no shared state, no inter-pipeline `depends_on`, no cross-pipeline references in HCL. They execute in parallel at runtime.
- A pipeline must contain at least one `stage` block (after dynamic expansion).

### Stage block

```hcl
stage "name" {
  depends_on = ["other_stage"]   # optional; default = previous stage in declaration order
  exec { ... }                    # required, exactly one
  visibility { ... }               # optional
}
```

- The label is the stage identifier. Must be unique within the pipeline. (Stage labels are not required to be HCL identifiers in v3 since they are referenced only as map keys under `pipeline.<name>.scenarios[<code>]`, never as bare names in expressions.)
- `depends_on` lists other stage names that must complete successfully before this stage runs. The default (when omitted) is the previous stage in declaration order — making the common linear case (`compile → execute → test`) implicit. **For the first stage in declaration order**, the implicit default is `depends_on = []` (no dependencies). Set `depends_on = []` explicitly to opt a non-first stage out of the implicit chain (useful for stages that should run in parallel with the first stage).
- Stages run in topological order from the `depends_on` graph. Cycles are rejected at parse time.
- **Success-gating semantics:** if any dependency stage ends in the `failed`, `error`, or `skipped` state, this stage's scenarios all receive `skipped: true` in their results and the stage's own state becomes `skipped`. (See [Result emission contract](#result-emission-contract).)

A stage's overall state is derived from its scenarios' results:

| Stage state | Condition |
|---|---|
| `success` | All scenarios ran and have `exit_code == 0`, `!timed_out`, `error == null`, `!skipped`. |
| `failed`  | At least one scenario has `exit_code != 0` (and is not `timed_out`/`error`); no `timed_out`/`error` scenarios. |
| `error`   | Any scenario has `timed_out == true` or `error != null`. |
| `skipped` | Stage was gated out by a `depends_on` dependency (every scenario has `skipped: true`). |

`error` outranks `failed` (an infrastructure-level failure on any scenario dominates a normal test failure on another). `failed` outranks `success`. `skipped` is exclusive — a skipped stage has no other state.
- Scenarios *within* a single stage run in parallel; they are independent.

### Exec block

The `exec` block is the heart of v3: every stage contains exactly one, and every command the runtime issues is the resolution of one `exec` block for one scenario.

```hcl
exec {
  command       = "diff"
  args          = ["a.txt", "b.txt"]
  stdin_content = "raw input string"        # mutually exclusive with stdin_path at the same level
  stdin_path    = "fixtures/input.txt"
  stdout_path   = "output.txt"
  stderr_path   = "error.txt"
  timeout       = "5s"
  env           = { LANG = "C", DEBUG = "1" }
  workdir       = "./subdir"

  scenario "test1" {
    args        = ["20"]
    stdout_path = "test1_output.txt"
  }

  dynamic "scenario" {
    for_each = ...
    labels   = [...]
    content { ... }
  }
}
```

#### Attribute placement

| Attribute       | At exec level | At scenario level |
|-----------------|---------------|-------------------|
| `command`       | **required**  | **forbidden** (parse error) |
| `args`          | optional      | optional |
| `stdin_content` | optional, mutually exclusive with `stdin_path` at this level | same |
| `stdin_path`    | optional, mutually exclusive with `stdin_content` at this level | same |
| `stdout_path`   | optional      | optional |
| `stderr_path`   | optional      | optional |
| `timeout`       | optional      | optional |
| `env`           | optional      | optional |
| `workdir`       | optional      | optional |

`command` is exec-level only because the point of scenarios is "same command, different parameters." Differing commands belong in different stages.

#### Inheritance and merging

When the runtime resolves a scenario for execution:

- `command` — always taken from `exec.command`.
- `args` — scenario's `args` if set, else exec's `args`, else `[]`. **Replace, not append.**
- `stdin_*` — if the scenario sets either `stdin_content` or `stdin_path`, that value wins (and shadows whichever the exec set). If the scenario sets neither, fall back to whichever the exec set. If neither anywhere, no stdin is provided.
- `stdout_path` / `stderr_path` — scenario's if set, else exec's, else null (no file write; stdio is still captured to object storage unconditionally).

**Path resolution for `stdin_path`, `stdout_path`, `stderr_path`.** A path without a leading `/` is resolved relative to the exec's effective `workdir` (which is itself relative to the stage's root workdir; see [`workdir` constraints](#workdir-constraints) below). An absolute path (leading `/`) is resolved as-is against the container filesystem. Absolute paths are allowed for these attributes — `stdin_path = "/dev/null"` is a common and valid pattern — because the container's filesystem is itself the sandbox boundary; HCL does not need to enforce path constraints the runtime already enforces. The `..` segment is still rejected to prevent unintentional traversal-via-relative-path.
- `timeout` — scenario's if set, else exec's, else runtime default.
- `env` — **merged** key-by-key: exec's env, then scenario's env overlaid; scenario wins on conflict.
- `workdir` — scenario's if set, else exec's, else `.` (the stage's root workdir).

`args` replaces because list-append is hard to reason about across multiple inheritance layers; `env` merges because that's the natural semantics for maps and the common case (shared base env + per-scenario additions) is what authors expect.

**Idiomatic pattern for shared-prefix args.** Because `args` replaces (not appends), the canonical pattern for "shared command flags plus per-scenario tail" uses `locals` and `concat`:

```hcl
locals {
  diff_base = ["--ignore-case", "--strip-trailing-cr"]
}

exec {
  command = "diff"
  scenario "test1" { args = concat(local.diff_base, ["out1.txt", "exp1.txt"]) }
  scenario "test2" { args = concat(local.diff_base, ["out2.txt", "exp2.txt"]) }
}
```

<a id="workdir-constraints"></a>
**`workdir` constraints.** The base directory is the stage's root workdir, set by the runtime. The `exec.workdir` attribute is interpreted relative to that root. Absolute paths (leading `/`), empty strings, and any path with a `..` segment are all rejected at the validate phase. The literal value `"."` is allowed (it's the default).

#### Scenarios

A stage's scenarios are declared either statically (`scenario "code" { ... }`) or dynamically (`dynamic "scenario" { for_each = ... }`); they can be mixed.

- Scenario codes must be unique within a stage. Codes must match `[a-zA-Z0-9_-]+` — letters, digits, hyphen, underscore. Dynamic-block-generated labels that don't match this pattern are validate-phase errors. (This is stricter than the HCL syntax for block labels and prevents brittle codes from URL-encoding, shell escaping, or path quirks downstream.)
- The same code across different stages of the same pipeline refers to the same logical scenario — the formula's `pipeline.<pipeline-name>.scenarios[<code>]` will have entries for each stage that declared it. (See [Result emission contract](#result-emission-contract).)
- The code `"default"` is reserved for the implicit single-scenario case. Explicitly declaring `scenario "default" {}` is a parse error.
- A stage with no `scenario` or `dynamic "scenario"` blocks at all gets one implicit scenario with code `"default"`.

#### Dynamic scenarios

```hcl
dynamic "scenario" {
  for_each = [for q in document.examination.questions : q if q.type == "mc"]
  labels   = [scenario.value.id]
  content {
    args = ["--ignore-case", "${scenario.value.id}.txt", "${scenario.value.id}.expected.txt"]
  }
}
```

Standard HCL2 `dynblock` extension semantics:
- `for_each` takes any iterable (list, map, set, object).
- `labels` provides the labels for the generated blocks (the scenario code in this case).
- `content` is the body template, with the iterator variable in scope.

All `dynamic` expansion happens at the **parse phase** (not at runtime; see [Validation](#validation) for the parse-vs-validate phase distinction). The resolved pipeline structure — concrete list of stages, scenarios, evaluated attributes — is fixed once the parse phase completes.

#### Constraints on `command`

- No implicit shell — `command` is the program name; `args` is the argument list. Shell features (`&&`, `|`, `>`, glob) require explicit `command = "/bin/sh"; args = ["-c", "..."]`. This is a deliberate constraint to keep stage semantics inspectable.
- No `script` heredoc attribute. If shell-style multi-line work is needed, use `command = "/bin/sh"; args = ["-c", "<script>"]`. (Reconsidered in a follow-up if absence becomes consistently painful.)

### Visibility block

```hcl
stage "execute" {
  exec { ... }
  visibility {
    # Default: hide everything.
    filter { effect = "hide" }
    # Reveal stdout/stderr only when the binary exited cleanly.
    # Failure stdio might contain sensitive test inputs or system info.
    filter {
      effect   = "none"
      selector = ["stdout", "stderr"]
      when     = "exit_on_zero"
    }
    # Always show metadata so students can see their binary ran, what it
    # was invoked with, and how long it took. Safe here because this is
    # an execution stage — `exit_code` reflects whether the program itself
    # ran, not whether the output was correct. (Don't do this on a test
    # stage that runs `diff`: there, `exit_code == 0` literally reveals
    # whether the student passed the case, which defeats deadline-gating.)
    filter {
      effect   = "none"
      selector = ["metadata"]
    }
    # Re-hide non-metadata artifacts until the deadline. Selector
    # explicitly omits "metadata" so the prior reveal stands; a
    # selector-less hide here would override metadata visibility too.
    filter {
      effect   = "hide"
      selector = ["stdin", "stdout", "stderr"]
      until    = "collection_stop"
    }
  }
}
```

Visibility is stage-level (no per-scenario override) and is evaluated at result-display time, not at exec time. The pipeline always captures everything; the API filters at read time.

**Filter attributes:**

| Attribute  | Values                                                | Semantics |
|------------|-------------------------------------------------------|-----------|
| `effect`   | `"hide"` or `"none"`                                  | `"hide"` marks the selected artifacts hidden; `"none"` clears a previous `"hide"`. |
| `selector` | subset of `["stdin", "stdout", "stderr", "metadata"]` | Which artifacts the filter applies to. Empty (or omitted) = all. `"metadata"` covers `command`, `args`, `exit_code`, `timed_out`, `skipped`, `error`, `duration_ms`, timestamps. |
| `when`     | `"exit_on_zero"` (only value defined in v3)           | State condition. The filter only applies when the scenario's exit_code is 0. |
| `until`    | `"collection_stop"` (only value defined in v3)        | Time condition. The filter only applies while the current time is before the collection's `stop_at`. If the activity has no associated collection or the collection has no `stop_at`, the filter is treated as **always applying** (the deadline-gate never relaxes). |

**Semantics:**

- Filters are evaluated in declaration order, against each (scenario, artifact) pair independently.
- Default state for every artifact is `visible`.
- Later filters override earlier ones for the same artifact.
- `when` and `until` are AND-style gates on the filter — if either condition fails, the filter is skipped entirely. When both are set, both must hold for the filter to apply.
- `when = "exit_on_zero"` reads the scenario's `exit_code` from the metadata regardless of whether `metadata` is currently hidden by an earlier filter. Filter conditions always have access to the underlying data; only the *exposure* to students is affected by `effect`.
- `score` and `expected` selectors (from v1/v2) are dropped: scoring lives in the formula, and there is no expected-output artifact in v3.

A stage without a `visibility {}` block has all artifacts visible.

**Note on selector stability.** The `"metadata"` selector is a named group whose members are fixed to the v3 `exec_result` fields listed above. The plugin/framework follow-up RFD (which adds richer per-stage output channels) will introduce **new selector values** rather than expanding the membership of `"metadata"`. This keeps `"metadata"` as a stable bag of "what every exec produces" for visibility rules that survive plugin adoption.

### Locals

```hcl
locals {
  compiler        = "g++"
  cflags          = ["-std=c++17", "-O2", "-Wall"]
  scenario_marks  = { test1 = 3, test2 = 5, test3 = 12 }
  passing_marks   = sum([for k, v in local.scenario_marks : v]) / 2
}
```

- A single optional `locals {}` block, declared at the top level of the config.
- Each entry is `<name> = <expression>`. Names must be valid HCL identifiers.
- Values are arbitrary HCL expressions: literals, lists, maps, function calls, references to `document.*`, references to earlier-declared locals.
- **Declaration order matters.** A local can reference earlier locals in the same block, but not later ones. Forward references are validate-phase errors. (Cycles are therefore structurally impossible.) This diverges from Terraform, where `locals` are resolved topologically across the whole block — v3 picks declaration order to keep the parser simpler and to surface forward-reference typos as errors rather than silently working.
- Locals are referenced as `local.<name>` (singular) anywhere in the config — pipeline blocks, scenario attributes, dynamic block `for_each`, etc.

The pipeline file's locals and the formula file's locals are independent namespaces.

### Document block

```hcl
document "examination" {
  id = 1
}
```

- The label is the document type. Only `"examination"` is defined in v3.
- `id` (required, integer) references the row in the corresponding domain table.
- The block is optional. Configs that don't need examination data simply omit it.
- At most one block per type per file. Two `document "examination" {}` blocks are a parse error.
- **Resolved at the parse phase** — the runtime fetches the document once when grading begins and injects it as a static HCL variable. Subsequent changes to the document do not affect already-parsed runs.

When declared, `document.examination` is in scope throughout the file and exposes a contract that **differs slightly between pipeline and formula** — the formula additionally sees per-question `marks`. Both scopes see the rest of the marking scheme.

**In the pipeline** (`document.examination`):

```hcl
{
  id        = 1
  questions = {
    "q1" = {
      id      = "q1"
      type    = "coding"
      # Coding questions carry no auto-grading rubric here — the
      # instructor's authored pipeline + formula component IS the rubric.
    }
    "q2" = {
      id      = "q2"
      type    = "mc"
      marking = {
        # Modality-specific rubric data (defined by the marking-scheme
        # schema in the integration RFD). Per-modality fields exposed to
        # the pipeline include the expected-answer file path the test
        # stage diffs against, and any per-question matching rules.
        expected_file = "<runtime-chosen path>"
      }
    }
    "q4" = {
      id      = "q4"
      type    = "sa"
      marking = {
        expected_file = "<runtime-chosen path>"
        diff_flags    = ["--ignore-case"]
      }
    }
    ...
  }
}
```

Committed fields (must be present, types stable):
- `id` (int)
- `questions` (map keyed by question id)
- Each question:
  - `id` (string)
  - `type` (string — values from the answer-modality registry: `"mc"`, `"tf"`, `"sa"`, `"essay"`, `"coding"`)
  - `marking` (object, per-modality shape) — present for any modality whose marking scheme carries data the pipeline needs to run tests; absent for `"coding"` (the instructor-authored fragment is the rubric) and `"essay"` (not auto-graded). The exact per-modality shape is defined by the marking-scheme schema in the integration RFD; the language RFD commits only to "this field is exposed when the modality has rubric data."

**In the formula** (`document.examination`):

```hcl
{
  id        = 1
  questions = {
    "q1" = { id = "q1", type = "coding", marks = 30 }
    "q2" = { id = "q2", type = "mc",     marks = 5,  marking = { ... } }
    ...
  }
}
```

Same as the pipeline view, plus:
- `marks` (number) on each question

**Why the split.** "The pipeline is score-blind" (per [Proposal](#proposal) decision 1) means the pipeline doesn't compute scores, doesn't know mark weights, and doesn't reference `formula.*` — *not* that the pipeline can't see the rubric. The pipeline needs marking data to actually run tests (knowing which choice is correct for MC, what diff flags to use for SA, what file holds the expected answer). The contract carve-out is exactly `marks`: that field is what would let the pipeline make scoring decisions. Everything else the marking scheme carries — expected answers, match rules, file paths — is available to both scopes. The parser enforces the carve-out at the namespace level; nothing else relies on convention.

**Domain-extensible fields** (the examination service may add without bumping this RFD): `title`, `description`, `parts`, etc. Pipeline/formula authors use them at their own risk; existence is not guaranteed by this RFD.

**Resolution.** The runtime resolves the examination document at the parse phase by joining the `examination.question`, `examination.answer_modality_meta`, and the active marking-scheme version pointed to by `marking_scheme_meta.active_version_id`. The flat `questions` map exposed to HCL is therefore a synthetic view assembled from multiple sources, not a 1:1 reflection of any single table. This resolution involves a cross-extension fetch (typically NATS), not a filesystem access — the "no `file()` function" restriction is about preventing arbitrary disk reads from HCL expressions, not about avoiding all external data resolution. The `marks` field on each question is sourced from the marking-scheme blob and is filtered out of the pipeline's view of the synthetic record before injection; everything else flows through to both scopes.

**Cross-file ID match.** The pipeline and formula configs are loaded together at the parse phase. The four declaration cases:

- **Both declare with matching `id`** — OK. Both files see the same resolved document.
- **Both declare with mismatched `id`** — parse-phase error. Rejected before grading starts.
- **Only one declares** — OK. The declaring file sees the document; the other has no `document.*` in scope (any reference would be a parse-phase error from the other file).
- **Neither declares** — OK. The activity is not exam-bound; neither file has `document.*` in scope.

### HCL functions

The supported function set is small and side-effect-free:

| Function | Signature | Purpose |
|----------|-----------|---------|
| `range(end)` / `range(start, end)` / `range(start, end, step)` | → `list(number)` | Python-style numeric range. |
| `setproduct(a, b, ...)` | → `list(tuple(...))` | Cartesian product over 2+ iterables. |
| `replace(str, substr, repl)` | → `string` | Literal replace; or regex if `substr` is `/pattern/`. |
| `try(expr, fallback, ...)` | → any | Returns the first argument that evaluates without error; the last argument is the final fallback. Catches HCL evaluation errors (missing keys, type mismatches, division-by-zero). Does **not** catch `null` values — `null` is a valid value in HCL comparisons, not an error. |
| `concat(list, list, ...)` | → `list` | List concatenation. |
| `merge(map, map, ...)` | → `map` | Map merge (later keys win). |
| `length(coll)` | → `number` | Element count of a list, map, set, or string. |
| `sum(list)` | → `number` | Sum of a list of numbers. Empty list yields 0. |
| `alltrue(list)` | → `bool` | True iff every element is `true`. Empty list yields `true`. Null elements are treated as `false`. |
| `anytrue(list)` | → `bool` | True iff at least one element is `true`. Empty list yields `false`. Null elements are treated as `false`. |
| `succeeded(result)` | → `bool` | True iff the given `exec_result` represents a successful execution (`exit_code == 0 && !timed_out && !skipped && error == null`). **Null-permissive**: returns `false` if the argument is null or a missing field path (so `succeeded(s.test)` works even when `s.test` is absent). |
| `failed(result)` | → `bool` | Symmetric: true iff the execution ran but exited non-zero, timed out, or errored. Skipped scenarios yield `false`. Null/missing argument yields `false`. |

All functions are pure: no filesystem access, no network, no external state. Functions that read from disk (e.g., `file()`, `fileset()`) or compile regex patterns (`regex()`) are deliberately *not* included — they couple parse-time to runtime state and undermine the parse-time-frozen guarantee.

The `succeeded`/`failed` pair is the formula's canonical predicate for "did this exec block complete cleanly?" — neutral language since the same predicate is meaningful for a `compile` exec (compilation succeeded), an `execute` exec (binary ran cleanly), or a `test` exec (e.g., diff exited zero, meaning outputs matched). The author interprets the meaning per-stage; the predicate is uniform.

Typical formula patterns without `try()`:

```hcl
# Count scenarios that passed the test stage of pipeline "main"
score = length([for _, s in pipeline.main.scenarios : 1 if succeeded(s.test)]) * 10

# Per-question marks from the exam, awarded only on success — over the "mc" pipeline
score = sum([for code, s in pipeline.mc.scenarios :
             document.examination.questions[code].marks
             if succeeded(s.test)])

# All-or-nothing for a question with multiple test cases — pipeline name has a dash
score = alltrue([for _, s in pipeline["programming-q1"].scenarios : succeeded(s.test)]) ? 30 : 0
```

## Result emission contract

Each scenario execution produces one `exec_result` record. The schema below is the contract between the pipeline runtime (which produces records) and the formula (which consumes them via the [reshape](#reshape-for-formula-consumption)). Concrete storage shape — whether records live in a JSONB column, a separate row table, an object-store file, etc. — is the runtime RFD's concern; this section commits only to fields and types.

A pipeline run's emission is an array of these records, one per (stage, scenario) pair that ran (or was gated out):

```json
[
  {
    "stage": "compile",
    "scenario_code": "default",
    "result": {
      "command": "gcc",
      "args": ["-o", "q1.out", "q1.c"],
      "exit_code": 0,
      "timed_out": false,
      "skipped": false,
      "error": null,
      "started_at": "2026-05-18T10:23:45.001Z",
      "ended_at":   "2026-05-18T10:23:45.412Z",
      "duration_ms": 411,
      "stdin_uri":  null,
      "stdout_uri": "s3://<bucket>/<prefix>/compile/default/stdout.txt",
      "stderr_uri": "s3://<bucket>/<prefix>/compile/default/stderr.txt"
    }
  },
  {
    "stage": "execute",
    "scenario_code": "test1",
    "result": {
      "command": "./q1.out",
      "args": ["20"],
      "exit_code": 0,
      "timed_out": false,
      "skipped": false,
      "error": null,
      "started_at": "...",
      "ended_at":   "...",
      "duration_ms": 142,
      "stdin_uri":  null,
      "stdout_uri": "s3://<bucket>/<prefix>/execute/test1/stdout.txt",
      "stderr_uri": "s3://<bucket>/<prefix>/execute/test1/stderr.txt"
    }
  },
  ...
]
```

### Field definitions

| Field | Type | Meaning |
|-------|------|---------|
| `command` | string | Resolved command name (after locals, scenario overrides, dynamic expansion). |
| `args` | list(string) | Resolved argument list. |
| `exit_code` | int \| null | Process exit code. `null` only if the scenario was `skipped`. |
| `timed_out` | bool | True if the runtime killed the process for exceeding `timeout`. |
| `skipped` | bool | True if the scenario was gated out by upstream stage failure. When true, `exit_code` is null and all `*_uri` fields are null. |
| `error` | string \| null | Human-readable explanation for infra-level failures (process spawn error, object-storage upload failure, etc.). Null otherwise. |
| `started_at` / `ended_at` | RFC 3339 timestamp | UTC. Null when `skipped`. |
| `duration_ms` | int | Wall-clock execution time. 0 when `skipped`. |
| `stdin_uri` | string \| null | Object-storage URI of the actual stdin passed to the process. Always populated when stdin was provided (whether via `stdin_content` inline literal or `stdin_path` file reference — inline content is materialized by the runtime to an object-storage blob and its URI is what appears here). Null only when no stdin was provided or the scenario was skipped. |
| `stdout_uri` | string \| null | Object-storage URI of captured stdout. Always present unless skipped (zero-byte object if process produced no output). |
| `stderr_uri` | string \| null | Symmetric to `stdout_uri`. |

URIs are opaque to the formula — it never parses them. The runtime RFD picks the bucket/path scheme; v3 commits only to "these are dereferenceable URIs to the actual stdio bytes."

### Invariants

- **All stdio is captured.** Empty output produces a zero-byte object with a valid URI. `stdout_uri = null` only when `skipped = true`.
- **Field set is fixed.** No user-defined fields, no plugin-emitted custom keys. Plugin/framework blocks (deferred) will introduce a separate structured-output channel without changing this contract.
- **`command`/`args` are resolved values**, not templates. Anything the runtime actually invoked.
- **Per-scenario parameters are not stored.** The pipeline's scenario block may carry attributes (`args`, `timeout`, etc.); these drive execution and are captured in `command`/`args`/etc. — not as a separate metadata dict. Scoring-relevant per-scenario metadata belongs in the formula, not the pipeline.

### The `pipeline` namespace

Formulas access pipeline-run data through a reserved top-level namespace `pipeline`. The namespace is grounded by `pipeline "<name>" {}` declaration blocks at the top level of the formula file (see [Pipeline declaration block](#pipeline-declaration-block)); for each declared name, the runtime injects an entry `pipeline.<name>` (or `pipeline["<name>"]` for non-identifier names) whose `scenarios` attribute is a scenario-keyed map.

```hcl
pipeline = {
  "main" = {
    scenarios = {
      "default" = {
        "compile" = { command, args, exit_code, ..., stdin_uri, stdout_uri, stderr_uri }
      }
      "test1" = {
        "execute" = { ... },
        "test"    = { ... }
      }
      "test2" = { "execute" = { ... }, "test" = { ... } }
      "test3" = { "execute" = { ... }, "test" = { ... } }
    }
  }
  "programming-q2" = {
    scenarios = { ... }
  }
}
```

The namespace is **reserved** (instructors can't redefine `pipeline` via `locals`) and **runtime-injected** (resolved once the pipeline runs complete, before formula evaluation begins). It sits alongside the other reserved namespaces in formula scope, each grounded in its own block declaration: `local.<name>` from `locals {}` (parse-phase-resolved), `document.<type>` from `document "<type>" {}` (parse-phase-resolved), `pipeline.<name>` from `pipeline "<name>" {}` (runtime-resolved).

**Where `pipeline.<name>` is in scope.** Only inside expressions that evaluate against runtime data:

- `component.score`
- `scoring.total`

`pipeline.<name>` is **not** in scope in expressions that resolve at parse phase: `locals { ... }`, `component.max_score`, `dynamic` block `for_each`, etc. Referencing it from those contexts is a validate-phase error — independent of whether the pipeline is declared.

<a id="pipelinenamescenarios-schema"></a>
#### `pipeline.<name>.scenarios` schema

This is the formula's contract with the pipeline. The runtime generates each entry from the corresponding `pipeline_run.results` JSONB and exposes it as an HCL value to runtime-evaluated expressions.

| Type | Description |
|------|-------------|
| `pipeline.<name>` | Type `object` with at minimum a `scenarios` attribute. Future v3 versions may add metadata fields (e.g., `pipeline.<name>.run_id`, `pipeline.<name>.started_at`); the v3 surface commits only to `scenarios`. |
| `pipeline.<name>.scenarios` | Type `map(string, object)`. Outer map keyed by scenario codes; values are nested per-stage maps. |
| `pipeline.<name>.scenarios[<code>]` | Type `map(string, object)`. Keys are stage names; values are the **exec_result fields** (`command`, `args`, `exit_code`, `timed_out`, `skipped`, `error`, `started_at`, `ended_at`, `duration_ms`, `stdin_uri`, `stdout_uri`, `stderr_uri`). |
| `pipeline.<name>.scenarios[<code>][<stage>]` | The flattened `result` object from the `exec_result` JSONB entry. Field types match the [Field definitions](#field-definitions) table verbatim. |

**Missing-key semantics.** `pipeline.<name>.scenarios[<code>]` is absent if no stage of that pipeline produced a scenario with that code. `pipeline.<name>.scenarios[<code>][<stage>]` is absent if that scenario was not declared in that stage (the asymmetric case described below). Accessing an absent key in HCL is a parse-time evaluation error, caught by `try()` — or by the null-permissive `succeeded()` / `failed()` predicates which return `false` on absent arguments.

**Heterogeneous keys.** Stages with different scenario sets produce heterogeneous outer keys. In the example above, `"default"` only has `"compile"` (because `compile` has no explicit scenarios, getting the implicit `"default"`), while `"test1"`/`"test2"`/`"test3"` have `"execute"` and `"test"` but not `"compile"`. **A formula iterating `for code, sc in pipeline.main.scenarios` will visit the `"default"` key too** — the canonical pattern uses `succeeded(sc.<stage>)` (null-permissive) so the iteration silently skips scenarios that lack the stage the formula cares about.

**Two safe iteration patterns.** Use whichever fits the pipeline shape:

- **Iterate `pipeline.<name>.scenarios` directly** when every scenario in the pipeline has the stage you're checking. This is the natural shape for batched pipelines (e.g., `pipeline.mc.scenarios` whose single `test` stage produces one scenario per question — every key is a question id with a `test` entry).
- **Iterate an explicit code list** (`for code in local.test_codes : ... pipeline.<name>.scenarios[code].<stage>...`) when only a subset of the pipeline's scenarios are relevant — e.g., a coding pipeline where `compile` adds a `"default"` key the scoring should ignore. The explicit list filters out unwanted keys without `try()` boilerplate.

**Empty pipelines.** If a pipeline produced zero results (e.g., the runtime failed to start the worker container at all), `pipeline.<name>.scenarios` is an empty map (`{}`). Expressions like `length(pipeline.<name>.scenarios) == 0` evaluate as expected; the formula author is expected to defend against this case with `try()` or explicit conditionals.

**Runtime-error pipelines.** A pipeline whose worker crashed mid-execution (some scenarios completed, others didn't get a result emitted) produces a `pipeline.<name>.scenarios` containing only the scenarios that *did* complete. The formula's evaluation proceeds against the partial map; defensive `try()` wrapping (or null-permissive `succeeded()` / `failed()`) ensures missing scenarios produce predictable fallback values rather than uncaught evaluation errors. How the runtime distinguishes "partial because crash" from "partial because skipped" — and whether that distinction is surfaced to the formula beyond the per-scenario `skipped` flag — is the runtime RFD's call.

**Cross-pipeline composition.** Because `pipeline.<name>` is a top-level reserved namespace (not scoped per component), a single `component.score` expression may reference multiple pipelines — for instance, a bonus component that awards extra marks only when *both* coding-question pipelines pass all tests. Components remain independent of *each other* (one component's score cannot read another's), but they are not artificially scoped to a single source pipeline.

## Formula language

### Top-level structure

A formula config is one HCL file containing:

- **`version = 3`** — required.
- **`locals { ... }`** — optional, at most one. Same semantics as pipeline locals.
- **`document "<type>" { id = ... }`** — optional. Same semantics as pipeline document.
- **`pipeline "<name>" { ... }`** — zero or more (static, dynamic, or mixed). Declares that this formula consumes the named pipeline from the paired pipeline config. The block introduces `pipeline.<name>` into the runtime-evaluated expression scope. See [Pipeline declaration block](#pipeline-declaration-block).
- **`component "<name>" { ... }`** — one or more (static, dynamic, or mixed).
- **`scoring { ... }`** — required, exactly one.

The formula and pipeline files declare `locals` and `document` independently — they are separate HCL documents stored in separate database rows.

Three reserved namespaces are available inside the file's expressions, each with distinct resolution semantics, and each grounded in a block declaration:

| Namespace | Declared via | When resolved | Available in |
|---|---|---|---|
| `local.<name>` | `locals { foo = ... }` block | Parse phase | Everywhere |
| `document.<type>` | `document "<type>" { id = ... }` block; fetched from the examination service | Parse phase | Everywhere |
| `pipeline.<name>` | `pipeline "<name>" { ... }` block; populated by the runtime from the paired pipeline config | Runtime (after pipeline runs complete) | Only inside `component.score` and `scoring.total` |

A `pipeline.<name>` reference is a validate-phase error if no matching `pipeline "<name>" {}` declaration is present in the same formula file. References from parse-phase contexts (`max_score`, `dynamic` block `for_each`, etc.) are validate-phase errors regardless of declaration. See [Pipeline declaration block](#pipeline-declaration-block) and [The `pipeline` namespace](#the-pipeline-namespace).

### Pipeline declaration block

```hcl
pipeline "main" {}
pipeline "programming-q1" {}
pipeline "mc" {}
```

Each `pipeline "<name>" {}` block declares that the formula consumes the named pipeline from the paired pipeline config. The block label is the pipeline name (matching the `pipeline "<name>" { ... }` label in the pipeline file); the block body is empty in v3.

**Why declare.** Declaration grounds the `pipeline.<name>` reserved namespace, parallel to how `locals { ... }` grounds `local.<name>` and `document "<type>" {}` grounds `document.<type>`. Without a declaration, `pipeline.<name>` references are validate-phase errors — a local check that the editor can run as the author types, without needing to read the paired pipeline config.

**Constraints:**

- The block label must be a valid scenario-code pattern (`[a-zA-Z0-9_-]+`) — same constraint pipeline labels carry in the pipeline file.
- Duplicate `pipeline` labels in one formula are a validate-phase error.
- The v3 block body is empty; setting attributes is a validate-phase error. (Future RFDs may introduce attributes — e.g., `required = true`, an alias, or a result-filter projection — without breaking the v3 contract.)
- A declared but unreferenced pipeline raises a validate-phase warning (typo guard); the formula still validates.
- An undeclared `pipeline.<name>` reference in `component.score` or `scoring.total` is a validate-phase error.
- Parse-phase: the declared pipeline name must match a `pipeline "<name>" { ... }` block in the paired pipeline config. Mismatched declarations fail the parse phase before grading dispatches.

**Dynamic declarations.** Formulas whose set of consumed pipelines depends on the examination document (e.g., one pipeline per coding question) use a `dynamic "pipeline"` block at the top level:

```hcl
dynamic "pipeline" {
  for_each = [for q in document.examination.questions : q if q.type == "coding"]
  labels   = ["programming-${each.value.id}"]
  content {}
}
```

The block expands at the parse phase, after `document` resolution, into one `pipeline "..." {}` declaration per iteration. This matches the existing `dynamic "component"` and `dynamic "scenario"` patterns.

### Component block

```hcl
component "correctness" {
  max_score = 70
  weight    = 0.7
  score     = sum([for code, sc in pipeline.main.scenarios :
                   10 if succeeded(sc.test)])
}
```

**Required attributes:**
- `max_score` — number, **must be positive**. Both the UI's "out of X" denominator and a hard cap on `score`.
- `score` — HCL expression yielding a number. Has `pipeline.<name>`, `document.*`, `local.*`, and all supported functions in scope.

**Optional attributes:**
- `weight` — number, **must be positive**, default 1. Free-form metadata accessible in `scoring.total` as `<component_name>.weight`. UI may surface it in rubric displays.
- `min_score` — number, default 0. Floor on the resolved `score`. Set to a negative number to allow a deduction-style component (e.g., a "style penalty" component whose `score` expression yields negative values for accumulated issues).

**No `from` attribute.** Components do not declare a source pipeline. Pipeline dependencies are declared at the *file* level via top-level `pipeline "<name>" {}` blocks (see [Pipeline declaration block](#pipeline-declaration-block)); a component's `score` expression then references the declared namespaces directly. This is symmetric with `document.examination.questions[...]` references — the `document "examination" {}` declaration grounds the namespace, and components reference it without re-declaring.

**Scenario codes can collide across pipelines without conflict.** Because the namespace is `pipeline.<name>.scenarios[<code>]`, two pipelines can each have a scenario `"test1"` — `pipeline.q1.scenarios["test1"]` and `pipeline.q2.scenarios["test1"]` are distinct values.

**Cross-pipeline composition is allowed.** A single component's `score` expression may reference multiple pipelines:

```hcl
# Bonus component awarded only if both coding-question pipelines pass all tests
component "coding_bonus" {
  max_score = 10
  score     = (
    alltrue([for _, s in pipeline["programming-q1"].scenarios : succeeded(s.test)]) &&
    alltrue([for _, s in pipeline["programming-q2"].scenarios : succeeded(s.test)])
  ) ? 10 : 0
}
```

**Component cross-references.** Components are **not** in scope inside other components' `score` expressions — each component evaluates independently against `pipeline.*` data. Cross-component arithmetic (e.g., "this component depends on whether the style component passed") must happen in `scoring.total`, where every component's score is in scope by name. This keeps component evaluation order irrelevant and makes the dependency surface explicit.

**Clamping:** the resolved `score` is clamped to `[min_score, max_score]` (default `[0, max_score]`). Overshooting in either direction (e.g., the expression yields 80 against `max_score = 70`) is recorded in the breakdown as a warning so the instructor can spot expression bugs.

**`max_score` is a cap, not a scale factor.** If the `score` expression yields a value greater than `max_score`, the result is clamped at `max_score` (with a breakdown warning). There is no automatic proportional scaling — authors who want "earn 60% of marks" semantics encode that in the expression directly. This is a deliberate departure from the `weighted_sum` mode in v1/v2 which normalized to a ratio.

### Dynamic components

```hcl
dynamic "component" {
  for_each = [for q in document.examination.questions : q if q.type == "coding"]
  labels   = ["q-${component.value.id}"]
  content {
    max_score = component.value.marks
    score     = sum([for code, sc in pipeline["programming-${component.value.id}"].scenarios :
                     component.value.marks / length(pipeline["programming-${component.value.id}"].scenarios)
                     if succeeded(sc.test)])
  }
}
```

Standard HCL2 dynamic block. Expanded at the parse phase. The generated component names from `labels` must be unique with respect to all other (static and dynamic) component names. The pipeline reference inside the expanded `score` expression — `pipeline["programming-${component.value.id}"]` — interpolates per-iteration; each generated component depends on the pipeline name derived from its iterator value, and parse-phase validation runs against each expanded reference.

### Scoring block

```hcl
scoring {
  total     = correctness.score + style.score                # optional
  max_score = 100                                             # required
  min_score = 0                                               # optional, default 0
}
```

**Attributes:**
- `total` — optional HCL expression. Default = sum of all component scores. The expression has every component in scope by name (as an object with `.score`, `.max_score`, `.weight`), plus a `component` map of type `map(string, object)` for programmatic iteration: `sum([for name, c in component : c.score * c.weight])`. The `component` map always contains every declared component — if any component's evaluation failed, the formula has already aborted before `scoring.total` runs (see [Evaluation failures](#evaluation-failures-are-hard-failures) below).
- `max_score` — required, number, **must be positive**. UI denominator and hard cap on `total`.
- `min_score` — optional, default 0. Floor on `total` (set to a negative number to allow negative final scores).

<a id="evaluation-failures-are-hard-failures"></a>
**Evaluation failures are hard failures.** If any component's `score` expression fails to produce a finite number — type error, division by zero producing `NaN`/`Infinity`, missing-key access not wrapped in `try()`, runtime data corruption — the formula evaluation aborts and the run is marked **ungraded** with a structured diagnostic. There is no "silently treat as 0" mode. Authors are expected to write defensive expressions using `try(<access>, <numeric fallback>)` for any data access that might fail; the design intent is that uncaught failures should surface as bugs to be fixed, not absorbed into student grades.

**Clamping order.** The resolved `total` is first floored at `min_score`, then capped at `max_score`. (Equivalently: `clamped = min(max_score, max(min_score, total))`.) Order matters when `min_score > max_score` (a config bug that the parse phase rejects, but the formal order is committed here to remove ambiguity).

### Component eval examples

**Assignment style (one pipeline, multiple aspects):**

```hcl
version = 3

locals {
  scenario_marks = { test1 = 3, test2 = 5, test3 = 12 }
}

pipeline "main" {}

component "correctness" {
  max_score = sum([for k, v in local.scenario_marks : v])
  score     = sum([for code, sc in pipeline.main.scenarios :
                   local.scenario_marks[code]
                   if succeeded(sc.test)])
}

component "style" {
  max_score = 20
  weight    = 0.3
  score     = succeeded(pipeline.main.scenarios["default"].lint) ? 20 : 0
}

scoring {
  total     = correctness.score + style.score
  max_score = 100
}
```

**Examination style (many pipelines, one per question):**

```hcl
version = 3

document "examination" { id = 1 }

# Declare all consumed pipelines: one per coding question (dynamic) plus
# the batched mc pipeline (static). Declarations expand at parse phase
# after document resolution.
dynamic "pipeline" {
  for_each = [for q in document.examination.questions : q if q.type == "coding"]
  labels   = ["programming-${each.value.id}"]
  content {}
}

pipeline "mc" {}

# One component per coding question
dynamic "component" {
  for_each = [for q in document.examination.questions : q if q.type == "coding"]
  labels   = ["q-${component.value.id}"]
  content {
    max_score = component.value.marks
    score     = sum([for code, sc in pipeline["programming-${component.value.id}"].scenarios :
                     component.value.marks / length(pipeline["programming-${component.value.id}"].scenarios)
                     if succeeded(sc.test)])
  }
}

# One component covering all MC questions in the batched mc pipeline
component "mc_batch" {
  max_score = sum([for q in document.examination.questions : q.marks if q.type == "mc"])
  score     = sum([for code, sc in pipeline.mc.scenarios :
                   document.examination.questions[code].marks
                   if succeeded(sc.test)])
}

scoring {
  max_score = sum([for q in document.examination.questions : q.marks])
}
```

## Validation

Validation runs in two phases, modeled loosely on `terraform validate` vs `terraform plan`:

- **Validate phase** — single-file, schema-only. No external data fetches; no cross-file references resolved. This is what the apps/console HCL editor performs as the author types, and what a pre-publish lint step performs before storing the config. A config that passes `validate` is structurally well-formed but may still fail at runtime if it references things that turn out not to exist.
- **Parse phase** — runs at the start of the grading workflow. Loads the paired pipeline + formula configs together, fetches the referenced `document` blocks from the examination service, and resolves all cross-references. Errors here fail the run before any worker is dispatched. The parse phase also produces the final expanded structure (dynamic blocks resolved against real document data) used for execution.

The split matters because some errors are only knowable with external data (does a referenced examination question exist? does the marking scheme actually have marks for `q5`?), and we want the editor to catch what it can without round-tripping to the examination service for every keystroke.

### Validate phase (schema-only)

Caught with HCL diagnostics including source line/column. Single-file checks, no external dependencies:

- `version` attribute missing, not an integer, or not equal to 3.
- Duplicate `pipeline` labels in a config (pipeline file: duplicate top-level `pipeline "name" { ... }` blocks; formula file: duplicate top-level `pipeline "name" {}` declaration blocks).
- Duplicate `component` labels in a formula.
- Duplicate `stage` labels within a pipeline.
- Duplicate `scenario` codes within a stage.
- A scenario explicitly named `"default"`.
- `depends_on` referencing a non-existent stage in the same pipeline, or forming a cycle.
- `command` attribute set on a scenario block.
- `command` missing or empty at exec level.
- `stdin_content` and `stdin_path` both set at the same level (exec or scenario).
- `workdir` containing a `..` segment, absolute path (leading `/`), or empty string.
- `timeout` value not parseable by Go's `time.ParseDuration`.
- Two `document` blocks of the same type.
- Two `locals` blocks.
- Forward reference within a `locals` block.
- Visibility filter with `effect` other than `"hide"`/`"none"`, `selector` containing an undefined value, `when`/`until` containing an undefined condition.
- `total` expression in scoring referencing an undefined component name.
- Required attribute missing on `component` (`max_score`, `score`) or `scoring` (`max_score`).
- A `pipeline.<name>` or `pipeline["<name>"]` reference in `component.score` or `scoring.total` without a matching `pipeline "<name>" {}` declaration block in the same formula. (Local, single-file check.)
- A `pipeline.<name>` or `pipeline["<name>"]` reference appearing inside a parse-phase context (`locals { ... }`, `component.max_score`, `dynamic` block `for_each`, etc.) where only parse-resolved values are available — regardless of whether the pipeline is declared.
- A `pipeline "<name>" {}` declaration block with a non-empty body in v3 (no attributes are defined yet; reserved for future RFDs).
- A `pipeline "<name>" {}` declaration label not matching `[a-zA-Z0-9_-]+`.
- A scenario code (static label or dynamic `labels` result) not matching `[a-zA-Z0-9_-]+`.
- A `dynamic` block missing both `for_each` and `content`.
- Function calls to functions outside the supported set.
- `weight` set to a non-positive number (`<= 0`).
- `max_score` set to `0` or a negative number on either `component` or `scoring`.
- A pipeline block containing no `stage` block at the static-syntax level.
- An empty `dynamic` block (no `for_each`, no `content`).

A `dynamic` block with `for_each = []` is permitted at validate time (it expands to zero blocks at parse phase, which is treated as valid — a stage with no scenarios after expansion still gets the implicit `"default"` scenario).

#### Validate-phase warnings (non-fatal)

These produce parser warnings rather than errors. The config still validates, but the author is alerted:

- Scenario codes that appear in one stage of a pipeline but not in symmetric form across all "downstream" stages that consume them. Catches `test1` vs `Test1` typos that would otherwise silently produce `score = 0`.
- `args` re-declared at scenario level when exec level also sets `args` without using `concat(local.base, ...)` — suggests the idiomatic shared-prefix pattern.
- `pipeline "<name>" {}` declared in a formula but no reference to `pipeline.<name>` (or `pipeline["<name>"]`) appears in any score or scoring expression. The declaration validates but the warning flags likely unused-import-style typos before parse phase.

### Parse phase (cross-file + external resolution)

Caught at grading workflow start, before any dispatch. Failures here fail the run with a structured error that surfaces to the instructor:

- A `pipeline "<name>" {}` declaration block in the formula whose label has no matching `pipeline "<name>" { ... }` block in the paired pipeline config. (The validate-phase check ensures references match declarations within the formula; this parse-phase check ensures declarations match the pipeline file across the pair. Dynamic `pipeline` declarations are validated post-expansion against the resolved examination document.)
- `document "examination" { id = X }` declared in both pipeline and formula configs with different `id` values.
- A `document` block reference (`document.examination.questions["q1"]`) to a question id that does not exist in the resolved examination.
- A `document` block reference to a field not in the committed contract for that document type — most commonly `document.examination.questions[<id>].marks` from a *pipeline* (marks is the one field carved out of pipeline scope; every other marking field is available to both).
- Dynamic expansion produces zero stages or zero components after resolving `for_each` (the pipeline / formula would have nothing to execute or score).
- A `pipeline_run.results` from a prior run reshaped into `pipeline.<name>.scenarios` whose shape doesn't match the contract (defensive — should never happen but flagged for observability).

### Runtime evaluation errors (during formula evaluation)

These are not "validation" — they fire while computing scores from a fully-parsed config against actual run data. All of them are **hard failures**: the formula evaluation aborts and the run is marked ungraded with a structured diagnostic. There is no graceful-degradation mode.

- A component's `score` expression raises an HCL evaluation error (divide-by-zero, type mismatch, out-of-range index, etc.).
- A component's `score` expression evaluates to a non-numeric value, `NaN`, or `±Infinity`.
- `scoring.total` expression raises an evaluation error or produces a non-finite result.

The rationale for hard-failing: silently substituting 0 for a broken score expression means students lose points to grader bugs that no one notices. Forcing the run into an ungraded state surfaces the problem for staff to fix. Authors who anticipate specific failure modes (a scenario being skipped, a pipeline never running) handle them explicitly inside the expression via `try(<access>, <numeric fallback>)`.

## Persistence

v3 commits to two things about where its inputs live; everything else about persistence (result storage shape, table drops, column additions, FK shape changes, code removal) is the runtime RFD's concern.

- **Pipeline HCL source persists as bytes** in the existing `pipeline.config` row. Parsed on read; the parsed form may be cached but is not authoritative.
- **Formula HCL source persists as bytes** in the existing `evaluation.formula` row, analogously. The previous `components` and `scoring` JSONB columns are replaced by an HCL source column; the exact column-shape change is the runtime RFD's responsibility.

The runtime RFD additionally owns: how `exec_result` records get from worker to database, what tables hold them, what existing tables (`pipeline.result`, `evaluation.score.items`, etc.) get retired by the new flow, how multiple pipeline runs per submission get joined for formula evaluation, and what columns get added or reshaped. v3 commits only to the data contracts described in [Result emission contract](#result-emission-contract) and the [`pipeline.<name>.scenarios` schema](#pipelinenamescenarios-schema); the runtime RFD picks the storage shape that serves them.

## Abandoned ideas

A few alternatives surfaced during design that we chose not to pursue. Recording them so the same paths aren't re-walked.

### Keep `source` and `assets` blocks in v3

Tempting for continuity with v1/v2, but both blocks exist purely to serve patterns v3 removes. `source` declared git repos for toolkit task templates; with toolkit deferred and `exec` direct, source has no consumer. `assets` declared external resources for fetch; in v3, config-level assets are implicitly mounted by the runtime at a known workdir path, and examination assets follow from the `document` block. Adding either back later is a one-block addition; carrying them now is dead syntax.

### Keep `mode = "weighted_sum" | "deduction"` as first-class formula scoring modes

v1/v2 had four formula modes (`sum`, `weighted_sum`, `expression`, `deduction`). With native HCL in `scoring.total`, all of these are recoverable as plain expressions:

- `sum` → omit `total`; default is sum of component scores.
- `weighted_sum` → `total = sum([for n, c in component : c.score * c.weight]) / sum([for n, c in component : c.weight]) * max_score`
- `expression` → just write the expression in `total`.
- `deduction` → `total = initial - sum([for n, c in component : c.score])`

Keeping the modes as enums would mean two ways to express the same thing (`mode = "weighted_sum"` vs writing the expression), inviting drift and adding code paths to maintain. The modes are recoverable as patterns; the enum is not worth carrying.

### Expose per-scenario `parameters` map in the result

An earlier draft of the result schema included `scenario.parameters` — the merged parameter map for the scenario, so the formula could read per-scenario metadata. Discarded because:

- Pipeline parameters drive execution (they become `command`/`args`/`timeout`/`env`), which the result already captures.
- The temptation to use `parameters.marks = "5"` for scoring metadata leaks scoring back into the pipeline, violating the core decoupling principle. Removing the field removes the temptation.
- Scoring metadata belongs in the formula: as constants, as `local.<map>`, or from `document.examination.questions[code]`.

### Filesystem-touching HCL functions (`file()`, `fileset()`, `regex()`)

Some HCL-based grading systems provide these to read test fixtures from disk at parse time. Discarded for v3 because they would re-couple HCL parsing to runtime workdir state and break the parse-time-frozen guarantee — a config that uses `fileset("testcases", "*.in")` produces different results depending on which workdir state happens to exist at parse time. The v3 model puts fixture files under the runtime's purview (mounted into the stage workdir for `exec` to read), not under the parser's.

### Single global scenario-code uniqueness

Considered requiring scenario codes to be unique *across all stages and pipelines* in a config. Rejected because the natural form for a coding-question pipeline reuses the same code (`test1`, `test2`, `test3`) across `execute` and `test` stages to represent "the same scenario at different stages." Scoping uniqueness to the stage and allowing repetition within and across pipelines preserves this idiom.

### Inline assertion DSL on `exec`

A common alternative — particularly in unified-exec HCL designs elsewhere — is to support `assert { exit_code = 0 }` on exec blocks and inline `test { stdin = "..." assert { stdout = "..." } }` blocks for scored test cases. v3 explicitly rejects these because they mix execution and testing in one stage. Instead, v3 forces testing into its own stage: a `diff` exec (or any other comparator) whose exit code feeds the formula. This is more verbose for trivial cases but keeps the semantics crisp: the pipeline never expresses a "pass/fail" judgement, only "what ran and what it produced."

### `from = "..."` attribute on `component`

An earlier draft of the formula language gave each `component` block a `from = "<pipeline-name>"` attribute that declared which pipeline the component aggregated, and exposed the bound results via a bare `pipeline_results` variable. Discarded for three reasons:

- The bare `pipeline_results` had no syntactic affordance for "this is runtime-injected" — instructors couldn't tell from the name alone that it wasn't a local they'd forgotten to declare. The other reserved namespaces in v3 (`local.<name>`, `document.<type>`) all use a dotted prefix; `pipeline_results` was the outlier.
- The `from = "..."` attribute duplicated information that the `score` expression already encoded. A reader (or a static analyzer) could derive the dependency by scanning the expression; declaring it separately invited drift.
- Per-component scoping of pipeline data — a property the `from` attribute enabled — turned out not to be load-bearing. It avoided scenario-code collisions across pipelines, but a top-level `pipeline.<name>.scenarios[<code>]` namespace avoids collisions equally well by namespacing under the pipeline name. And it forbade cross-pipeline composition inside a single component (e.g., bonus marks awarded only when *both* coding questions pass), which has legitimate uses.

The top-level `pipeline.<name>` namespace replaces both the attribute and the bare variable. The attribute is gone; the variable is gone; the dependency is implicit in the expression and validated at parse phase.

### `pipeline "<name>" {}` sub-block on `component`

Considered making the source declaration a sub-block (`pipeline "<name>" {}` inside `component`) instead of an attribute, with a `pipeline.<...>` namespace introduced by that block. This was the cleanest path to symmetry with `document "examination" { id = 1 }` → `document.examination.<...>`. Rejected because the block-introduces-namespace pattern, applied to a sub-block of `component`, would still scope `pipeline.<...>` to that component's declared source — preserving the per-component scoping limitation that the top-level namespace approach drops. A top-level reserved namespace (no declaration block at all) is both more symmetric (matches `local.<name>` and `document.<type>`, neither of which are declared inside `component`) and more flexible (cross-pipeline composition is natural).

### Naming variants: `result.scenarios`, `source.scenarios`, etc.

Considered keeping the `from` attribute but renaming the runtime variable to `result.scenarios` or `source.scenarios` (matching a renamed attribute). Rejected because both options keep the `from`/data redundancy and don't match the `<reserved-namespace>.<name>.<...>` shape of `document.<type>.<...>`. `pipeline.<name>.scenarios[<code>]` is parallel to `document.examination.questions["q1"]` — the same dotted "namespace dot name dot member" shape — which is the strongest mental-model anchor v3 has.

### Implicit `pipeline.<name>` namespace without declaration

An earlier draft made `pipeline.<name>` a top-level reserved namespace populated implicitly from the paired pipeline config — no `pipeline "<name>" {}` declaration in the formula was required. Rejected for three reasons:

- **Asymmetry with the other reserved namespaces.** `local.<name>` is grounded by `locals { ... }`; `document.<type>` is grounded by `document "<type>" {}`. Leaving `pipeline.<name>` un-grounded made it the outlier — the same shape complaint that retired the original `pipeline_results` variable, just moved up a level.
- **Validation locality.** Without declarations, checking that a `pipeline.<name>` reference resolves required reading the paired pipeline config — a cross-file step. The validate-phase contract for the editor says single-file, schema-only; declarations let the editor catch typos as the author types, without round-tripping to the pipeline file.
- **No home for future per-pipeline options.** A formula may eventually want to express per-pipeline metadata (e.g., `required = false`, an alias, a result-filter projection). Without declaration blocks there's no obvious place to put those attributes. The block syntax reserves the space even though v3 ships with empty bodies.

The declaration block is empty in v3 and feels like boilerplate for the simple case, but the consistency and validation wins outweigh the one-line cost per consumed pipeline.

## Out of scope

Listed explicitly to mark the boundary for follow-up RFDs:

- **Runtime architecture.** How `exec` blocks are dispatched to workers, what isolation environment runs them, how Temporal (or whatever orchestrator) coordinates the parent grading workflow and per-pipeline child workflows, container lifecycle, scoped credentials, the eventual replacement of Concourse. The next runtime RFD covers this.
- **Toolkit reusability.** A future RFD will define a syntax for declaring reusable HCL macros that expand to `exec` blocks with parameter holes — restoring DRY for common patterns (gcc compile, java compile, pytest invocation) without re-introducing Concourse coupling.
- **Plugin/framework blocks for structured result emission.** A future RFD will define how a stage can emit richer result data than the v3 `exec_result` contract — e.g., a `plugin "junit"` block that parses test framework output into a list of test-level results consumable by the formula. v3 deliberately ships with a minimal fixed result schema; richer emission is additive on top.
- **External variable inputs.** Terraform-style `variable "foo" {}` blocks for `-var foo=...` overrides at runtime. The pipeline/formula are not parameterised externally; they are parsed against a fixed examination snapshot at grading time.
- **Cross-file `import` / `include`.** A pipeline config and a formula config are each one self-contained HCL file. Sharing fragments across configs is not supported in v3.
- **Stdout/stderr size caps and per-stage output limits.** The runtime imposes its own caps; per-stage configurable output limits are a runtime RFD's concern.
- **UI changes for the new HCL editor.** The `apps/console` editor consumes a schema produced by reflecting on the v3 Go structs (`schemagen`); the schema is updated as part of v3 implementation. The visual design of the editor is a separate UI track.

## Amendments

Amendments record changes to the design above after this RFD merged. The
body is left as written, as the design record. Where an amendment and the
body disagree, the amendment is authoritative.

### 2026-09-28: Dependencies gate by scenario code

State: proposed. Discussion:
[#30](https://github.com/zinc-sig/affairs/pull/30). Implemented in core
by [zinc-sig/core#623](https://github.com/zinc-sig/core/pull/623).

Affects [Stage block](#stage-block), [Field
definitions](#field-definitions) (`skipped`), and [Validate-phase
warnings](#validate-phase-warnings-non-fatal).

#### Problem

The body gates whole stages: if any dependency ends `failed`, `error`, or
`skipped`, every scenario of the dependent stage is skipped. One scenario
that fails is enough to fail its stage.

That rule defeats the idiom the body names as the common case,
`compile`, `execute`, `test`. The RFD's own
[`example-pipeline.hcl`](example-pipeline.hcl) shows it. In
`programming-q1`, `execute` runs scenarios `small`, `medium`, and `large`,
and `test` depends on `execute` by the implicit default. The formula in
[`example-formula.hcl`](example-formula.hcl) awards 20, 30, and 50 percent
of the question's marks for those three scenarios. If `large` times out,
`execute` ends `error`, every `test` scenario is skipped, and the
component scores 0, although `small` and `medium` produced correct output.
The formula's per-case weighting never applies in the case it was written
for.

Each workaround available under the body gives up a different guarantee:

- `test` with `depends_on = ["compile"]` compares every scenario, but no
  dependency then orders `test` after `execute`. The body describes
  `depends_on = []` as "useful for stages that should run in parallel with
  the first stage", so a runtime that runs independent stages in parallel
  would let `test` read an output file `execute` has not yet written. The
  runtime runs stages one at a time, which is a property of the
  implementation, and the contract does not promise it.
- Checking `succeeded(sc.execute) && succeeded(sc.test)` per scenario in
  the formula corrects the score only when combined with the workaround
  above, and the results still show the comparison of a failed run as a
  pass.
- One stage pair per scenario (`execute_small`, `test_small`, and so on)
  gates correctly, but stages run one at a time, so the scenarios of a
  stage no longer run in parallel, and N scenarios become 2N stages.

The body already defines the identity the idiom needs. [Scenarios](#scenarios)
states that "the same code across different stages of the same pipeline
refers to the same logical scenario", and the formula namespace is keyed
by that code. Gating is the one part of the contract that ignores it.

#### Decision

Every entry in a stage's `depends_on`, explicit or the implicit previous
stage, is a dependency edge from the dependent stage S to the dependency
stage D. The edge is **matched** when every scenario code of S, after
dynamic expansion, is also a scenario code of D. Otherwise the edge is
**unmatched**.

- An unmatched edge gates the whole stage, as in the body: every scenario
  of S is skipped when D ends `failed`, `error`, or `skipped`.
- A matched edge gates per scenario: scenario X of S is skipped when
  scenario X of D does not satisfy [`succeeded()`](#hcl-functions), so when it exited
  non-zero, timed out, carries an `error`, or was itself skipped. The
  other scenarios of S run.
- A scenario of S is skipped when any of its edges skips it.
- Every edge orders stages as before. Matching changes which scenarios of
  S are skipped, and nothing else.
- Two stages that each have only the implicit `default` scenario form a
  matched edge. Per-scenario and whole-stage gating give the same result
  there.

The edge is classified as a whole, so an accidental overlap of codes
cannot narrow a dependency. Suppose `compile` has scenarios `a` and `b`,
two builds that every test needs, and `run` has scenarios `a`, `b`, and
`c`. Matching code by code would let `run`'s `a` start after `compile`'s
`b` failed. Under the edge rule, `c` has no counterpart in `compile`, the
edge is unmatched, and every `run` scenario waits for the whole `compile`
stage.

| S (codes) | D (codes) | Edge | Effect |
|---|---|---|---|
| `execute` (`small`, `medium`, `large`) | `compile` (`default`) | Unmatched | A failed `compile` skips every `execute` scenario. |
| `test` (`small`, `medium`, `large`) | `execute` (`small`, `medium`, `large`) | Matched | A timed-out `execute.large` skips `test.large`. `test.small` and `test.medium` run. |
| `run` (`run_case_1`) | `compile` (`compile_a`, `compile_b`) | Unmatched | `run_case_1` runs when both `compile` scenarios succeed. |
| `run` (`a`, `b`, `c`) | `compile` (`a`, `b`) | Unmatched, with a warning | Every `run` scenario waits for the whole `compile` stage. |
| `report` (`default`) | `test` (`small`, `medium`, `large`) | Unmatched | Any failed `test` scenario skips `report`, as in the body. |

With this rule, `example-pipeline.hcl` grades as its formula intends
without changes: a timed-out `large` costs the 50 percent weighted on
`large`, and `small` and `medium` keep theirs.

#### Stage state

The body's stage state table covers stages whose scenarios all ran or
were all skipped. A matched edge can skip some scenarios of a stage while
the others run. Such a stage is `error` if a scenario that ran is `error`,
and `failed` otherwise. A scenario skipped by a matched edge is a scenario
that did not pass, so its stage did not succeed, and stages that depend on
it through an unmatched edge are skipped as the body describes. `skipped`
stays exclusive: a stage is `skipped` when every one of its scenarios was
skipped.

#### Result emission

`skipped: true` can appear on some scenarios of a stage. The field
definition reads "True if the scenario was gated out by a dependency: the
whole dependency stage through an unmatched edge, or the same-coded
scenario through a matched edge." The other fields of a skipped scenario
keep the values the body gives them. `succeeded()` and `failed()` both
return false for a skipped scenario, as the body defines.

#### Validate-phase warning

The body's scenario-symmetry warning compares scenario codes across the
stages that consume them. The implementation compares every pair of
stages with two or more scenarios, whether or not a dependency joins them.
That reports a pipeline that splits its scenarios across stage pairs,
sample cases in one pair and hidden cases in another so they can carry
different visibility, as asymmetric throughout.

The warning is scoped to dependency edges: a warning is raised for an edge
whose stages share at least one scenario code while S has a code that D
lacks, because that edge falls back to whole-stage gating, which is not
what the shared codes suggest. Matched edges, edges with no shared codes,
and stages that no dependency joins produce no warning. The validate phase
checks static scenario codes. The runtime classifies edges on the
expanded codes.

#### Effect on stored configs

No syntax changes, and every config that validates still validates.

A config with a matched edge between stages that declare scenarios
changes behaviour: a failed scenario skips its own counterpart downstream
and no other. This covers `example-pipeline.hcl`, the trial examination
reference in core (`cmd/help/scenarios/trial_examination.go`, where `test`
depends on `execute` by the implicit default), and hand-written coding
fragments in the `compile`, `execute`, `test` shape.

Re-grading a submission graded under whole-stage gating can change its
score. For a formula that awards marks through `succeeded()`, the score
can only rise: a scenario that was skipped either runs and succeeds or
stays unsuccessful. A formula that counts `failed()` can fall, because a
skipped scenario is not failed and a scenario that runs and fails is.
Before the runtime adopts the rule, count the stored configs with a
matched edge between stages that declare scenarios, so the re-grade
exposure is known.

#### Where the rule is implemented

In core:

- The grading workflow's stage loop (`workflow/grading/run_workflow.go`,
  with `stageGated` in `workflow/grading/helpers.go`) computes the skipped
  scenarios of a stage before scheduling it and runs the rest.
- `DeriveStageState` (`internal/pipeline/evaluate.go`) derives the state
  of a partially skipped stage by the stage state rule above.
- The interactive sandbox orchestrator (`internal/sandbox/stage/orchestrator.go`)
  applies the same rule, so a student's Run gates the way grading does.
- `lintScenarioSymmetryWarning` (`internal/pipeline/lint.go`) is scoped to
  dependency edges.
- The package documentation (`internal/pipeline/README.md`,
  `internal/pipeline/USAGE.md`) states the rule once it is implemented.

#### Alternatives considered

- **An explicit per-scenario attribute**, for example
  `scenario_depends_on = ["execute"]` beside `depends_on`. It changes no
  stored behaviour. Rejected because it adds a second dependency
  vocabulary, and the body's idiom keeps its defect until every author
  opts in, although the body already defines same code as same scenario.
- **Matching code by code**, so each scenario of S waits for the
  same-coded scenario of D when D has one and for the whole of D when it
  does not. Rejected because an accidental overlap of codes narrows a
  dependency, as in the build-variant example above.
- **An order-only dependency** (`after = ["execute"]`) that orders stages
  without gating, with per-scenario success checks in the formula.
  Rejected because the results show the comparison of a failed run as a
  pass, and every formula has to repeat the run check for each scenario.
- **One stage pair per scenario.** Rejected because stages run one at a
  time, so the scenarios of a stage lose their parallelism, and the
  pipeline grows to two stages per scenario.
- **Whole-stage gating with the dependent stage opted out of the
  dependency** (`depends_on = ["compile"]` on `test`). Rejected because
  the order of `execute` and `test` then rests on the runtime running
  stages one at a time, which the contract does not promise.

### 2026-10-02: A pipeline with no results ungrades

State: proposed. Discussion:
[#30](https://github.com/zinc-sig/affairs/pull/30), first opened as
[#22](https://github.com/zinc-sig/affairs/pull/22). Implemented in core by
[zinc-sig/core#640](https://github.com/zinc-sig/core/pull/640) and in the
console by [zinc-sig/ui#564](https://github.com/zinc-sig/ui/pull/564).

Affects [`pipeline.<name>.scenarios` schema](#pipelinenamescenarios-schema)
(missing-key semantics, heterogeneous keys, empty pipelines), [HCL
functions](#hcl-functions) (`length`, `succeeded`, `failed`, and the
typical patterns), and [Runtime evaluation
errors](#runtime-evaluation-errors-during-formula-evaluation).

#### Problem

The body gives a declared pipeline that produced no results an empty
`scenarios` map, and expects the author to defend against it with `try()`
or explicit conditionals. Nothing in a comprehension over an empty map
fails, so `try()` has nothing to catch, and the hard-fail rule never
applies:

- `alltrue([for _, s in pipeline.q1.scenarios : succeeded(s.test)]) ? 30 : 0`,
  the body's own all-or-nothing pattern, awards full marks, because
  `alltrue([])` is `true`.
- `sum([...])` and `length([...])` comprehensions award 0, the silent zero
  the hard-fail rule exists to prevent.
- `length(pipeline.<name>.scenarios) == 0`, the defence the body suggests,
  is an evaluation error: the scenarios value is an object, which
  `length()` does not accept.

A pipeline has no results when its run failed and its retry failed, when a
configuration fault stopped the run, when the run was cancelled, or when
the formula declares a pipeline the pipeline config does not define.

The body also states that `succeeded()` and `failed()` are null-permissive
for a missing field path, so that iterating `pipeline.<name>.scenarios`
"silently skips" the implicit `"default"` code of a `compile` stage without
scenarios. A reference to a missing attribute fails before the function is
called, so `succeeded(s.test)` on that code is an evaluation error, and the
all-or-nothing pattern ungrades every run of a pipeline with such a
`compile` stage. Were the reference to yield null instead, `succeeded()`
would return `false` and the pattern would award 0; neither skips the code.

#### Change

- A declared pipeline that produced no results is absent from the
  `pipeline` namespace. A reference to it is an evaluation error, so the
  score is ungraded unless the expression catches the error with `try()`.
  A manual override in `try(manual["<component>"], ...)` still applies, and
  `try(<expression>, <fallback>)` still scores the fallback when the author
  wants a missing run to score it.
- The ungraded diagnostic names the declared pipelines with no results.
- A pipeline with partial results is unchanged: `scenarios` holds the
  scenarios that produced results.
- `succeeded()` and `failed()` return `false` for a null argument. A
  reference to a stage the scenario lacks is an evaluation error. To
  iterate only the scenarios that have a stage, filter with `can()`:

  ```hcl
  score = alltrue([for _, s in pipeline.q1.scenarios :
                   succeeded(s.test) if can(s.test)]) ? 30 : 0

  score = sum([for code, s in pipeline.main.scenarios :
               local.marks[code] if can(s.test) && succeeded(s.test)])
  ```

- `length()` counts a comprehension over the scenarios, such as
  `length([for code, s in pipeline.<name>.scenarios : code])`, not the
  scenarios value itself.

#### Effect on stored scores

The rule applies at the next evaluation of a delivery's score. Stored
scores are not re-evaluated by this change. A re-grade that runs the
pipelines again applies it. A rescore or an override re-evaluates the
formula against the stored results but refuses to replace a graded score
with an ungraded one, so it does not withdraw a score that the empty-map
rule over-awarded. Scores already written are left as they are; no
backfill is planned.

#### Implementation

Core evaluates formulas in `internal/pipeline/evaluate.go`
(`buildPipelineResultsNamespace`), changed in
[zinc-sig/core#640](https://github.com/zinc-sig/core/pull/640). The
console's grading templates and formula snippets adopt the `can()` filter
in [zinc-sig/ui#564](https://github.com/zinc-sig/ui/pull/564).

#### Alternatives considered

- **Keep the empty map and fix only the documentation and templates.** This
  leaves every stored formula that uses the all-or-nothing pattern
  awarding full marks for a run that never happened.
- **Ungrade the whole score whenever a declared pipeline has no results.**
  This also ungrades components that do not read the pipeline, and
  overrides the author's explicit `try()` fallback and staff's manual
  override.
- **An unknown value in place of the missing pipeline.** Unknown values
  propagate through expressions without an error, and `try()` returns an
  unknown result rather than its fallback, so the failure surfaces as a
  non-numeric score with no indication of its cause.

### 2026-10-12: Components scored by a level staff pick

State: proposed. Discussion:
[#30](https://github.com/zinc-sig/affairs/pull/30).

Affects [Component block](#component-block), [Dynamic
components](#dynamic-components), [Validate
phase](#validate-phase-schema-only), [Runtime evaluation
errors](#runtime-evaluation-errors-during-formula-evaluation), and the
pipeline config's [Top-level structure](#top-level-structure) (the number
of pipelines).

#### Problem

The body gives a component one way to score: a `score` expression over
pipeline results. Work that a person has to judge, such as an essay or a
report, has no place in it. Core fills the gap with two mechanisms the body
does not describe:

- a per-component staff override, stored per delivery, whose number reaches
  the formula through a reserved `manual` namespace (`manual["<component>"]`,
  in scope only in a component's `score`);
- generated exam formulas that give each essay a manual-only component,
  `score = try(manual["<qid>"], 0)`.

This leaves four problems:

- **No shared scale.** A marker types any number from 0 to `max_score`.
  Two markers marking the same essay have nothing to agree on but the
  number.
- **Silent zero.** An essay nobody has marked scores 0 and the delivery
  reads as graded, which is the silent zero the hard-fail rule and the
  2026-10-02 amendment exist to prevent.
- **Upload assignments cannot be marked.** Core refuses an override on an
  activity with no examination document, so an upload assignment has no
  way to take a staff-judged mark at all.
- **Marking stops at the first pick.** Core refuses an override whose
  result is ungraded, even when the delivery was already ungraded. Once
  an unmarked component is ungraded rather than 0, a marker could never
  record the first of several picks.

A paper made only of essays also has nothing to run: its pipeline config
declares no pipelines, which the body forbids, and the grading run stops
before it evaluates the formula.

#### Change

**Level blocks.** A component declares either a `score` expression or
`level` blocks, never both:

```hcl
component "q7" {
  covers    = ["q7"]
  title     = "Essay: feedback loops"
  max_score = 10
  level "missing" {
    points      = 0
    description = "No relevant argument."
  }
  level "partial" {
    points      = 5
    description = "Explains the loop but not the response to disturbance."
  }
  level "complete" {
    points      = 10
    description = "Explains the loop and both responses."
  }
}
```

- The label is the level id (`[a-zA-Z0-9_-]+`). Ids are unique within the
  component, compared without case.
- A level component has at least two levels.
- `points` is a parse-phase expression that may read `local.*` and
  `document.*` but not `pipeline.*` or `manual`. This is stricter than
  `max_score`, which tolerates `manual`. Its value lies in
  `[0, max_score]`. The validate phase checks literals; a value outside
  the range at evaluation ungrades the component rather than clamping it.
- `description` is required. Levels display in declaration order.
- `min_score` is refused on a level component; `weight`, `covers` and
  `title` mean what they mean on any component.
- The validate phase warns when no level reaches `max_score`.
- `level` blocks are allowed in static components only, not inside
  `dynamic "component"` content.

Several criteria for one question are several level components with the
same `covers`.

**Picks.** Staff pick a level for a delivery's level component through the
same per-component override that carries a number today. A level component
accepts only a pick, and any other component only a number. The `manual`
namespace is unchanged; a level component has no `score` expression and
does not read it.

**Evaluation.** A level component scores as follows:

| Stored override | Component |
| --- | --- |
| A pick of a declared level | Scores that level's `points` |
| A pick of a level no longer declared | Ungraded, code `level_unknown` |
| A number (the component had a `score`) | Treated as no pick |
| None | Ungraded, code `level_pending` |

A pick stored for a component that now has a `score` expression is
ignored, and the expression scores as usual. In both mismatched cases the
breakdown flags the stored override as stale, so staff can see why it no
longer counts.

The ungraded diagnostic carries a `code`: `level_pending`, `level_unknown`
or `level_invalid`. The last marks `points` outside `[0, max_score]`. As for any ungraded component,
the delivery is ungraded, `scoring.total` is not evaluated, and the
components that did evaluate keep their scores in the breakdown. A reader
shows a `level_pending` component as awaiting a grade, not as a failure.

Students see the picked level's id and description where the breakdown is
visible (`score_visibility = "breakdown"`), and nothing more at
`"total_only"`.

**Guard.** An override or a rescore whose result is ungraded is accepted
when the delivery was not graded before. When it was graded, the result
is refused unless it is ungraded only by `level_pending` components and
carries no other diagnostic. So marking one of several essays, marking
the last one, and removing the only pick are all accepted, while an
override or rescore that leaves the formula failing for any other reason,
including a pipeline with no results or a `scoring.total` error, still
cannot withdraw a graded score. This narrows the refusal described in the
2026-10-02 amendment's *Effect on stored scores*; that refusal still
holds whenever any other diagnostic is present.

**Activities with no paper.** Overrides and picks apply to any activity
with a formula, with or without an examination document.

**Pipeline configs with no pipelines.** A pipeline config may declare no
`pipeline` blocks. Its grading run dispatches nothing and evaluates the
formula directly, so a paper made only of essays gets a score row at
grading time. A rescore likewise accepts a delivery with no results when
its pipeline config declares no pipelines.

#### Effect on stored configs and scores

- A formula without `level` blocks behaves as before.
- Generated exam formulas emit a level component for an essay only when
  its marking scheme declares levels; other essays keep the manual-only
  form. Nothing is backfilled. The essay's free-text rubric guidance stays
  beside the levels.
- A formula edit does not re-score. A change to a level's `points` reaches
  a delivery at its next grade, rescore or override.
- Picks belong to a delivery and do not carry over to a resubmission. With
  `score_selection = "best"` an earlier graded attempt stays of record;
  with `"latest"` the new attempt is of record and waits for its picks.

#### Implementation

Not started. Core changes the formula spec, lint and evaluation
(`internal/pipeline`), the override table and the three score writers
(`internal/api/report`: grading fan-in, rescore, override), the grading
workflow's no-pipeline path behind a workflow version marker, and the
exam formula generator (`internal/pipeline/configgen`). The console adds a
level picker to the override.

#### Alternatives considered

- **A separate `rubric` block that components reference.** This is the
  shape of the rubric in ZINC v3 (hkust-contrib/zinc), whose level model this
  amendment otherwise follows. In this formula the component is already
  the unit that scores and that staff override, so a second block would
  split one criterion across two places.
- **A rubric document visible to the pipeline**, like `document.examination`
  with points carved out. It is needed only if judging runs inside the
  pipeline. It does not: staff pick levels through the override, and the
  pipeline stays score-blind.
- **Score an unpicked level component 0.** This is the essay's behaviour
  today. A release before marking shows students a total with a silent 0.
- **Allow a number on a level component.** This defeats the shared scale;
  a missing step belongs in the levels.
- **Pick a level from pipeline results with an expression.** A `score`
  expression already does this. Keeping picks to staff keeps every level a
  recorded decision with a marker.

### 2026-10-26: Pipelines select their submission files

State: proposed. Discussion:
[#30](https://github.com/zinc-sig/affairs/pull/30). It replaces the
submission parts amendment first opened as
[#23](https://github.com/zinc-sig/affairs/pull/23), withdrawn after
[zinc-sig/core#749](https://github.com/zinc-sig/core/pull/749) removed
submission parts. Implemented in core by
[zinc-sig/core#753](https://github.com/zinc-sig/core/pull/753), on the
agent protocol 4 of
[zinc-sig/core#716](https://github.com/zinc-sig/core/pull/716).

Affects [Pipeline block](#pipeline-block) (a `submission` block the body
omits) and [Validate phase](#validate-phase-schema-only) (the rules for
that block).

#### Problem

Core's pipeline parser accepts a `submission` block the body does not
document (`internal/pipeline/spec_pipeline.go`, `internal/pipeline/parse.go`):

```hcl
pipeline "q3" {
  submission {
    file = "src/main/java/app/Solution.java"
  }
}
```

A **delivery** is the set of files a student hands in for an activity.
Every pipeline run mirrors the whole delivery into its workspace root
(`workflow/grading/staging.go`). The block names the workspace path of
one file from that delivery, the **answer**: the root file whose name
minus its extension equals the pipeline label, so `q3.py` for the
pipeline `"q3"`. The agent places the answer after the teacher's objects,
and the answer wins its target, so a skeleton stub at the same path is
replaced (`AnswerSpec` in `internal/pipeline/agentcontract/contract.go`).
The exam client writes `<qid>.<ext>` for a coding question and the
question id is the pipeline label, so the rule holds without
configuration. Without the block the answer keeps its delivered name at
the root.

The rule has two limits. It places at most one file, chosen by stem, so a
pipeline cannot receive several delivered files at a chosen location and
cannot choose among several delivered files by name. And the mirror puts
every delivered file into every run: a report pipeline sees the source
tree, a build pipeline sees the report, and a stray file reaches every
workspace.

What a student may hand in is decided by the submission extension's
**collection prescreen**: required paths, starter files, and ignore
filters, attached per collection, so the collections of one activity, such
as the groups of a group project, can require different files. The
prescreen is the only gate at finalize. A pipeline has no way to say which
of the admitted files it grades, and it must not learn which collection a
delivery came from: the two rules compose only if neither reads the other.

#### Change

The block gains `include`, `dir`, and `optional`:

```hcl
pipeline "report" {
  submission {
    include  = ["report.pdf", "report.docx"]
    file     = "in/report.pdf"   # exactly one selected file, placed and renamed
    optional = true              # no match places nothing and the run proceeds
  }
}

pipeline "app" {
  submission {
    include = ["src/**"]
    dir     = "app"              # src/lib/io.c lands at app/lib/io.c
  }
}
```

- `include` lists glob patterns over the delivery's **stored names**: the
  names submission keeps, relative and separated by `/`, with the first
  segment of a folder upload dropped, so `project/src/a.py` is stored as
  `src/a.py`. `*` matches within one segment and `**` across segments.
  Only the selected files reach the workspace.
- With `include` alone, each selected file keeps its stored path.
- `file` with `include` places the one selected file at the given
  workspace path, which may rename it.
- `dir` places every selected file under the given directory after
  removing the patterns' **base**: the literal leading folder that all of
  them share, ending at a path-segment boundary. `src/**` and
  `src/lib/*.c` have the base `src/`; `q8/**` and `q8b/**` have none, so
  they cannot be mounted with `dir`.
- `optional = true` lets a selection that matches nothing place nothing,
  and the run proceeds.
- `file` and `dir` exclude each other, and `dir` and `optional` need
  `include`. A block with `file` and no `include` keeps the answer rule
  above, so every config written before this amendment keeps its meaning.

| Block | Files in the workspace |
|---|---|
| None | The whole delivery, mirrored at the root. |
| `file` alone | The whole delivery, with the answer moved to `file`. |
| `include` | Each selected file at its stored path. |
| `include` and `file` | The one selected file at `file`. |
| `include` and `dir` | Each selected file under `dir`, with the base removed. |

**Validate phase.** The rules check the block's shape: it sets `include`,
`file`, or both; `file` and `dir` exclude each other; `dir` and `optional`
need `include`; `include` lists at least one pattern, each relative,
separated by `/`, with no empty, `.`, or `..` segment, no backslash, and
valid glob syntax; and the patterns of a `dir` block have a base. `file`
and `dir` are workspace paths: clean, relative, with no `..` segment, and
outside the reserved workspace directories. Nothing declares at the
activity which files a delivery holds, so the rules cannot check a pattern
against one; a pattern that matches nothing is found when a delivery is
graded.

**Staging.** A run of a pipeline with `include` does not mirror the
delivery and does not choose an answer by stem. Core matches the patterns
against the stored names in the delivery's attachments manifest, which it
reads when grading is triggered, and sends one student placement per
selected file. The agent writes the teacher's objects first and the
placements after them, so a selected file replaces a stub at its target. A
file no pattern selects never reaches that workspace. A pipeline without
`include` is staged as before.

**A selection the delivery cannot satisfy fails the run** as a
configuration failure before a container is dispatched, and the run is not
retried:

- no file matches and the block is not `optional`;
- more than one file matches a `file` block, with or without `optional`;
- a `dir` block selects a file named like the base itself, such as a file
  `src` under `src/**`, which has no path below the base;
- two placements land at one path, or one placement's path is a directory
  of another's.

The pipeline then has no results, so under the 2026-10-02 amendment a
formula that reads it is ungraded with the diagnostic rather than scoring
an empty workspace as 0.

**Agent protocol.** Placement uses agent protocol version 4, which adds the
student placement (RFD 0015, Decision 7). Every run of a pipeline with
`include` is sent at version 4, even when the delivery holds no file it
selects, so whether a run needs a rebuilt image is known from the config
alone. An image whose agent predates version 4 fails the run with the
"rebuild the environment image" failure that a protocol mismatch raises,
which is not retried. Runs of pipelines without `include` keep the
protocol version they use without this amendment.

**Generated examination configs.** The examination generator (RFD 0014)
selects each question's answer file by the name the exam client delivers,
`<qid>.<ext>`:

- each coding pipeline gets `include = ["<qid>.*"]` beside the `file` its
  fragment names, and the fragment itself cannot set `include`, `dir`, or
  `optional`;
- each batched MC, MSQ, TF, and SA pipeline gets the literal list of its
  questions' answer files, such as `include = ["q1.txt", "q4.txt"]`, with
  no `file` or `dir`, so each answer stays at its stored path.

Both always set `optional = true`. An unanswered question has no answer
file; it scores 0 as its tests fail, rather than leaving the whole delivery
ungraded. A coding question never holds more than one matching file, because
the exam client names each answer after its question and its push replaces
the delivery's file set as a whole.

#### Effect on stored configs

A stored config changes only when its author adds `include`. A generated
examination config gains the selection at its paper's next materializing
save, such as a question publish or a marking-scheme save, or through the
manual materialization endpoint; nothing backfills, so an examination keeps
the whole-delivery mirror until then.

#### Implementation

The block's grammar and rules are in `internal/pipeline/spec_pipeline.go`
(rules `submission-selects`, `submission-file-or-dir`,
`submission-needs-include`, `submission-include-patterns`, and
`submission-dir-base`) and the fragment rule in
`internal/pipeline/spec_fragment.go`. The matcher and the base are
`internal/pipeline/globmatch` (`Select`, `Base`). Staging is
`placementInputFor` in `workflow/grading/staging.go`, behind the workflow
marker `submission-include`. The generator's selection is
`internal/pipeline/configgen` (`withAnswerSelection` and
`emitModalityPipeline`).

#### Alternatives considered

- **Submission parts.** An activity-level declaration of named groups of
  delivered files, each with acceptance rules, checked at finalize; a
  passing delivery was stamped with its mapping from part to files, and a
  pipeline placed a part by name. It was built
  ([zinc-sig/core#729](https://github.com/zinc-sig/core/pull/729), closed)
  and removed
  ([zinc-sig/core#749](https://github.com/zinc-sig/core/pull/749)). It was
  to replace the collection prescreen with one declaration per activity,
  which cannot require different files from different collections, and it
  gave grading a second record of what a delivery holds. Selection by the
  pipeline keeps the prescreen as the gate and adds a concept to nothing but
  the block.
- **A save-time check of each pattern.** Checking that a pattern can match
  a file needs a declaration of what deliveries hold. The prescreen
  differs per collection and a pipeline does not know collections, so a
  pattern that matches nothing is found at grading, with a diagnostic and
  no grade of 0.
- **Keep the whole-delivery mirror with `include` as a filter on the
  answer.** Every delivered file would still reach every run, so a stray
  or misplaced file could still change what a pipeline builds or reads.
- **Fail a generated question with no answer file.** Without `optional`,
  one unanswered question would ungrade the whole delivery, where today it
  scores 0.

### 2026-10-30: Marks of several standings

State: proposed. Discussion:
[#30](https://github.com/zinc-sig/affairs/pull/30). Marks, standings and
the marks routes are implemented in core by
[zinc-sig/core#777](https://github.com/zinc-sig/core/pull/777),
[#778](https://github.com/zinc-sig/core/pull/778) and
[#779](https://github.com/zinc-sig/core/pull/779). The marking rule this
entry describes, with `markers` and suggestions, replaces the rule #778
implements, and is in
[zinc-sig/core#791](https://github.com/zinc-sig/core/pull/791).

Affects [Component block](#component-block), [Validate
phase](#validate-phase-schema-only), [Runtime evaluation
errors](#runtime-evaluation-errors-during-formula-evaluation), and the
2026-10-12 amendment *Components scored by a level staff pick*.

#### Problem

A component takes one staff decision: an override, which is a number that
reaches the formula through `manual`, or a level pick. The formula's own
expression decides whether that decision beats the pipeline, through the
idiom `try(manual["<component>"], <score>)`. Four cases have no place in
this:

- **Several markers.** Double marking needs two marks on one component,
  combined by a rule such as their mean. A second override replaces the
  first.
- **Suggestions.** A marker who is unsure, or an AI judge, needs to propose
  a mark that doesn't count until someone confirms it. Tests can inform a
  marker in the same way: the marker reads the test result, and only the
  marker's mark counts.
- **Combining a mark with the pipeline score.** When tests score a coding
  answer 0 because of a syntax error, a marker or a judge can still give
  credit for what the code does. Written as `max(manual["q3"], <score>)`,
  a staff override can never bring the score lower than the tests' score.
- **An automatic level.** The pipeline can't name a level of the
  component's scale. It can only produce a number.

#### Change

**Marks and standings.** Every mark on a component of a delivery has a
standing:

| Standing | How it counts |
| --- | --- |
| `reference` | Never. It is shown beside the other marks: a suggestion. |
| `counted` | It counts toward a component that takes marking. Its author is one of the component's markers. |
| `authoritative` | It overrides everything else. A component has at most one current authoritative mark, the latest written. |

A staff override is an authoritative mark, and so is a correction. A mark
has an author: a staff member, or a source other than staff, such as the
AI judge, with an opaque reference to that source's record. The same rules
apply whatever the source.

- **Superseding.** A new mark replaces the author's own current mark of the
  same standing. A new authoritative mark also replaces the component's
  current authoritative mark, whoever wrote it. Marks are kept as history.
- **Confirming.** A mark may confirm another author's current reference
  mark. The confirming mark copies its value, and may have any standing.
  Only a suggestion can be confirmed.

**The component's parts.** A component's automatic input is one more
source of a mark, and its standing decides how it counts, as a mark's
does. A component declares at most one automatic input:

| Attribute | Input | How it counts |
| --- | --- | --- |
| `score` | A number, from an expression over the pipeline results. | As a counted mark. |
| `auto_level` | The id of one of the component's levels, from an expression over the pipeline results. | As a counted mark, worth the level's points. |
| `suggested_score` | A number, as for `score`. | Never: it is a suggestion, shown to markers. |
| `suggested_level` | A level id, as for `auto_level`. | Never: it is a suggestion, shown to markers. |

A component also declares any of:

- **`level` blocks**, the scale that marks use;
- **`marking`**, how many markers mark the component and how the inputs
  that count combine.

`auto_level` and `suggested_level` need levels. `min_score` raises a
`score` and a `suggested_score` alike, so it needs one of them. A
component may declare levels beside a `score` or a `suggested_score`.

```hcl
component "q3" {
  covers    = ["q3"]
  max_score = 10
  score     = <the tests' score>
  level "weak" {
    points      = 2
    description = "Runs, but misses most cases."
  }
  level "partial" {
    points      = 5
    description = "Right idea; fails on edge cases."
  }
  level "complete" {
    points      = 10
    description = "Handles every case."
  }
  marking {
    markers = 1
    combine = "max"
  }
}
```

On a component with levels, every mark names a level and is worth that
level's points. Without levels, a mark is a number.

**`marking`.**

- **`markers`** is how many markers mark the component: a whole number,
  default 0. A marker is the author of a counted mark, a staff member or
  another source alike, with one current counted mark each. The automatic
  input is not a marker.
  - `0` means no marking. The counting automatic input scores the
    component, and only an authoritative mark overrides it.
  - `1` or more turns marking on. The component is pending until that many
    markers have marked it.
- **`combine`** is how the inputs that count combine once enough markers
  have marked. The inputs that count are the counting automatic input,
  when the component has one, and every counted mark. `combine` applies
  only when `markers` is 1 or more.
  - `mean`, the default, takes their mean.
  - `median` takes the middle value by points, or with an even count the
    mean of the two middle values. Once there are three or more inputs, how
    far one input lies from the others does not change the result.
  - `max` takes the highest.
  - `min` takes the lowest.

  On equal points under `max`, `min` and `median`, a level ranks above a
  number, and an earlier-declared level above a later one. `max` and `min`
  take the input that ranks above, and `median`, among the inputs that hold
  the median value, takes the one that ranks above.

**Resolution.** Each component resolves in this order:

1. **An authoritative mark with a value** of the kind the component takes:
   its points, clamped to `[min_score, max_score]`, whatever `markers` is.
   An authoritative mark that carries only a correctness verdict changes
   no score. An authoritative level the component no longer declares
   ungrades the component with code `level_unknown`.
2. **The integrity zero:** a component that covers a question that failed
   the locked-template check scores 0. Only an authoritative mark lifts it,
   whoever wrote it.
3. **No marking,** `markers = 0`: the counting automatic input scores the
   component, clamped to `[min_score, max_score]`. Counted and reference
   marks are ignored. A component with no counting automatic input is
   pending, and only an authoritative mark grades it.
4. **Marking,** `markers` of 1 or more: the component is pending until it
   has at least `markers` counted marks. Then `combine` runs over the
   counting automatic input, when there is one, and every counted mark.
   The result is clamped to `[min_score, max_score]`.

A pending component has the code `level_pending` with levels and
`grade_pending` without. Readers show it as awaiting a grade. Under
marking, its detail names the count, such as `1 of 2 markers have marked
this component`.

The counting automatic input is read only when the resolution needs it:
under `markers = 0` when neither an authoritative mark nor the integrity
zero decides, and under 1 or more once the markers are in. A read that
fails, or an `auto_level` that names an undeclared level, ungrades the
component.

**Suggestions.** A `suggested_score` or `suggested_level` is read for
display only. It is recorded on the result as an automatic input of
standing `reference`, on a pending and a graded result alike, and never
takes part in the combination. A suggestion that fails to evaluate, or
names an undeclared level, is recorded as unavailable and never ungrades
the component. `min_score` and `max_score` limit a `suggested_score` as
they limit a `score`.

Other rules:

- **Stale marks drop out.** A counted or reference mark of the wrong kind,
  or naming an undeclared level, drops out of the counted marks.
- **Reference marks never count.**
- **Naming a level.** The result names a level when one level decided it:
  - the authoritative level;
  - under `mean`, the level every input names, when they all name the same
    one. An `auto_level` alone under `markers = 0` is this case;
  - under `max` and `min`, the level of the deciding input. On a tie, a
    level beats a number, and an earlier-declared level beats a later one;
  - under `median`, when the median is a value inputs hold, the level of
    the input of that value that ranks above the others, wherever the other
    inputs fall; when an even count's two middle values differ, none.

**Validate phase.**

- A component declares at most one of `score`, `auto_level`,
  `suggested_score` and `suggested_level`.
- A component with a `marking` block and no `score` or `auto_level`
  declares `markers` of 1 or more, since with 0 only an authoritative mark
  could grade it. So does a component with neither a `score` nor levels.
- A `suggested_score` or `suggested_level` needs `markers` of 1 or more,
  since it reaches the score only through a marker's mark.
- A `combine` under `markers = 0` never applies, and is a warning.
- A literal level id in `suggested_level` is checked as one in
  `auto_level` is.

**Components written the old way.** Two shapes keep the meaning they had
before marks had standings, and need no `marking` block:

- A component with a `score` expression and no levels, no other automatic
  input, and no `marking` keeps its path: `manual[name]` is its
  authoritative mark's value, or else the mean of its counted marks, and
  its expression decides. It takes every standing. Only an authoritative
  mark lifts its integrity zero. The validate phase refuses `manual` in
  any other component.
- A component with levels and no `score`, `auto_level` or `marking` takes
  no marking, as with `markers = 0` and no counting automatic input. An
  authoritative mark's level pick grades it, and it is pending until one
  is saved, as under the 2026-10-12 amendment.

**A component that takes no marking takes only authoritative marks.** A
component with `markers = 0`, or of the levels shape above, ignores its
counted and reference marks, so the write path refuses them with
`report.marking_off`: `component "q" takes no marking; override it with an
authoritative mark`. The refusal comes before the value is read, so no
mark is stored that nothing reads. It is part of every write of a mark,
so a write path for a source other than staff refuses them too. A
component written the old way with a `score` takes every standing.

**Blind double marking.** While a component has fewer counted marks than
`markers`, a staff reader doesn't see counted marks by other authors on
that component.

- **Always shown:** reference marks, the authoritative mark, the reader's
  own marks, the automatic input and a suggestion.
- **Exempt:** the course coordinator and the system administrator see
  everything.
- **Hidden means unknown.** A hidden mark answers as unknown.
- **No reveal is recorded.** Marks hide again when the count drops below
  `markers`.

What students see doesn't change: the score, and the deciding level where
the breakdown is visible. Individual marks, their authors, suggestions,
and the inputs and rule a result records are never shown to students.

**Changes to the 2026-10-12 amendment.** That amendment's rules hold, with
three exceptions:

- A component may declare a `score` or a `suggested_score` and `level`
  blocks together. "Never both" is withdrawn.
- A level can be named by a counted mark, by the combination, or by
  `auto_level`, not only by a staff pick.
- The alternative it rejected, picking a level from pipeline results with
  an expression, is adopted as `auto_level`, and as `suggested_level` for
  a level that only informs the markers. A level named by `auto_level`
  isn't a recorded decision with a marker. It is the automatic input, and
  any authoritative mark outranks it.

#### Effect on stored configs and scores

- **Formulas.** A formula that declares no `marking`, no `auto_level` or
  suggestion, and no `score` beside levels scores exactly as before.
- **No alias for the first form of this rule.** The first form of this
  entry, built in core and in no release, named the count `required` and
  had a third rule, `replace`. Neither has an alias: the validate phase
  refuses `required` and `combine = "replace"`, and no formula saved by a
  released build declares either.
- **Stored overrides** become current authoritative staff marks, with no
  data rewrite.
- **Generated exam formulas** state `markers` on every component: 0 on an
  objective question, so its test grades it and only an authoritative mark
  overrides it, and the question's own count on an essay or a coding
  question. RFD 0014's 2026-11-02 amendments, "every generated component
  declares a marking block" and "an essay or coding question sets its
  marking rule", record what the generator emits.
- **A formula edit doesn't re-score.** A change to `markers` or `combine`
  reaches a delivery at its next grade, rescore or mark.
- **Marks belong to a delivery,** as picks do.
- **Marking before grading.** Staff may mark any committed delivery, scored
  or not. Where the formula reads a pipeline that has no results yet, the
  score stays ungraded until grading brings them, and grading then reads
  every mark again. A component with a counting `score` and `markers` of 1
  or more reads the score once its markers have marked it, so it stays
  ungraded until the run has results, however many counted marks it has.
  A `suggested_score` never blocks, so a component whose tests only inform
  its markers declares one. An authoritative mark grades a component
  either way.

#### Implementation

Core:

- stores marks in an append-only ledger (`evaluation.question_score_override`,
  migration 000056);
- resolves them in the formula evaluation, and checks the automatic inputs
  and the `marking` block in the validate phase (`internal/pipeline`);
- serves them through `/deliveries/{id}/components/{component}/marks` and
  `/deliveries/{id}/marks`, with blind marking on the grading roster and
  the `report.marking_off` refusal, and reports each component's rule to
  staff as `{markers, combine}` (`internal/api/report`).

Not yet built:

- the console's marking interface (zinc-sig/ui);
- the AI judge that writes suggestions.

#### Alternatives considered

- **Keep suggestions in a separate table, promoted to an override when
  confirmed.** That is two homes for one concept, a mark. A marker's
  unconfirmed mark is the same kind of thing as a judge's suggestion.
- **A provisional score, blocked from release until confirmed.** Release
  is a timestamp and checks nothing about grading. A gate would need
  release to read scoring state, and scores written after release would
  still be visible. With a reference standing, unconfirmed marks never
  reach a score.
- **Record when a component's marks are revealed,** so they stay visible
  after a withdrawal. It is extra state, kept in step with the marks, for a
  case where the marks have already been seen.
- **Allow only staff to write authoritative marks.** Each write path offers
  the standings it allows. The judge's offers reference and counted.
- **Require counted level marks to agree,** pending moderation otherwise.
  Combining works on points, so every `combine` rule applies to levels as
  to numbers. A rule that marks must agree can be added as another
  `combine` value.
- **`agree` with a tolerance,** under which marks that differ by more than
  the tolerance wait for a moderator, is a later design.
- **A `replace` rule that falls back to the automatic input.** The first
  form of this entry made it the default: the mean of the counted marks,
  or the automatic input while there are none. It treats the pipeline as a
  source unlike any mark, read only until a marker marks. It also gives a
  component a provisional score that turns final with no signal: a
  delivery reads as graded by its tests, and the first counted mark
  replaces that score silently. With `markers`, a component is either
  scored by its rule or pending, and a test score that should only inform
  the markers is a `suggested_score`.
- **A flag on the automatic input,** such as `counts = false`, in place of
  a standing. Every mark already has a standing that says how it counts.
  Giving the automatic input one keeps a single rule for every source, so
  the tests, a marker and the judge resolve alike. A flag would make the
  pipeline a special source again, with its own interaction with
  `markers` and `combine`. The attribute name, `score` or
  `suggested_score`, states the standing where the input is declared, and
  the validate phase checks it there.

### 2026-12-12: Group components

State: proposed. Discussion:
[#35](https://github.com/zinc-sig/affairs/pull/35). Implemented in core by
[zinc-sig/core#868](https://github.com/zinc-sig/core/pull/868); essay
rubric items use it in
[zinc-sig/core#840](https://github.com/zinc-sig/core/pull/840).

Affects [Component block](#component-block), [Dynamic
components](#dynamic-components), [Scoring block](#scoring-block), [HCL
functions](#hcl-functions), [Validate phase](#validate-phase-schema-only),
[Runtime evaluation
errors](#runtime-evaluation-errors-during-formula-evaluation), and the
2026-10-12 and 2026-10-30 amendments.

#### Problem

Several components that make one score have no shared parent. An essay
marked by several criteria is several components with the same `covers`,
so a weighted scoring block names each criterion, and a change to the
criteria changes what the block reads. Results show such a question as
split, with no mark of its own. A rule over parts, such as the best two of
three, or a criterion that counts only when another passes, can only be
written in `scoring.total`, beside the paper's total.

#### Change

**Groups.** A component may declare `children`, a list of references to
components, written `component.<name>` or `component["<name>"]` as in the
scoring block, or a map from local keys to references:

```hcl
component "q3" {
  children  = { argument = component.q3-argument, clarity = component.q3-clarity }
  score     = children.argument.score + (children.argument.score >= 3 ? children.clarity.score : 0)
  max_score = 10
}
```

A component with `children` is a group. A component with none is a leaf,
and one that no group lists is a root. Every component block stays at the
top level; the tree exists only in the references.

- A group's `score` is optional. It reads `children`, `local` and
  `document`. `children` is keyed by the map's keys, or by name for a
  list, and each entry is `{score, max_score, weight}`. Without `score`, a
  group scores the sum of its children's scores.
- `max_score` stays required on every component, groups included. A group
  with no `score` whose `max_score` differs from its children's maxima
  added up draws a warning. The score is limited to
  `[min_score, max_score]` and flagged clamped.
- A group may also declare `min_score`, `weight` and `title`. It declares
  no `auto_level`, suggestion, `level`, `marking` or `covers`; its covers
  are its children's.
- `children` resolves in the parse phase, from `component`, `local` and
  `document`. A reference in it names a component and carries no result, so
  `component.q3-argument.score` is an error there. A name that `local`,
  `document` or an iterator holds becomes a reference as `component[name]`.
  Plain names are refused in the validate phase.
- Each child is declared, has one parent, and appears once in its group's
  list. A group lists at least one child and never itself, and the tree
  has no cycle. The validate phase checks the names it knows; names that a
  dynamic block or `document` computes are checked when the formula
  expands, and a failure there ungrades the evaluation. The keys a group's
  `score` reads are checked in the validate phase when its children are
  known there. A dynamic group names its iterator, and names it neither
  `children` nor `component`, the default, since either would hide what the
  group reads.

**Evaluation.** The tree is built before any score, and fixes the order:
leaves in any order, then each group after its children. Nothing resolves
a name by following the tree.

- A group with an ungraded child is ungraded, and awaits a grade when
  every such child does. Its `score` is not evaluated then, so `try()`
  never sees a missing child.
- An authoritative number on a group's name decides the group, limited to
  its range. Its descendants are evaluated and shown, and do not ungrade
  the evaluation. A group takes no counted, reference or level mark.
- The integrity zero applies to leaves, and a group reads its zeroed
  children.

**The scoring block reads roots.** The default total, the `component` map
and the bare names hold root components only. Naming a component that has
a parent is a validate-phase error.

**Results.** A breakdown row names its `parent`. When the components
covering exactly one question form one tree, the root gives the question's
mark and its parts are listed beneath it. The mark waits while a part
under it awaits a grade, unless an override on a group above that part
decides it.

**Functions.** `min` and `max` join the function set of the formula and
the pipeline config. They take numbers; a list is passed with `...`.

This amends four statements:

- [Component block](#component-block): "Components are **not** in scope
  inside other components' `score` expressions". A group's `score` reads
  its own children through `children`, and no other component.
- [Scoring block](#scoring-block): "Default = sum of all component scores"
  and "The `component` map always contains every declared component". Both
  hold for root components.
- 2026-10-12: "Several criteria for one question are several level
  components with the same `covers`". Still so, and a group may combine
  them.
- 2026-10-30: "A component that takes no marking takes only authoritative
  marks". This covers groups.

#### Effect on stored configs and scores

- **Formulas.** A formula without `children` scores as before, since every
  component is a root.
- **Stored breakdowns** have no `parent` and read as all roots.
- **Marks** are unchanged. An override on a group is an authoritative mark
  on its name.
- **Readers.** A formula that uses `children`, a group `score`, `min` or
  `max` is readable only by a build that knows them, so every extension
  runs such a build before one is saved.

#### Implementation

Core ([zinc-sig/core#868](https://github.com/zinc-sig/core/pull/868)):

- builds and checks the tree, scores groups, reads roots in the scoring
  block, and adds `min` and `max` (`internal/pipeline`);
- names each breakdown row's `parent`, gives a question scored by a group
  one mark with its parts, and prints it in the PDF export, whose render
  request schema moves to 5 (`internal/api/report`,
  `internal/api/submission`, `renderer`).

Not yet built:

- essay rubric items as a group, with an optional formula in the marking
  scheme ([zinc-sig/core#840](https://github.com/zinc-sig/core/pull/840));
- coding parts under a group;
- the console's display of groups (zinc-sig/ui).

#### Alternatives considered

- **Parts inside one component.** A criterion would stop being a
  component, so marks, levels, markers and the pending state would each
  need a part key, and the mark ledger a new column.
- **Plain names in `children`.** The scoring block reads a component as
  `component.<name>`, and one language should name it one way. A list of
  strings also cannot be told from other strings until the tree is built.
- **Nested component blocks.** Generated and dynamic components are written
  flat, and a block that contains itself would need every reader of the
  spec to handle the loop. Names keep every block flat and every stored
  mark valid.
- **`total` on a group, or a nested `scoring` block.** `total` is the
  scoring block's word, and two blocks named `scoring` would have different
  scopes. A group's formula is its score, as a leaf's is.
- **A derived `max_score` on a group.** Every other maximum is written, and
  the maximum of a written formula is not the sum of its children's.
- **`pipeline` in a group's `score`.** A group would then wait on more than
  its children. A pipeline value belongs in a leaf.
- **No override on a group.** Staff would correct each part, and a
  question's existing override would stop deciding it.
- **Checking a scoring block's names against each essay's criteria.**
  Results stay split, and each change of criteria renames what the block
  reads.
- **An integrity zero on a group by its covers, or while any descendant is
  zeroed.** Marks that lift a part would leave its group at 0, or one
  question would zero a whole section.
