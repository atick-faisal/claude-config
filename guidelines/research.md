# Research

<!-- when: the work is notebooks, experiment grids, or turning a paper into code; or the repo has
     `docs/direction.md` -->

`python.md` still applies in full; everything here is in addition to it.

## Exploring

**This section applies only in a repo with `docs/direction.md`.** For exploratory work there, it
beats Core mindset and Planning in the global `CLAUDE.md`. Everywhere else, skip it.

> Lock how we measure. Free what we try. Log every change of direction.

### Rule, direction or path

One test sorts everything: **would breaking this make a result wrong, unlawful or impossible to
reproduce?** If yes, it is a rule. If no, it is direction or path.

| Layer | Examples | Lives in | Who changes it |
| --- | --- | --- | --- |
| **Rule** | no tuning on a test split, provenance on every run, data licences, private data stays private | `docs/goal.md` | rarely, and only as a conversation |
| **Direction** | the question, the claims, the venue, what the paper leaves out | `docs/direction.md` | the human, any time, with a log entry |
| **Path** | architectures, losses, datasets, methods, extra baselines | the idea card | the agent, freely |

A choice under a feature's `## Resolved` binds that feature. It does not bind a new idea.

### Two lanes

| | Explore | Confirm |
| --- | --- | --- |
| **Starts with** | `/explore` and a card in `docs/ideas/` | `/feature-plan`, then `/implement` |
| **Task ID** | `IDEA-07` | the feature's own, `AUTH-ROTATION-02` |
| **Code** | `explore/<NN>-<slug>/` | `src/`, with the full checks |
| **Enough to run** | one seed, a data subset | full seeds and statistics, success rule written before the run |
| **Produces** | a reason to continue or stop | a result the paper can claim |

- **Exploring needs no `plan.md`, Open Questions or task table.** The card is the plan.
- **Work until the card's budget is used, then stop.** Build the variants, smoke-test them and
  write the runbook without asking in between. The human starts every GPU run.
- **The budget and the continue and stop signals are written before the first variant runs.** They
  never move to fit a result. Only the human extends a budget.
- **An idea changes lane when it is `promising` and the human says yes.** Propose it; do not
  start it.

### When a new idea comes up

- **"It is not in our direction" is never a reason to refuse.** It is a fact to mention once.
- **Judge it on four things:** is it new, what is the cheapest test, what does it cost against the
  time left, and which claim would it change.
- **Suggest unplanned methods and changes of direction.** Here that is the job, not scope creep.
  When the direction does change, the same edit adds a log entry saying which results were already
  known.
- **Still push back** on an idea that breaks a rule, one the literature has already done, or one a
  past record already refuted. The last two need a citation: the paper, or the record.

### Evidence levels

| Level | What is behind it | In the paper |
| --- | --- | --- |
| `none` | we believe it, nothing has tested it | no |
| `exploratory` | a quick test: one seed, a data subset | no |
| `confirmed` | a fresh run in the confirm lane | yes |

- **An exploratory number is never a paper claim**, however good it looks. Only a fresh run in the
  confirm lane makes it one.
- **Say how many variants were tried whenever you report the best one.** Every variant gets a row
  on the card, failed and abandoned ones included.
- **Numbers live in `docs/experiments/` only.** Cards and `docs/direction.md` link to them.

### Prototype code

- **It lives in `explore/<NN>-<slug>/`**, with the same number and slug as its card. It may import
  from `src/`. `src/` never imports from it.
- **It gets linting and one short smoke run on this machine.** It skips type checks and unit tests.
  `just verify` still has to pass.
- **Provenance is a rule, so it holds here too.** A prototype prints the same provenance and
  results blocks as any other run.
- **A promoted idea is rewritten into `src/`, not moved there.**

### What each phase changes

The `phase:` line in `docs/direction.md` changes what to suggest first. No phase is ever a reason
to refuse an idea.

- **`exploring`**: looking for the result worth a paper. Suggest new ideas first.
- **`converging`**: the claims are chosen. Suggest the runs that would confirm them first.
- **`writing`**: before starting any new idea, say what it costs against the deadline.

## Stack & tooling

- **Two machines, one repo.** This Mac (CPU/MPS) writes and verifies the code. A Windows
  Server 2022 VM with 2x A100 and CUDA 13.0 runs anything needing a GPU. There is no WSL GPU
  passthrough, so the environment has to exist natively on Windows.
- **Nothing but text crosses between them.** Code goes over by `git pull`; results come back
  as a pasted console log. No step of an experiment may depend on copying a file back.
- **One `uv.lock` serves both.** Conflicting `cpu` / `gpu` extras under `[tool.uv] conflicts`,
  with `[tool.uv.sources]` routing `torch` and `torchvision` to explicit `pytorch-cpu` and
  `pytorch-cu130` indices. `uv sync --extra cpu` here, `--extra gpu` there. A bare `uv sync`
  failing is the design working — it is what keeps 2.3 GB of CUDA off a CPU-only machine.
- **Heavy optional subsystems get their own extras**, orthogonal to `cpu`/`gpu` and
  deliberately outside the conflict set, so `--extra cpu --extra <subsystem>` stays a valid
  Mac invocation. Every extra carries an inline comment naming its **failure mode**: what
  silently goes missing from the results when it is not installed.
- Docker is available. Datasets may be downloaded and explored here while they fit on disk.
- **W&B runs on the training box**, self-hosted, not on this machine. Per-run opt-in and a
  no-op when off. It is also the stakeholder-facing channel months later, so anything a figure
  might eventually need is logged the first time, not backfilled.

## Conventions

- **Every experiment emits both** a copy-pasteable console block and a machine-readable
  results file. The block is the only transfer channel; the file is the source of truth.
- **Per-row results are local Parquet with a declared Arrow schema.** Declared, never
  inferred — see below for what inference costs.
- **The metric-key schema is frozen before the first real run** and lives in one module. Runs
  do not invent key names. Adding a key is free; renaming one migrates every prior run.
- **One module formats results and nothing else does.** Its console block goes to stdout on
  purpose — that is not an exception to `python.md`'s "`logging`, never `print`", it is the
  single deliberate exception living in one place.
- **A `report` subcommand re-renders that block from a results file** without re-running
  anything. Numbers get re-read far more often than they get produced.
- **Run identity is columns, not a name.** Every axis varied — dataset, split, method,
  preprocessing, estimator, seed — is its own column, so aggregation groups by them directly
  instead of parsing a run string. Alongside them: the resolved config hash, and the git SHA
  suffixed `-dirty` / `-untracked`. A result from an uncommitted tree is traceable to nothing,
  so the flag belongs *in* the identifier rather than in a field that can be dropped.
- **W&B receives summaries and at most a sampled table**, never the per-row truth — its Tables
  degrade past a few tens of thousands of rows. Datasets, checkpoints and the aggregated
  results file are Artifacts, so every figure traces back to a version.
- **Telemetry must not take down a run.** A tracker that cannot reach its server disables
  itself and warns; it never raises.
- **Every experiment entrypoint prints a provenance block first**, to stdout, between
  `=== PROVENANCE ===` and `=== END PROVENANCE ===`. The pasted console log is the only thing
  that crosses back from the server, so anything not printed there is lost. The block is
  `key: value` lines: start time with timezone and hostname; OS, CPU, total RAM, and each GPU's
  name, memory and driver; CUDA, Python and torch versions; `git_sha` with its `-dirty` /
  `-untracked` suffix; working directory and the full command line. A matching footer at the
  end prints the finish time and wall clock. Every probe is best-effort: it prints
  `unavailable` and never raises. It uses the standard library, torch and `nvidia-smi` only, so
  no new dependency, and lives in or next to the one results-formatting module.
- **Server logs are saved to `logs/<YYYY-MM-DD>-<task>-<what-ran>.txt`**, git-ignored, and
  pasted back **unfiltered**.
- **A run prints what the record needs, and nothing per batch.** Always the provenance block,
  the results block and the footer, W&B group names, warnings and errors, and one summary per
  epoch or stage. Never per-batch lines or progress-bar redraws: piped to a log, every redraw
  becomes its own line, and the whole run has to come back in one paste. For ultralytics,
  `GITHUB_ACTIONS=1` is one candidate switch, not yet confirmed on Windows — see the
  `ultralytics-progress-bar-garbles-piped-logs` lesson. This limits what is *printed*. What was
  printed is still pasted back unfiltered.
- **Runbooks live in `runbooks/<YYYY-MM-DD>-<task>-<what-runs>.md`**, written by `/runbook`,
  git-ignored and never deleted: a runbook is the only record of exactly what was pasted on the
  server. Its last section is always Bundle, which joins every log and CSV the run wrote into
  one paste that `/log-experiment` splits back into `logs/`.
- **Negative results are recorded.** A flat ablation row is a finding.
- **Every long run takes a `--limit` / `--dry-run`**, so the first thing run on the server is a
  two-minute version of the real command.

## Things that will trip you up

- **`just verify` runs on this machine only.** It cannot cover CUDA kernels, device-specific
  numerics, multi-GPU, bf16/fp16, OOM at a real batch size, Windows path and
  `num_workers`/spawn semantics, or whether a wheel exists on the cu130 index. Everything else
  is verifiable here and should be: keep code device-agnostic, put tiny synthetic tensors
  through the full path on CPU/MPS, and make the GPU-only surface as thin as it can be. What
  is left is what the server is for.
- **Not every cu130 `win_amd64` wheel is installable.** download.pytorch.org has shipped
  releases whose sha256 fragment is missing from the index; uv's hash verification then fails
  on the server and nowhere else. Pin a pair confirmed good on both, and re-check on every bump.
- **`uv run` re-syncs and reverts your extras.** See the `uv-run-reverts-extras` lesson.
- **A filtered log is a destroyed record.** Stripping INFO and tracker lines for readability
  also removes the run's wall clock and its W&B group names — nothing else records either.
- **pyarrow infers `null` dtype for an all-failed run's measurement columns.** The file then
  refuses to concatenate at aggregation time, months later, as a type error nobody can trace
  back to the run that caused it. Declare the schema.
- **W&B silently drops a `step=` that goes backwards.** Its counter only increases, so a step
  restarting per stage logs into the past. Log the stage or epoch as a value.
- **A resume that skips an existing run directory must refuse a stale one** — comparing what
  the stored rows were produced under against what the cell now asks for, and raising with the
  directory name and the command to delete it. Silently reusing it prints old numbers under a
  new banner, and silently re-running it burns GPU hours.
