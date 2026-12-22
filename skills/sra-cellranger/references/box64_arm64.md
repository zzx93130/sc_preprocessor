# Cell Ranger ARC on ARM64 with Box64

**Experimental.** On Huawei Cloud ARM64, Box64 0.4.5 accelerated alignment in
Cell Ranger ARC 2.2.0. The Box64-only `cellranger-arc testrun` failed at
`COMPUTE_DIFFERENTIAL_ATAC`. The completed GSE241468 pilot (FN4) used both
QEMU and Box64. It cannot establish end-to-end Box64 compatibility.

## What the benchmarks show

We timed ARC `align_atac_reads` on the same 3,000 FN4 read pairs with four
threads per process. The two emulators ran concurrently in each trial.

| Emulator | Trial 1 | Trial 2 | Mean |
| --- | ---: | ---: | ---: |
| QEMU | 127.10 s | 130.30 s | 128.70 s |
| Box64 | 11.03 s | 11.63 s | 11.33 s |

Box64 was **11.4× faster for this alignment test**. Summary statistics matched.
Comparing decompressed records while ignoring order and retaining duplicate
counts found zero unmatched records. Two small trials cannot predict total
donor runtime. Track read pairs per second, completed chunks and elapsed time
per stage alongside CPU utilization.

Two RNA checks (60,653 and 18,311 primary reads) yielded matching decoded
mapped and unmapped records and UMI counts across emulators. The annotation
`num_reads` counters differed (18,008 vs 18,007 and 5,455 vs 5,427). The
cause remains open. Agreement between emulators alone cannot demonstrate
equivalence to native x86-64 results.

## Keep emulator settings local to each executable

Use an isolated ARC installation and retain the original binaries. In the
trial, wrappers launched the corresponding x86-64 executable directly with
`exec "$BOX64" "$target" "$@"`. Keep native ARM helpers native. Verify the
actual emulator for nested workers with `readlink /proc/<pid>/exe` because
the command line can show only the guest executable. Disable fallback to
QEMU when validating a Box64-only run.

These settings describe the tested configuration. Recheck them after upgrades.

| Process | Observed behavior and settings |
| --- | --- |
| Martian Go tools (`mrp`, `mrjob`, `mro`) | Dynamic recompilation caused crashes. Use the Box64 interpreter with `BOX64_DYNAREC=0`, `GOMAXPROCS=2` and `GODEBUG=asyncpreemptoff=1,cpu.all=off`. Test real stage launches as well as `--version`. |
| Rust alignment workers | Unset inherited `GODEBUG` and `GOMAXPROCS`. Restore `BOX64_DYNAREC=1` and set `BOX64_DYNAREC_STRONGMEM=1`. |
| Bundled Python 3.12 | Clear the Go settings here too. The trial used the environment below. |

```sh
export BOX64_DYNAREC=1 BOX64_DYNAREC_STRONGMEM=3 BOX64_DYNAREC_SAFEFLAGS=2
export BOX64_DYNAREC_FASTNAN=0 BOX64_DYNAREC_FASTROUND=0
export KMP_AFFINITY=disabled OPENBLAS_NUM_THREADS=1
```

Set `BOX64_LD_LIBRARY_PATH` to the guest's `lib/x86_64-linux-gnu` and
`usr/lib/x86_64-linux-gnu` directories. For Python, put ARC's
`external/anaconda/lib` first. Missing `lzma_easy_buffer_encode` in pysam,
`sqlite3_db_config` in SQLite and OpenMP lock symbols in scikit-learn led
us to select guest libraries explicitly. The Python wrapper used

```sh
export BOX64_EMULATED_LIBS=libgomp.so.1:libomp.so:libiomp5.so:libsqlite3.so.0:libssh2.so.1:liblzma.so.5:libcrypto.so.3:libssl.so.3:libblas.so.3:libcblas.so.3:liblapack.so.3:libopenblas.so.0
```

## Tracing two MKL failures

1. In the isolated copy, serial x86-64 OpenBLAS supplied the BLAS, CBLAS
   and LAPACK interfaces. A NumPy determinant succeeded, yet KMeans still
   triggered Intel MKL. Never alias an MKL library name directly to OpenBLAS.
2. The Python process's loaded libraries implicated NumExpr. Removing it
   broke `cellranger.wrapped_tables`. Replacing it with the same-version
   NumExpr 2.10.1 CPython 3.12 x86-64 manylinux wheel restored
   `DETECT_JOINT_CELL_BARCODES`. We verified with `readelf -d` that the
   replacement extension had no direct MKL dependency.
3. During differential ATAC analysis for cluster 1, `_errors` reported exit
   status 2. The worker's `_stdout` showed
   `Intel MKL FATAL ERROR: Cannot load libmkl_core.so.2.`
   The dependency that requested MKL at this stage remains unidentified.

## Before releasing a donor queue

- Reproduce the failing operation with the worker's Python executable and
  environment. Read `_stdout`, `_stderr`, `_errors` and `_log` together.
  Compare `readelf -d` on candidate extensions with `/proc/<pid>/maps` from
  the live worker to catch indirect and runtime library loads.
- Preserve prior checkpoints for diagnosis. After changing wrappers or
  libraries, run a fresh ARC test in a new directory so earlier stages
  cannot be reused. Require successful exit and verify expected outputs.
  Tie any success marker to the tested versions and configuration. Surface
  a failed test to the queue supervisor so a waiting process is distinguishable
  from an active count.
- Run a representative paired RNA and ATAC sample against a native x86-64
  baseline with identical inputs and reference. Compare barcode calls,
  RNA UMI matrices, ATAC fragments, peak matrices and QC metrics. Investigate
  discrepancies before scaling up.
