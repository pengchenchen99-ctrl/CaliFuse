# CaliFuse: code, results and supplement

Reproducibility package for "CaliFuse: Calibrate-then-Fuse Change Detection over Heterogeneous Distributed Data Streams".
`supplement.pdf` holds the choices fixed before evaluation, all protocol variants and implementation details.

## Section S8 reproducibility

Download and extract [CaliFuse.zip](https://github.com/pengchenchen99-ctrl/CaliFuse/raw/refs/heads/main/CaliFuse.zip). Run commands from the extracted CaliFuse directory.
The six experiment groups are archived in `rev_peer_review_results.json` (exp1, exp2a, exp2b, exp3, exp4, exp5). The seventh check compares one- and two-round protocols in `rev_proto_demean_results.json`. Both files are in `distributed_pilot/vldb2027/rev`.

To rerun on Linux with GCC, use a working copy because these scripts write to the archived result paths.

```bash
pip install -r requirements.txt
cd distributed_pilot/vldb2027/rev
gcc -O3 -ffp-contract=off -shared -fPIC scale_kernel.c -o scale_kernel.so -lm
python rev_peer_review.py all
python rev_proto_demean.py
```

## Quick check (no data download; about 5 minutes on two cores, almost all of it the last line)

```
pip install -r requirements.txt
cd distributed_pilot/vldb2027/paper
python make_paper_tables.py           # table rows, from the archived results
python figs/make_paper_figs.py        # all figures, from the archived results
cd ../..
SMOKE=1 NPROC=2 python califuse_sweep.py     # small simulation, writes califuse_sweep_results_SMOKE.json
```

Python 3.11 and NumPy 2.4.6 produced the archived results. For Windows the kernel's build command is in the header of `scale_kernel.c`. On Windows PowerShell set variables with `$env:SMOKE=1`.
Scripts overwrite the result file named in the table below: copy the archived file first if you want to compare.

## What produces what (run in `distributed_pilot/` unless a path is given)

| Paper | Script | Result file | Time |
|---|---|---|---|
| Table 3, 4, Fig. 2, Fig. 4, Sec. 5.2-5.5, ablation (supplement) | `OUT_TAG=_v4 SKIP_P1E4=1 python califuse_sweep.py` | `califuse_sweep_results_v4.json` | hours, `NPROC` processes |
| Table 4, row p=10^4 | `python califuse_p1e4.py` | `califuse_p1e4_results.json` | |
| Fig. 1 (right), Fig. 5, equal payload, small levels (supplement) | `python vldb2027/rev/rev_sim.py` | `vldb2027/rev/rev_sim_results.json` | 12 min, 16 processes |
| Table 5 | `python vldb2027/rev/rev_yang.py` | `vldb2027/rev/rev_yang_results.json` | 11 min, 14 processes |
| Table 6, Fig. 1 (left) | `python califuse_tep.py`, `califuse_smd.py`, `califuse_pamap2.py`, `califuse_skab.py` | `califuse_<name>_results.json` | needs data |
| Table 7 | `python vldb2027/rev/rev_smd_refresh.py` | `vldb2027/rev/rev_smd_refresh_results.json` | 1 min, needs SMD |
| Table 8 | `python vldb2027/bench/bench_cost.py` | `vldb2027/bench/bench_cost_results.json` | |
| Table 9 | `python vldb2027/proto/califuse_proto.py syn` (or `smd`) | `vldb2027/proto/proto_results_*.json` | 20 min (3 min) |
| Fig. 6a, Sec. 5.11 | in `vldb2027/rev/`: `gcc -O3 -march=x86-64-v3 -ffp-contract=off -shared -fPIC scale_kernel.c -o scale_kernel.so`, then `python rev_scale_raw.py gen`, `python rev_scale_raw.py eval` | `rev_scale_raw_results.json` | 27 min on 20 threads, then 1 min; `SMOKE=1` for a 1-minute version |
| Fig. 6b, Sec. 5.11 | `python rev_monitor.py` (needs the `gen` output), `python rev_monitor_smd.py` (needs SMD) | `rev_monitor_results.json`, `rev_monitor_smd_results.json` | 1 min each |
| Sec. 5.11, database | `PGHOST=.. PGPORT=.. PGUSER=.. PGDATABASE=.. python rev_sql.py` | `rev_sql_results.json` | 5 min, needs a PostgreSQL server and `psql`, 4 GB of disk |
| Supplement S5 | `python vldb2027/rev/rev_scale_nodes.py` | `vldb2027/rev/rev_scale_nodes_results.json` | 1 min, 2 processes |
| Sec. 4.2-4.4 | `prop4_check.py`, `prop4_finite.py`, `prop5_thresholds.py`, `prop5_exact.py`, `prop5_check.py` | `prop*_results.json` | |
| Sec. 5.12, supplement S1 | `califuse_corr_sim.py`, `califuse_rhoswitch_sim.py` | `califuse_*_sim_results.json` | 20-30 min each |

## Data (public; not redistributed here)

Place the folders next to `distributed_pilot/`:

| Folder | Content | Source |
|---|---|---|
| `data_tep/` | `TEP_FaultFree_Training.RData`, `TEP_FaultFree_Testing.RData`, `TEP_Faulty_Testing.RData` | Harvard Dataverse, doi:10.7910/DVN/6C3JR1 |
| `data_smd/ServerMachineDataset/` | `train/`, `test/`, `test_label/` | github.com/NetManAIOps/OmniAnomaly |
| `data_skab/` | `anomaly-free/`, `valve1/`, `valve2/`, `other/` | github.com/waico/SKAB |
| `PAMAP2_Dataset/Protocol/` | `subject101.dat` to `subject106.dat` | UCI Machine Learning Repository, PAMAP2 Physical Activity Monitoring |

## Names used in the code

| Code | Paper |
|---|---|
| `califuse_adapt_h3`, `hmp_h3` | the Adapt and HMP branches of CaliFuse; rule R0 picks one from (m2, K, alpha) |
| `fuse_then_cal`, `mei_sum_h3`, `vote1bit_h3` | fuse-then-calibrate, SUM, 1-bit vote |
| `califuse_fisher`, `califuse_bonf`, `califuse_cauchy` | Fisher-chi2, min-p, ACAT with analytic thresholds |
| `cfS_*`, `cfC_*` | energy score, combined score |
| `shared_rankref` | shared reference |
