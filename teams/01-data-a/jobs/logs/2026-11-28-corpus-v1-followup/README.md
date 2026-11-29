# Corpus-v1 post-merge validation and execution budget

Local follow-up on `g1-corpus-v1-followup`, 28 November 2026 (Eastern).
No production job was submitted, started or regenerated from TSAI's raw data.

## Tested revision

Checkout: `aaa711b9e953869c68bce7cf062470a3bf490f37`.
Tree: `cdf83a6b4f25309a3baa8130a3ca4caf27ab3a6d`.
Both merged changes are ancestors of this checkout:

- #952: `3a11aa4bf99d530efd84b0a7cb2c96cda6738bfc`.
- #973: `00172bb92912af107ba1200ab7d8b1c780d7b2ed`.

The follow-up changes documentation/evidence only; execution code and scope are
unchanged. `validation_summary.json` records execution-code hashes, environment,
test-log hash, fresh synthetic bundle hashes and the synthetic smoke outcomes.
This is fresh evidence from the merged checkout, not a relabeling of the earlier
prospective #952/#973 test logs.

## Integration checks

Linux, Python 3.12.12, PyArrow 23.0.1, NumPy 2.4.3, tokenizers 0.23.3,
pytest 9.2.0. From the repository root, with these dependencies installed:

```bash
python -m pytest -q teams/01-data-a/jobs/2026-11-19-first-training/tests teams/01-data-a/pipeline/tests/test_stage_args.py teams/01-data-a/pipeline/tests/test_inventory_check.py teams/01-data-a/pipeline/tests/test_reconcile_shards.py teams/01-data-a/shards/tests/test_run_shards.py teams/01-data-a/shards/tests/test_pipeline_shards.py --basetemp=/tmp/g1-followup-tests
```

Result: **259 passed, no skips, 87 warnings, 235.60 s**;
[`integration_tests.txt`](integration_tests.txt). Warnings are the existing
pytest plugin import and multiprocessing-fork deprecations. The generated-policy
test ran: **63/63 pipeline checks**, inventory OK, both train and validation
shards, one shared cleaning-pipeline hash, heldout `written`, `empty` and
`all_left_out` outcomes, no `not_sharded` or `not_in_slice`, and reconciled
3 final documents = 2 sharded + 1 left out as empty text.

The smoke is synthetic: adopted clean/overlap/dedup fixtures, fake F2, real raw
ledger, shard writer/verifier and reconciliation. Its cached G6 baseline tokenizer
runs with `any_tokenizer` and `dataset_version: test`. It is not a full p1536
production run, H3/MinHash benchmark or independent B4 leakage check.

## Fresh bundle preparation

Called the merged `build_inventory.build` and `prepare_run.prepare` on new local
fixtures under `/tmp/g1-followup-regeneration/`, using the unchanged committed
approved scope and the exact committed 33-pack selection (or all 38 packs).
Each pack has one synthetic train part with two rows and one heldout part with
one row. Each row has a unique synthetic ID, fixed synthetic text and the pack's
own ID/language label. Bundles are in `out/bundle-33` and `out/bundle-38` under
that scratch root; none of their raw text or payloads is committed.

For preparation only, the imported module's `REPO` points to scratch and its
tokenizer/model hash constants point to small synthetic fixture files. Production
code, tokenizer pins and model pins on disk were not edited. This checks bundle
generation/contracts, not acceptance of actual p1536/LaBSE artifacts. The separate
integration smoke above uses a real test tokenizer.

Both fresh bundles pin the current scope hash and generate `run.json`,
`run_clean.json`, `run_production.json`, manifest, inventory and pack metadata.
All three configs use `split: all`, fraction 1.0; both splits' inventory outcomes
are `written`, `empty`, `all_left_out`. The 33-pack bundle has 66 parts/99 rows;
the full-scope fixture has 76 parts/114 rows. Metadata-only SHA256 records are
in [`validation_summary.json`](validation_summary.json). Production regeneration
from TSAI's actual staged files remains pending.

## Numeric budget and pending handoff

[`validation_budget.json`](validation_budget.json) records explicit planning
assumptions and example calculations. These are incremental validation output
and runtime estimates, not production counts or measured throughput. The
[job request](../../2026-11-19-first-training.md#validation-runtime-and-storage-allowance-post-merge-follow-up)
defines the formula, references, allowances, rollover assumptions, excluded
storage and 720-minute/free-disk gate. Recompute the examples as:

```python
import json, math
from pathlib import Path
b = json.loads(Path("teams/01-data-a/jobs/logs/2026-11-28-corpus-v1-followup/validation_budget.json").read_text())
for e in b["examples"]:
    t, d, p, s = (e[k] for k in ("tokens_including_eos", "documents", "heldout_parts", "estimated_shards"))
    minutes = 2 * (t / 100000 + 4*p + 60) / 60
    output = math.ceil(1.25 * (4*t + 8*d + 1024*d + 66560*s))
    assert round(minutes, 2) == e["reserved_minutes"]
    assert output == e["estimated_output_bytes_with_headroom"]
    assert max(128, math.ceil(output / 2**20)) == e["reserved_output_mib"]
```

The [execution handoff](../../2026-11-19-first-training/execution_handoff.md)
remains **HOLD**: TSAI has not confirmed the staged/running revision in this
local task. Its actual input catalog, token/row/part estimates, generated hashes,
runtime/free-disk budget and production execution result must be recorded before
the amendment applies. No message or confirmation request was sent externally.
