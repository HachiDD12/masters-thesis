# Figures used by the case-study draft (Chapter 4)

These are copies, so the thesis does not depend on working directories that are still changing. To regenerate, run the scripts below, then copy the PDFs here again.

| file | made by |
|---|---|
| `hit_ratio_by_stage_size.pdf`, `hit_ratio_vs_cache_size.pdf`, `speedup_vs_delta_5pct.pdf`, `speedup_vs_delta_grid_prefix.pdf`, `localize_hit_paired_prefix.pdf` | `outline_draft/figure_scripts/outline_figures.py` (data: `graphs/thesis_variance_figures_wss_sweep/_data/`) |
| `routing_ttft_by_type.pdf` | `outline_draft/figure_scripts/routing_figure.py` (data: `routed_runs/runs/routed_wss5/` via `thesis_kb/analyses/routing_measured.py`) |
| `routing_speedup_avg_pct.pdf` (Fig 4.8), `routing_saved_per_request_pct.pdf` (review only: Yixuan's (baseline - method)/baseline), `routing_speedup_avg.pdf` (previous Fig 4.8, ratios) | `outline_draft/figure_scripts/routing_figure_per_request.py` (data: `routed_runs/runs/{prefix,blend,routed}_wss5_nodelim_samenode/`) |
| `resolve_rate_by_model.pdf` | `outline_draft/figure_scripts/resolve_rate_figure.py` (data: SWE-bench harness reports in `~/github/SWE-bench/zzz_results/`, the files `visualize_eval_mini_results.py` plotted) |
| `length_distribution.pdf` | `outline_draft/figure_scripts/length_distribution_540.py` (the 540 requests analyzed; same plotting code as `graphs/thesis_variance_figures_wss_sweep/wss5/thesis/`) |
