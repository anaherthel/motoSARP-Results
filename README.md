# Moto-SARP — Complete Computational Results

This repository holds the full result tables for the **motorcycle share-a-ride problem
(Moto-SARP)**, a vehicle routing problem in which a fleet of motorcycles jointly serves passenger
and parcel requests within a ride-hailing system. The summary tables and figures in the paper are
aggregations of the per-instance records published here.

Herthel, A. B., Albuquerque, L., Albuquerque, L. H., Dantas, G., Subramanian, A., Hartl, R. F.
*The motorcycle share-a-ride problem.* Under review.

## Instances

Every file reports the same **510 instances**, identified by the `Instance` column:

| Family | Count | Name pattern | Description |
|---|---|---|---|
| `MD` | 240 | `sarp-<passengers>-<parcels>-<A\|B\|C>-<id>` | Adapted from the SARP literature |
| `RD` | 270 | `<city>_<A\|B\|C>_<requests>` | Built from real-world data for 10 cities |

The `A` / `B` / `C` suffix denotes the request-type distribution. The ten RD cities are João
Pessoa, Recife and Fortaleza (Brazil), Quito and Guayaquil (Ecuador), San José (Costa Rica), Mexico
City (Mexico), Kampala (Uganda), Santo Domingo (Dominican Republic) and Medellín (Colombia), with
points of interest drawn from OpenStreetMap.

Most files come in a **Detour** and a **No Detour** variant, corresponding to the two settings
studied in the paper: passenger trips may or may not be detoured to accommodate a parcel.

## Reading the files — important

**Three of the seven files have a two-row header** (the two *HILS* files and *Dedicated Services*).
Row 1 carries a group label that spans several columns (`Passenger Only`, `After Parameter Tuning`,
…) and row 2 carries the actual column names, so data begins on **row 3**. The two *Exact Methods*
and the two *Managerial Insights* files have a single header row and data begins on row 2.

Blank spacer columns separate the groups. With pandas:

```python
import pandas as pd

# two-row header files
df = pd.read_csv("Moto-SARP complete results - HILS-Moto (Detour).csv",
                 header=[0, 1]).dropna(axis=1, how="all")

# single-row header files
ex = pd.read_csv("Moto-SARP complete results - Exact Methods (Detour).csv")
```

All monetary values are in **USD**, all times in **seconds**, and columns named `%` are fractions
of the corresponding total (except in the *Exact Methods* files, where gaps are in percent).

## Files

### `Moto-SARP complete results - Exact Methods (Detour).csv`
### `Moto-SARP complete results - Exact Methods (No Detour).csv`

Per-instance results of the three exact approaches: the compact formulation (`F1`), the
branch-and-cut (`B&C`) and the branch-cut-and-price (`BCP`). Each column name starts with the method.
`Family` and `Size` give the instance family and number of requests.

| Column | Meaning |
|---|---|
| `Cutoff` | Profit cutoff given to the method (from the best HILS-Moto value) |
| `Root Gap (%)` | Gap of the root bound to the proven optimum; empty when there is no proven optimum or the root was not completed |
| `Root Time (s)` | Time to complete the root node (empty as above) |
| `Total Gap (%)` | Gap of the final dual bound to the best known value (`F1` and `B&C` only) |
| `Status` | `Optimal` or `Not optimal` |
| `CPU Time (s)` | Total solve time |
| `Tree Size` | Branch-and-bound nodes (`BCP`: 1 for runs that end in the root node); empty when the run did not report it |
| `Cuts` | Cuts added (`B&C`: user cuts; `BCP`: cuts added to the master) |

### `Moto-SARP complete results - HILS-Moto (Detour).csv`
### `Moto-SARP complete results - HILS No Detour.csv`

Results for the ILS-based matheuristic HILS-Moto, reported both `After Parameter Tuning` and
`Before Parameter Tuning` so the effect of the tuning procedure is reproducible.

| Column | Meaning |
|---|---|
| `Solution Value Avg (USD)` | Mean objective across runs |
| `Solution Value Best (USD)` | Best objective across runs |
| `#Best (%)` | Share of runs reaching the best-known solution |
| `CPU Time (s)` | Mean running time per run |

### `Moto-SARP complete results - Dedicated Services.csv`

The dedicated-service baselines the joint system is compared against, in two groups: `Passenger
Only` and `Parcel Only`. Each group repeats its own `Instance` column.

| Column | Meaning |
|---|---|
| `% Served Passengers` / `% Served Parcels` | Share of available requests served |
| `Solution Value (USD)` | Objective value (net revenue) |
| `Revenue Passengers (USD)` / `Revenue Parcels (USD)` | Gross revenue by request type |
| `Costs (USD)` | Routing costs |
| `% Travel Distance of ...` | Share of distance travelled serving that request type |
| `% Deadheading` | Share of distance travelled empty |

### `Moto-SARP complete results - Managerial Insights (Detour).csv`
### `Moto-SARP complete results - Managerial Insights (No Detour).csv`

Per-instance breakdown behind the operational and economic analysis, distinguishing passenger-only,
parcel-only and `Mixed` service (a passenger and a parcel carried simultaneously).

| Column | Meaning |
|---|---|
| `% Served Passengers` / `% Served Parcels` / `% Served Mixed` | Share of available requests served, by type |
| `Revenue Passengers/Parcels/Mixed (USD)` | Gross revenue by type |
| `Costs (USD)` | Routing costs |
| `% Travel Distance of Passengers/Parcels/Mixed` | Share of distance travelled serving that type |
| `% Deadheading` | Share of distance travelled empty |

## Related

Benchmark instances: <https://github.com/guidantas21/moto-sarp-instances>
