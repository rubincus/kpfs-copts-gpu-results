# Results of the article, file by file

This guide maps every result of the article "Planning bridge works and cluster maintenance under overlapping disruption limits: a GPU tabu search with exact swap evaluation" and of its Supplementary material to the files of this
repository. Section, table and figure numbers are those of the article; with the prefix S, those of the
Supplementary material (Sections S1 to S12, Tables S1 to S20 and Figures S1 to S6).

## What is where

| Path | Content |
|---|---|
| `tables/` | Every results table of the article (Tables 2 to 6) and of the Supplementary material (Tables S1, S3 and S6 to S20), as CSV with the values as printed; `tables/INDEX.csv` gives the caption of each. |
| `figures/` | The data drawn in each figure of the article (Figures 1 to 3) and of the Supplementary material (Figures S1 to S6), one row per point; `figures/INDEX.csv` gives the captions. |
| `runs/` | One compressed CSV per campaign, one row per run; `runs/INDEX.csv` gives the section of the article of each campaign. |
| `solutions/` | The best solution found for each instance and the run that found it. |
| `reports/` | Per-group summaries of the campaigns, reports of the statistical analyses, table rows and the cost study of Sections 7.3 and S6. |
| `results/` | The end-to-end bound of Section 7.4 and additional checks cited in the article and in the Supplementary material. |
| `instances/`, `cluster_unsplit/` | The new instances, and the cluster windows rebuilt without split applications with their runs. |
| `scripts/verify.py` | Checks a solution file against the instances. |

`README.md` describes the columns of the solution files and of the run records.

### Table files

`tables/table_<number>_<label>.csv` holds one header line with the column titles of the table (a title that spans
several columns is repeated in each of them) and one line per printed row, with the values as printed. Bold type (the
best value of a row) is not kept, `–` stands for a value not reported, a row that only names a block of rows (for
example "Scenario 1") has a single filled cell, and an empty first cell repeats the value of the row above. Tables 1,
S2, S4 and S5 (the KPFS in the two applications, design decisions, literature and positioning) are not results and
are not included. Table 4 of the article repeats the speedups of Table S10.

### Figure files

`figures/figure_<number>_<label>.csv` holds one row per drawn point, with the columns

- `panel` (position of the panel in the figure), `panel_title`, `x_label`, `y_label`;
- `series` (the legend entry), `mark` (`plot`, `step`, `scatter`, `errorbar`, `bar`, `fill_between`, `hlines`,
  `vlines`, `axhline`, `axvline`), `colour` and `point` (order within the mark);
- `x`, `y` and `second_value` (the other edge of a band or of a segment, or the error of an error bar, written
  `low|high` when it is asymmetric);
- `x_tick`, `y_tick`: the text of the tick at that position when the axis shows categories (for example the group and
  variant of a ratio in Figure S5, or the number of items in Figure S1).

The files were recorded from the scripts that drew the published figures. Redrawn from the same data, the figures
match the published ones pixel for pixel, except for the margin of one axis in Figures 2 and S2. The lines of Figure 1
that join the projects of each trip are not recorded; they follow from the sets of `instances/bridge_programs/`.

## Measures

- Best known value of an instance: the best value of any run on it (`solutions/*_best.csv`; the run is named in
  `solutions/best_provenance.csv`). Gap to the best known value: 100 (best known − value) / best known.
- Comparison with the published results (Sections 7.1 and S5): group averages over the ten instances of each group,
  compared with the published averages of the methods of Table S4.
- Easy target (Sections 7.5 and S9): the worst final value of the full method over its ten seeds on an instance,
  which every run of the full method reaches.
- Common target (Sections 7.4 and S7): the worst final value over the 30 runs of the CPU implementation with 32
  threads, the direct port and the final kernel on an instance, which every run of the three reaches.
- Time to a target: read at the end of the epoch in which the target is reached. In the campaigns of Section 7.4,
  `traj` gives the improvement that attains the target, `traj_steps` its walker steps and `epochs` the end of the
  first epoch that reaches them; in the other GPU campaigns, the times in `traj` are already those of the end of an
  epoch.
- Speedup (Sections 7.4 and S7): ratio of the times to the common target of a pair (same instance and seed), split
  by Eq. (5) of the article into a ratio of step rates and a ratio of walker steps to the target; geometric means
  over the 50 pairs of a group.
- End-to-end bound (Sections 7.4 and S7): the speedup over the CPU implementation with 32 threads when the kernel is
  charged its largest measured preparation, 0.6 s with up to 1000 items and 1.5 s on KPFS-L, and the CPU
  implementation none. `results/e2e_bound.txt` gives, per group, the geometric means of the speedup and of this
  bound, the median times of the kernel with its preparation and of the CPU implementation, and the pairs in which
  the kernel is slower/faster end to end.
- Paired comparisons (Sections 7.4, 7.5, S9 and S10): runs with the same instance and seed; ratio of the median
  times to the target, sign test with a Holm correction, and 95% percentile bootstrap intervals from 2000 resamples
  of the pairs.
- Ablation bits (column `flags` of the run records; 0 is the full method): 1 fixed β, 2 fixed μ, 4 single controller,
  8 θ = 0, 16 no pair correction. The campaigns `abl_coop0*` run without cooperation.
- Variants of the capacity weight (`bdec_*`, Section S10, and `apps_gpu_q__*` on the applications, Sections 7.5 and
  S10.3): H holds β with the quarter confined, Q frees the quarter, X sets β = 1 for all walkers; F is the full
  method.

## Tables

| Table | File | Data behind it |
|---|---|---|
| 2. Parameters (Section 5.1) | `table_02_params.csv` | Configuration of every run of CoPTS-KPFS |
| 3. KPFS-L (Section 7.2) | `table_03_kpfsl.csv` | `runs/main_gpu60_kpfsl`, `cpu30_kpfsl`, `hexaly30_kpfsl`, `hexaly3600_kpfsl`, `highs3600_kpfsl`, `highs3600_kpfsl_b`; `solutions/kpfsl_best.csv`; `reports/tables/kpfsl_table_rows.tex` |
| 4. Speedup of the GPU kernel (Section 7.4) | `table_04_contrib.csv` | `runs/contrib_cpu32`, `contrib_port`, `contrib_gpu` (columns `traj`, `traj_steps` and `epochs`); `reports/summaries/contrib_*`; the end-to-end bound of the same section in `results/e2e_bound.txt` |
| 5. Bridge programs (Section 8.1) | `table_05_bridges.csv` | `instances/bridge_programs/`; `runs/metro_highs600` |
| 6. Maintenance windows (Section 8.2) | `table_06_cluster.csv` | `instances/cluster_windows/`; `runs/servers` (HiGHS and the CPU search) and `runs/apps_gpu__windows` (GPU search) |
| S1. Slack in the benchmark (Section S2) | `table_S1_slackbench.csv` | Best selections of `solutions/benchmark_best.csv`, on the benchmark instances of D'Ambrosio et al. (2023), which are not redistributed |
| S3. Throughput (Section S3.3) | `table_S3_throughput.csv` | Dedicated throughput runs on two benchmark instances; only the values of the table are given |
| S6. Instances (Section S4.2) | `table_S6_instances.csv` | `instances/*/MANIFEST.csv`; the benchmark of D'Ambrosio et al. (2023) |
| S7, S8. Comparison with the published results (Sections 7.1 and S5) | `table_S7_bench12.csv`, `table_S8_bench34.csv` | `runs/main_gpu30`; `reports/summaries/main_gpu30_summary.csv`; `reports/tables/tab_benchmark.tex` |
| S9. Cost of the exact step (Sections 7.3 and S6) | `table_S9_cost.csv` | `reports/evalcost/` (`report.txt` and the states of `replay/`); `runs/evalcost_e1`, `evalcost_e2`, `evalcost_e3plus` |
| S10. Speedup of the GPU kernel, step rates and runs at the best known value (Sections 7.4 and S7) | `table_S10_contrib.csv` | `runs/contrib_cpu32`, `contrib_port`, `contrib_gpu`, `contrib_rate_cpu1`, `contrib_rate_cpu8`, `contrib_rate_cpu16`, `contrib_rate_cpu24`; `reports/summaries/contrib_*` |
| S11. Slack in the ablation groups (Section S9) | `table_S11_slack.csv` | Best selections (column `items`) of `runs/abl_f0` and `abl_f0_kpfsl` |
| S12. Ablation (Sections 7.5 and S9) | `table_S12_ablation.csv` | `runs/abl_f0`, `abl_f1`, `abl_f2`, `abl_f4`, `abl_f8`, `abl_f16`, `abl_coop0` and their `_kpfsl` campaigns; `reports/summaries/abl_*` |
| S13. Pooled best-known target (Section S9.1) | `table_S13_pooled.csv` | `results/review_targets.txt` |
| S14, S15. Targets from independent seeds (Section S9.4) | `table_S14_indepseeds.csv`, `table_S15_indepratios.csv` | `results/split_targets.txt`; the ablation campaigns `runs/abl_*` |
| S16. Two parts of the capacity weight (Section S10.1) | `table_S16_twoparts.csv` | `reports/analyses/bdec_report.txt`; `runs/bdec_*` |
| S17. Excursions of the confined quarter (Section S11) | `table_S17_excursions.csv` | `results/regime_excursions.txt`, `regime_excursions_gpu.txt` |
| S18. Trips skipped by the cap (Section S12.1.1) | `table_S18_trips.csv` | Counted while the bridge programs were rebuilt from their sources; only the values of the table are given |
| S19. Programs on split and unsplit windows (Section S12.2.1) | `table_S19_splitprograms.csv` | `cluster_unsplit/eval_split_programs.json`, `eval_split_seeds.json` |
| S20. Windows without split applications (Sections 8.2 and S12.2.1) | `table_S20_unsplit.csv` | `cluster_unsplit/` |

## Figures

| Figure | File | Data behind it |
|---|---|---|
| 1. Map of two bridge programs (Section 8.1) | `figure_1_bridgemap.csv` | `instances/bridge_programs/` (metro-NYC-L4: bridges, projects and sets) and the optimal program of L4 in `runs/metro_highs600` |
| 2. Trade-offs of the bridge program (Section 8.1) | `figure_2_bridgefront.csv` | `runs/metro_frontier_lam__*` (cost of a work zone scaled by λ) and `runs/metro_frontier_k` (global bound k′); `instances/bridge_programs_lambda/` |
| 3. Cap on forced evictions (Section 8.2) | `figure_3_cap.csv` | `runs/servers__u1_cap` and `runs/apps_gpu__caps` |
| S1. Comparison with the best published averages (Sections 7.1 and S5) | `figure_S1_bench.csv` | `runs/main_gpu30`, as in Tables S7 and S8 |
| S2. Cost of the exact step against the structure (Section S6) | `figure_S2_cost.csv` | `reports/evalcost/replay/` |
| S3. Speedup of the GPU kernel (Sections 7.4 and S7) | `figure_S3_contrib.csv` | `runs/contrib_cpu32`, `contrib_port`, `contrib_gpu` (times to the target) and `contrib_rate_cpu*` (step rates) |
| S4. Gap over time on KPFS-L (Sections 7.2 and S8) | `figure_S4_kpfsl.csv` | `runs/main_gpu60_kpfsl`, `cpu30_kpfsl`, `hexaly3600_kpfsl`, `highs3600_kpfsl`, `highs3600_kpfsl_b`; `solutions/kpfsl_best.csv` |
| S5. Ablation and targeted tests (Sections 7.5, S9.2 and S9.3) | `figure_S5_ablation.csv` | `runs/abl_*` and `runs/tgt*`; `reports/analyses/targeted_report.txt`, `targeted_B2_report.txt` |
| S6. Maintenance windows (Sections 8.2 and S12.2) | `figure_S6_cluster.csv` | (a) `instances/bridge_programs/` (L5) and `instances/cluster_windows/`; (b) `runs/servers` and `runs/metro_highs600` (L5); (c) `runs/servers` and `runs/apps_gpu__windows` (U1) |

## Campaigns by section

`runs/INDEX.csv` lists every campaign with its section, number of runs, instances and seeds, median run time,
ablation flags and kernel digest.

| Section | Campaigns |
|---|---|
| 7.1 Comparison with the published results (S5) | `main_gpu30` |
| 7.2 New instances with 2000 items (S8) | `main_gpu60_kpfsl`, `gpu180_kpfsl`, `gpu360_kpfsl`, `cpu30_kpfsl`, `hexaly30_kpfsl`, `hexaly3600_kpfsl`, `highs3600_kpfsl`, `highs3600_kpfsl_b` |
| 7.3 Cost of the exact step (S6) | `evalcost_e1`, `evalcost_e2`, `evalcost_e3plus` |
| 7.4 Speedup of the GPU kernel (S7) | `contrib_*` |
| 7.5 Ablation and penalty weights (S9) | `abl_*`, `tgtA_*`, `tgtB_*`, `tgtB1_*`, `tgtB2_*` |
| S10 Adaptive and fixed penalty weights | `fixw_*`, `bdec_*`, `diag_rate` |
| 8 Engineering applications (S12) | `metro_*`, `servers`, `servers__u1_cap`, `apps_gpu__*`, `apps_gpu_q__*` |
| Preliminary, not used in the article | `camp30`, `gpu30_s123`, `gpu30_s4`, `hexaly30_s4` |

The reports of the analyses of Sections 7.5, S9 and S10 are in `reports/analyses/` (`targeted_report.txt`,
`targeted_B1_report.txt`, `targeted_B2_report.txt`, `bdec_report.txt`, `bdec_report2.txt`, `bdec_report3.txt`,
`diag_rate_report.txt` and their checks). `results/` also holds the end-to-end bound of Section 7.4
(`e2e_bound.txt`), the move test of the GPU kernel with the tie-breaking noise on (`moves_noise.txt`, Section S3.3
and Proposition S10), the enumeration check of the class reduction (`check_generalization_sorted.txt`, Theorem 2 of
the article, Theorem S1 and Remark S1), the ranges of the packed accumulators of the kernel (`accumulator_bounds.csv`,
Section S3.2) and the move test with large penalty weights (`argmax_penalty.log`).

Some reports keep the numbering of the draft in which they were written: Theorem 5 in
`results/check_generalization_sorted.txt` is Theorem 2 of the article (Theorem S1 of the Supplementary material);
Proposition 8 in `reports/analyses/targeted_B1_report.txt` and `targeted_B2_report.txt` is Proposition S7; Table 14
in `results/split_targets.txt` is Table S12; and Section 7.6 in `reports/analyses/bdec_report3.txt` is Section S10.
