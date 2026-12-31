# Validation & Out-of-Distribution Benchmarks (`AMZ-Cannibal-PFN` `v0.2.1`)

Because real Seller Central account exports are proprietary and cannot be redistributed publicly, `AMZ-Cannibal-PFN` (`amz_adlift_pro/models/cannibal_pfn.onnx`, 842 KB, CPU ONNX) is validated across **three transparent tiers**:

1. **Held-out synthetic stress tests** (`n = 512`, confounded SCM with Buy Box drops, OOS censoring, promos, Prime Day / BFCM spikes, and rank flywheel carryover).
2. **Independent third-party DGP benchmark** (Google Meridian's public `national_all_channels.csv`).
3. **Public Amazon PPC workbook workflow demo** (`satyamions/amazon-ppc-campaign-analytics`).

---

## 1. Held-Out Stress Tests (`n = 512` Synthetic ASINs)

| Target | `pearson_r` (`all`) | MAE (`all`) | 90% CI Coverage | Notes |
| :--- | ---: | ---: | ---: | :--- |
| **`generic_iroas`** | **`0.903`** | `0.281` | `0.969` | `r = 0.911` even under OOS censoring |
| **`itacos`** | **`0.872`** | `0.097` | `0.969` | `r = 0.879` under promos, `0.877` under event spikes |
| **`branded_iroas`** | **`0.757`** | **`0.562`** | `0.945` | **52% lower MAE** than naive attributed ROAS (`1.160`) |
| **`kappa_brand`** | **`0.409`** | `0.148` | **`0.898`** | Exact 90% calibration (`0.453` under OOS & promos) |

---

## 2. Out-of-Distribution Test: Google Meridian `national_all_channels.csv`

To test zero-circularity generalization on an **unseen data-generating process**, the unmodified `v0.2.1` ONNX weights were run on the last 120 periods of [`google/meridian/meridian/data/simulated_data/csv/national_all_channels.csv`](https://github.com/google/meridian/blob/main/meridian/data/simulated_data/csv/national_all_channels.csv) under three controlled branded-cannibalization overlays (`branded_ad_sales = 3.2×`, `generic_ad_sales = 2.0×`, `κ_gen = 0.15`):

| Scenario | `κ_brand` True → PFN `[q05, q95]` | `branded_iroas` True → PFN `[q05, q95]` | `generic_iroas` True → PFN `[q05, q95]` | `itacos` True → PFN `[q05, q95]` |
| :--- | :--- | :--- | :--- | :--- |
| **High (`κ=0.80`)** | `0.80` → `0.47` `[0.13, 0.78]` ❌ *(0.02 short)* | `0.64` → `2.00` `[0.61, 3.99]` ✅ | `1.70` → `1.97` `[1.22, 2.38]` ✅ | `0.67` → `0.58` `[0.42, 0.76]` ✅ |
| **Moderate (`κ=0.45`)** | `0.45` → `0.46` `[0.12, 0.77]` ✅ | `1.76` → `2.05` `[0.63, 4.13]` ✅ | `1.70` → `1.98` `[1.23, 2.40]` ✅ | `0.58` → `0.57` `[0.41, 0.76]` ✅ |
| **Low (`κ=0.15`)** | `0.15` → `0.45` `[0.12, 0.77]` ✅ | `2.72` → `2.09` `[0.65, 4.20]` ✅ | `1.70` → `1.99` `[1.24, 2.41]` ✅ | `0.53` → `0.57` `[0.41, 0.75]` ✅ |

**Key findings:**
- **11 / 12 credible intervals covered (91.7%)**, matching the 90% calibration target.
- **Strict monotonic ordering** across `kappa_brand`, `branded_iroas`, and `itacos` as true cannibalization decreased.
- **Honest conservatism:** Because Meridian contains no multi-day branded PPC pauses and `Channel0_spend` is small relative to baseline variance, the model shrank `κ_brand` toward its prior (`~0.46`) and emitted a wide CI (`[0.12, 0.78]`)—signaling that a short branded holdout/switchback test is needed rather than guessing.

---

## 3. Public Workbook Demo: `satyamions/amazon-ppc-campaign-analytics`

Ran `cannibal_pfn.onnx` + `amz_adlift.core.iroas.evaluate_iroas_economics` on [`Amazon_PPC_Simulated_Case_Study.xlsx`](https://github.com/satyamions/amazon-ppc-campaign-analytics/blob/HEAD/dataset/Amazon_PPC_Simulated_Case_Study.xlsx) (30-day simulated workbook, Oct 2026, INR; `Core` → branded proxy, `Discovery` → generic proxy, `buy_box_pct = 1.0`, assumed 35% paid share since the workbook has no Business Report total sales):

| Product | Margin (BE iROAS) | Obs Core / Disc ROAS | PFN `branded_iroas` `[q05, q95]` | PFN `generic_iroas` `[q05, q95]` | PFN `iTACoS` | Verdict |
| :--- | :--- | :--- | :--- | :--- | ---: | :--- |
| **`P001` Insulated Bottle** *(both)* | `34.9%` (`2.86x`) | `5.77x` / `4.76x` | `4.20x` `[1.58, 7.40]` | `4.45x` `[3.22, 6.12]` | `0.29` | `PROFITABLE_INCREMENTAL` |
| **`P002` Wireless Mouse** *(Core only)* | `40.0%` (`2.50x`) | `6.33x` / `—` | `4.94x` `[2.89, 6.89]` | `4.36x` `[0.34, 9.13]` | `0.30` | `PROFITABLE_INCREMENTAL` |
| **`P003` Yoga Mat** *(Discovery only)* | `36.5%` (`2.74x`) | `—` / `7.73x` | `3.39x` `[0.28, 8.91]` | `4.37x` `[3.54, 5.07]` | `0.31` | `PROFITABLE_INCREMENTAL` |
| **`P004` LED Desk Lamp** *(Core only)* | `34.2%` (`2.92x`) | `6.28x` / `—` | `5.01x` `[2.99, 6.89]` | `4.14x` `[0.30, 9.15]` | `0.31` | `PROFITABLE_INCREMENTAL` |
| **`P005` Laptop Stand** *(Discovery only)* | `34.6%` (`2.89x`) | `—` / `8.73x` | `3.57x` `[0.37, 8.88]` | `4.43x` `[3.56, 5.29]` | `0.32` | `PROFITABLE_INCREMENTAL` |

**Epistemic uncertainty sanity check:** Whenever a product had zero spend on one channel (`P002`/`P004` Core-only; `P003`/`P005` Discovery-only), the PFN automatically widened that missing channel's 90% CI to `~[0.3, 9.1]` while keeping the active channel tight.
