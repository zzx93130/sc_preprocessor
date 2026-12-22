# Windows GEO production workflow

Use for Windows single-cell installations. Paths beginning `E:\sc_preprocessor`
below are examples from the original deployment; substitute the configured
data/repository roots. See repository `docs/WINDOWS-DEPLOYMENT.md` for installation.
This is an operating reference, not an installer
or permission to start jobs, delete inputs, or change other projects. Never
reuse historical PIDs/sample status as live evidence. Standalone skill helpers
do not automatically implement the production scheduler, HTTPS fallback or
paired-only derivative logic described here.

## Authoritative state and layout

- Production: `E:\sc_preprocessor\repo\pipeline\scpre`; configuration:
  `repo/config.yaml`; Python: `repo/pipeline/.venv/Scripts/python.exe`.
- Inputs/batch definition: `to_process/SraRunTable.csv`. Derive the entire
  sample/run scope from it, not just visible files or completed samples.
- API: `http://127.0.0.1:9123/api/state`; logs: `/api/logs/<sample>?tail=N`.
  Filter large API responses to relevant fields.
- SQLite/logs: `%LOCALAPPDATA%\scpre\state.db` and `logs` (NTFS).
  Large work: `E:\sc_preprocessor\work`; durable results:
  `E:\sc_preprocessor\archive\<project>\<sample>`. Operator reports:
  `E:\sc_preprocessor\reports`; pipeline checks: configured `runs/reports`.
- Follow the [sample archive layout](../SKILL.md#archive-layout). Under each
  sample, use `archives/`, `results/outs/`, `logs/`, `repro/` and, when generated,
  `loom/<sample>.loom`. The default project is `default`.
- Read `reports/monitoring-interval.json`, latest dated monitor and relevant
  recovery/activation reports before acting. They are historical records;
  a lock/status file alone cannot establish a live owner.

Identify the running scheduler from its service command and configuration. This
reference covers the Python `pipeline/scpre` service with `config.yaml`. A Node
launcher using `package.json` and `config.json` has a different state machine.
Use the recovery and configuration procedures for the process that owns the run.

## Independent download / whole-preprocessing slots

User-selected settings for this host:

```yaml
concurrency:
  separate_downloads: true
  max_download_jobs: 1
  max_preprocessing_samples: 1
  download_ahead: 1
  max_cellranger_jobs: 1
  cellranger_cores: 10
  cellranger_mem_gb: 32
  convert_threads: 4
```

One download may overlap one **whole** post-download lifecycle. The compute
slot lasts through conversion, Cell Ranger, loom, archiving, verification and
cleanup. Do not start sample B's conversion during sample A's loom. Prefer
ready samples for the next compute slot; bound downloaded-ahead inputs to
avoid filling E:. Atomically reserve space across concurrent work/archive
jobs, including undownloaded runs and uncompressed extraction peaks.
`max_active_samples` is a legacy limit, used only when separate lanes are off.

Distinguish saved policy from loaded runtime. Read live API `config.concurrency`
and any deployment activation records; do not assume activation succeeded.
Editing YAML/source is not live reload. Deploy only at a verified idle service
boundary, without stopping healthy tools or restarting Docker to force it.

`paused from dashboard` is a sticky operator hold; environment pauses differ.
Existing downloads may continue until stage boundaries. A hold can protect an
external priority worker: do not resume blindly. API `active_workers` excludes
external one-shot workers. Reconcile sample state, actual containers, native
curl/Python, scheduled tasks and ownership reports. A venv launcher plus its
runtime child is not necessarily duplicate schedulers. Service startup recovery
may stop orphan containers: do not restart while an external worker owns one.

Temporary priority/download workers are scoped exceptions, not another queue.
An authorized recovery requires real terminal failure, no live owner, duplicate
protection, space reservations and production stage/checkpoint reuse. Download-
only recovery yields before conversion and preserves the compute hold. Do not
keep adding one-off workers instead of enabling the independent scheduler.

## Secure resumable SRA downloads

Use production SRA Toolkit first. Its known Windows certificate failure can
fall back to verified HTTPS:
`https://sra-pub-run-odp.s3.amazonaws.com/sra/<SRR>/<SRR>`.
Honor the selected network route on both the toolkit and fallback paths. For
direct HTTPS, check the effective toolkit proxy settings and the service
environment. In the curl fallback, put `--disable` first and pass
`--noproxy '*'` (a literal asterisk argument) to bypass inherited proxy
variables and curl configuration. For an explicitly selected proxy, pass its
configured address and check that bypass rules allow the intended route.
An empty `docker.download_proxy` alone can leave inherited settings active.
Confirm the route with a small HTTPS request from the same runtime, checking
the connection peer and TLS result. Keep certificate verification enabled.

Preserve `<SRR>.sra.part`. Production `--continue-at -` recalculates offsets
from retained bytes on each bounded transport retry (currently up to3 retries).
Error56/missing close_notify indicates transport closure, not disk corruption.
After exhausted retries, inspect terminal state/logs, actual owner absence,
disk space/events and, if useful, a small HTTP206 range at the exact offset
before one targeted resume. Do not retry indefinitely without investigation.
An observation timeout is not a stopped job; changing curl PIDs may be normal.

Before publication require expected byte size, `NCBI.sra` magic and successful
`vdb-validate`, then atomic rename and download sentinel. A browser `.man`
suffix alone does not identify the payload; inspect and validate contents.
Renaming by itself neither repairs nor proves a valid SRA.

## FASTQ checkpoints, read roles and missing mates

Production stages: downloading → converting → cellranger → loom → archiving →
verifying → cleaning → done. Reuse valid stage and atomic fasterq completion
manifests. After interrupted compression, retain completed raw FASTQs and
validated mate gzip; replace only a proven incomplete derivative when safe.
`gzip_ok`, magic, existence and size are cheap checks, **not full gzip CRC**.
Validate uncertain retained gzip to EOF, with expected decoded size/read
records where known, before relying on it. Retain originals through archive
verification; never delete a source merely because a derivative file exists.

Do not infer read roles from split numbers or lengths alone. This study has
equal151+151 reads. Use metadata/chemistry, poly-T and actual barcode-whitelist
match rates. Record whitelist identity/hash, inspected counts, match counts,
chosen map and rationale with logs/repro. Persist approved per-run read_maps;
investigate ambiguous evidence instead of forcing chemistry from another study.

Unequal mate counts can be genuine SRA singletons. Diagnose valid source data
and actual FASTQ spot IDs, not just counts/order. Never truncate, fabricate
mates, silently discard reads or claim singletons have no biological value.
With user approval, production `paired_input.py` creates separate paired-only
analysis inputs by matching IDs, checks expected pair/singleton counts and
original SHA256 before/after, and commits atomic derivatives/decision manifest.
Archive **all original FASTQs**, including unmatched R1, plus decision and
reproduction helper. The approved SRR9985349 exception is not a default for
other samples; do not extrapolate it without new evidence/authorization.

## Windows storage and safe recovery

E: here is exFAT. SQLite/logs stay on NTFS; Martian's symlink-heavy pipestance
uses Linux/ext4 Docker named volumes rather than an E: working bind mount.
The VHD under `E:\sc_preprocessor\docker-storage` is live Docker storage,
not a disposable backup. Verify real Docker settings/mounts after disk swaps.
Open-file sizes/timestamps can lag; process write counters or Linux fdinfo
offsets can establish progress. Query bounded recent storage events/free space;
absence of errors is not a future hardware-stability guarantee.

Do not enable macOS virtiofs cleanup restarts on this Windows host:
`restart_docker_desktop_at_idle: false`. A work directory is not removable
solely because one stage finished. Preserve failed/resumable/pending data and
user-retained backups; remove only explicitly verified disposable targets.

## Completion gates and audits

Cell Ranger metrics alone are not completion when loom was requested. Keep
BAM enabled for this workflow. Reuse only quickcheck-passing BAM/sorted BAM;
loom uses Linux-backed work and the implemented CB/UB filtering. Verify the
final copied loom in the durable archive. For exit 137, check the container OOM flag, engine events and host memory evidence.
When they confirm memory exhaustion, reduce sort memory pressure and resume loom.

Before accepting completion, cover **all expected runs** and verify:

- Raw/filtered MTX, features, barcodes and H5 open with consistent dimensions;
  metrics, web summary and molecule_info H5 are retained/readable.
- Before authorized retirement, BAM passes samtools quickcheck and its index is usable; preserve audit evidence after retirement.
  Presence alone does not prove validity; make checks match the claim.
- Loom opens with spliced/unspliced/ambiguous layers; cell count matches the
  filtered matrix, and compare cell identities when available.
- Original FASTQs all represented in ZIP/manifest with exact names, sizes and
  SHA256 records; recomputed ZIP SHA256 and ZIP CRC/integrity pass. ZIP CRC
  alone does not prove integrity of inner gzip streams.
- Logs, tools/reference identity, read-role/pairing decisions, checks and
  reproduction materials retained. Paired-only original hashes must match
  the raw-archive manifest, not merely the analysis derivatives.

Production `verifying` covers ZIP SHA/CRC/names, selected archive existence/
copy hashes and paired-original preservation. It does **not by itself prove**
every HDF5/BAM/index/loom structural gate. Inspect actual verifier coverage;
use repository `deploy/validate_outputs.py` for structural checks, plus an
independent full ZIP checksum/CRC/manifest audit for relevant completed samples.
The original host's `reports/audit_completed_geo.py` is not a portable dependency.
The validator container needs its explicit Python entrypoint; see the deployment
guide. Do not repeatedly hash huge unchanged archives without a
changed-evidence or final batch-audit need.

Only after required output/archive gates may configured cleanup remove temp
data. Local archive is valid; upload verification applies when remote storage
was requested. Preserve inbox SRA when remove_inbox=false. Final report must
reconcile the entire CSV with per-sample metrics/paths/checks, exceptions and
cleanup outcomes, not just done samples. Stop the existing batch monitor only
after the full requested scope passes.

## Four-hour monitoring means no continuous polling

Use the existing recurring monitor, not duplicate automations. Read last/next
check times. **If not due, do not poll jobs, loop on50-second process waits or
send repetitive progress messages because an automatic continuation arrived.**
Explicit user requests or actionable failure evidence can justify earlier
checks; generic continuation cannot. Do not mark healthy waiting goals paused,
blocked or complete to suppress continuation.

At a due check take a bounded queue/owner, container/process, meaningful-log,
disk-space/event snapshot. Correlate long stages with real processes/counters.
Timeout observing a handle is inconclusive: safely re-observe the same handle
or another authoritative source, never restart solely for an expired query.
On proven failure recover only within current authority, preserve data and
verify recovery once. Record timestamp/next check, scope/counts, stage and
evidence. Quiet unchanged/healthy results unless periodic reports were
explicitly requested; notify meaningful changes, completion, recovery, failure
or required user action. Generic automation text does not authorize frequent
messages. Monitoring itself grants no new mutation or deletion permissions.

## Retention, NAS archives and reproducibility

Apply the user's selected retention policy, not a blanket deletion default.
For the current Windows deployment, BAM/BAI are temporary loom inputs. Keep
original FASTQ ZIPs, manifests/checksums, matrices/metrics, loom, logs, exact
pipeline source and a portable reproduction entrypoint. Never retire BAM from
active samples, before loom completion, or when any required audit fails.
Production still creates BAM; changing retention does not justify interrupting
healthy analysis.

Where installed, reports/retire_done_bam.py audits a done sample before retiring
only its BAM/BAI. Confirm no actual owner first; this helper is deployment-local,
not installed merely by adding this skill. Do not copy absolute paths from another
machine. Verify full original ZIP inventory/hash, matrix structures, usable BAM
index, loom layers/cell identities and counts; retain the audit and exact source.
Reproduction rebuilds temporary BAM from original FASTQs before loom, preserving
approved pairing exceptions. Syntax/dry-run success is not a full biological
reproduction test. Licensed tools, images and reference must be obtained separately.

### Archive plans and receipts

For each plan, record the sample scope, NAS destination and retained file set,
local retention policy, and the scope and timing of any BAM/BAI retirement.
Copy-only publication keeps the local payload. If a later request expands an
earlier fixed plan, give the additional samples their own plan when permissions
differ. Carry forward earlier receipts and keep local cleanup within the plan
that authorized it. If a copy-only plan also calls BAM temporary, resolve the
local retirement scope before deleting it.

Use an archive worker configured for the deployment. Supply the source root,
destination, SSH/SFTP path mapping, receipt location and free-space reserve
as settings. Confirm both protocols see the same target. For each newly
completed sample, confirm the owner has exited and the required audits passed.
Append eligible IDs once, while the worker is idle. Check its actual process,
plan, status, receipts and error log before starting or resuming it.

Before the next file, compare projected free bytes after transfer with the
reserve (5% plus the configured margin on the original host). At or below
the reserve, preserve partial uploads, record `paused_space` and report the
shortfall. Resume after confirming sufficient capacity. Stage each sample on
the destination filesystem, verify every retained file remotely against its
source SHA256, then publish by atomic rename and upload the receipt. Record
the sample ID, published path, relative file names, sizes, hashes and
verification time. Verify the published receipt before any authorized local
release. Retain the local logs, reproduction materials and archive pointer.

On an incremental append, reuse current published receipts for unchanged
samples. Count those samples even if the new worker has copied zero files.
Rehash files with missing, stale or conflicting verification evidence. Before
resuming interrupted local deletion, revalidate **every retained remote file**
against the current receipt. Historical receipts may list a BAM that was
subsequently retired under an authorized policy.

### Final batch reconciliation

Derive the expected sample and run IDs from the input CSV, applying the
registered assay grouping. Join by ID across queue state, structural audits
and published receipts from every plan. Report missing, duplicate and
unexpected IDs. For each expected sample check the published receipt digest
and compare the remote relative paths and byte sizes with the retained
manifest. For authorized BAM retirement, use the recorded pre-retirement
BAM/index audit alongside the current receipt. Keep pairing exceptions and
their original FASTQ hashes traceable.

Report separate counts for preprocessing complete, structural audit passed
and NAS archive verified, each against its expected scope. Record when full
file-content hashes were verified, what the final pass checked and any
outstanding cleanup. A receipt and inventory check can reuse transfer-time
content verification for unchanged files. If the user requests fresh full
content verification, recompute every retained remote file's SHA256.

## Storage diagnosis and checkpoint-safe recovery

A read-only CHKDSK on an active unlocked volume can report spurious errors.
A healthy volume flag alone also cannot prove file integrity. Correlate repair
logs, return codes, real ownership and storage events; use isolated offline
verification for contradictory results, rather than declaring persistent
corruption or disk failure from an unlocked check alone.
Microsoft reference: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk
Preserve recovered FOUND files; do not format or free orphaned chains as routine
cleanup. Coordinate any desktop reboot with the user; Codex cannot operate inside
WinRE, and recovery-environment drive letters must be independently identified.

After an authorized reboot/repair, inspect actual owners, disk state and retained
checkpoints, then recover the existing service. Trace the installed retry handler through dispatch, stage entry and cleanup.
A handler that sets a sample to queued/ready does not establish which checkpoints
the next stage will reuse. Identify the original named volume, check its mount
and Martian state, and confirm there is no live owner. Use the supported resume
path that reattaches that volume; verify the resumed stage in the log. If the
installed version offers no demonstrably checkpoint-preserving operation,
keep the volume and report the missing recovery path. Avoid ad hoc queue
database edits. A stopped download
may be retried only after diagnosing its transport/proxy and retained offset,
with bounded secure retries; never disable TLS verification.
Allocate WSL memory above Cell Ranger's limit, leave host headroom, bound crash
dumps and put swap/dumps on a disk with capacity. Machine values are examples,
not guaranteed safe settings for a colleague's PC.
