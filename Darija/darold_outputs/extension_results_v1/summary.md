# Completed exploratory extension

35 XLM-R fits completed. New sampling means alternate-view exposure, not stochastic spelling generation.
Intervals condition on fitted models and fixed gold. Test sets were previously inspected.
Nominal intervals and joint preservation criteria are not multiplicity adjusted. Centered-bootstrap p-values receive Holm adjustment across all 63 reported extension contrasts/endpoints.
The initial fitting/validation language screening is retained and has not been independently re-audited.

| Reference | Condition | Paired flip change (pp) | Native macro-F1 change (pp) | External macro-F1 change (pp) |
|---|---|---:|---:|---:|
| repeat_ce | paired_ce | -11.08 [-14.90, -7.40] | -9.07 [-11.21, -6.72] | -8.42 [-12.47, -4.21] |
| repeat_ce | half_fixed_ce | -3.38 [-5.69, -1.23] | +0.19 [-1.60, +1.83] | +2.46 [-1.27, +6.19] |
| half_fixed_ce | half_resampled_ce | -2.75 [-4.66, -0.69] | -0.41 [-2.00, +1.14] | -1.44 [-3.92, +0.97] |
| half_resampled_ce | paired_ce | -4.95 [-7.99, -2.01] | -8.85 [-10.76, -6.98] | -9.43 [-12.73, -6.21] |
| paired_ce | paired_kl | +1.27 [-0.59, +3.14] | +5.50 [+3.69, +7.25] | +2.10 [-0.38, +4.81] |
| paired_ce | paired_nce | +7.40 [+5.34, +9.51] | +4.53 [+3.10, +5.94] | +3.59 [+1.38, +5.73] |
| paired_ce | paired_kl_nce | -1.18 [-3.63, +1.37] | +8.54 [+6.43, +10.59] | +1.33 [-2.11, +4.65] |
| paired_kl | paired_kl_nce | -2.45 [-4.61, -0.05] | +3.04 [+1.43, +4.69] | -0.77 [-3.73, +2.25] |
| paired_nce | paired_kl_nce | -8.58 [-10.79, -6.32] | +4.01 [+2.50, +5.42] | -2.27 [-5.20, +0.36] |
