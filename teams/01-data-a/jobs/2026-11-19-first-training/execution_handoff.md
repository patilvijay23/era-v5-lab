# Corpus-v1 amendment: execution handoff

**State: HOLD — TSAI staged-revision confirmation and production sizing pending.**
Owner: VP. This is the handoff for the existing #599 request amended by #973,
not a second job request. The local follow-up has not contacted TSAI or received
confirmation. Complete this record from the actual staged job before execution;
sample/synthetic artifacts cannot fill the production fields.

## Confirm the staged job with TSAI

| Field | Current record / required evidence |
|---|---|
| Local integration baseline | `aaa711b9e953869c68bce7cf062470a3bf490f37`; contains merged #952 and #973; [259 tests passed](../logs/2026-11-28-corpus-v1-followup/README.md) |
| TSAI confirmation link and timestamp | **PENDING** — TSAI confirms which checkout is staged/running and whether the amendment applies |
| Actual execution commit and code hashes | **PENDING** — record the full commit; includes #948/#952/#973; revalidate changed execution code |
| Current job state | **PENDING** — not started / clean or sizing complete / production started, with actual paths and run IDs |
| Cleaner SHA256 | Must be `b9e78f73ec5b4a892d978e7bfc1759fa05e9386054a626e5645e6dce49b58d10` in checkout, configs and any adopted clean output |
| Approved scope SHA256 | Must be `1e23375b6b84ac84ffff05bf017e735ea7877b4761d301ad131c75e46385adfb`; record actual generated input/inventory hashes separately |
| Selected inputs | **PENDING** — actual source catalog/revisions and train/heldout parts for the confirmed 33-pack selection |
| Generated bundle hashes | **PENDING** — SHA256 of `input_manifest.json`, `expected_inventory.json`, `pack_metadata.json`, `run.json`, `run_clean.json`, `run_production.json` |
| Split contract | Verify all three configs: `split: all`, fraction `1.0`, seed `20261101`; both splits accounted as written/empty/all-left-out |
| Tokenizer/model | Verify frozen p1536 and offline LaBSE pins from the job; test fixture overrides are not valid here |

If an older job is already staged or running, record its actual state and agree
the transition with TSAI/VP before applying the amendment. Do not relabel an old
manifest, inventory, clean output or sizing run. Follow the
[regeneration instructions](README.md#prepare-the-manifest-and-inventory): new
bundle and run/output paths, complete raw-file verification, regenerate all
three configs together, then current-manifest cleaning and staged-data sizing
before production adoption. Keep old evidence unchanged. The staged raw inputs
are not available in this local follow-up, so production regeneration remains
pending.

## Fill the execution budget

Use the [numeric allowance](../2026-11-19-first-training.md#validation-runtime-and-storage-allowance-post-merge-follow-up),
then replace assumptions with measured production-host evidence where needed.

| Field | Required production value |
|---|---|
| Validation `T`, `D`, `P`, `S` | **PENDING** — EOS-inclusive token estimate, documents, all heldout parts and rollover-aware shard estimate; per-pack measurement basis |
| Validation minutes / output bytes | **PENDING** — calculation with the stated rate/startup/metadata assumptions or measured replacement, including reserve |
| Elapsed job / projected overlap | **PENDING** — measured elapsed time and staged 1x/2x/4x MinHash projection |
| Other remaining stages / overall margin | **PENDING** — H3, dedup/apply, F2, survivor loss, ledger, train shards and any verification not already budgeted |
| Total job minutes | **PENDING** — validation included exactly once; at most **720 min** |
| Free disk / peak incremental disk | **PENDING** — include train and validation outputs, all retained intermediate/old-run files, scratch and delivery copies; bytes/GiB with explicit units |
| Gate result | **HOLD** until confirmation, actual-input budget and the job's sizing/RAM checks pass |

## Return evidence

Return the completed record with the console log, generated bundle hashes,
cleaner/output checks, sizing reports, split-specific shard counts/tokens/bytes,
validation manifest hashes, on-disk verification, inventory and reconciliation.
Keep document text, Parquet, token binaries and model files in job storage.
Independent B4 leakage verification and D4 mixing remain separate deliverables.
