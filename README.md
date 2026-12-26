# Supplementary file 2. Code and outputs

Minimax-regret day-ahead battery scheduling of a renewable microgrid under electricity tariff uncertainty

- `tariff_robust_scheduling_v3.ipynb`: the analysis notebook. Open it in Google Colab or Jupyter and run all cells; no GPU is needed.
- `tariff_robust_scheduling_results.zip`: the outputs of one complete run of that notebook (tables, schedules, figures, configuration).

Input data: Open Power System Data, time-series package, version 2020-10-06 (https://doi.org/10.25832/time_series/2020-10-06), file `time_series_60min_singleindex.csv`. The notebook downloads it. No synthetic data are used for the electricity series.

The outputs were produced on 26 December 2026 with Python 3.13, NumPy 2.5.3, pandas 3.0.5 and SciPy 1.18.1.

The copy of the public input file that the notebook stores in its results archive was removed from this archive to keep it small; the notebook downloads it again.


Added on 26 December 2026: Section 6.7 and Table 6 (throughput-limited RTP-optimised schedules): the last notebook cell; its two tables are in `additional_results/`. This run was made in the assistant's workspace, not in Colab.


Panel revision, 26 December 2026: notebook `tariff_robust_scheduling_v3.ipynb` adds cell 16 (CPP-optimised schedule) and cell 17 (Sections 6.8-6.10: all complete days, tie-break rule, minimax in pounds, wear-cost sweep, three-tariff set, forecast-built schedules). Their tables are in `additional_results/`. Workspace run.


Repository: https://github.com/ajaffi1-png/TariffFlex-uncertainty
