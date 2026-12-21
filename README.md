# Moto-SARP — Complete Computational Results

This repository holds the full result tables for the **motorcycle share-a-ride problem
(Moto-SARP)**, a vehicle routing problem in which a fleet of motorcycles jointly serves passenger
and parcel requests within a ride-hailing system. The summary tables and figures in the paper are
aggregations of the per-instance records published here.

Herthel, A. B., Albuquerque, L., Albuquerque, L. H., Dantas, G., Subramanian, A., Hartl, R. F.
*The motorcycle share-a-ride problem.* Under review.

## Instances

Every file except the *Detour Check - Stress Test* reports the same **510 instances**, identified by the `Instance` column:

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

Every file has a single header row, and data begins on row 2. With pandas:

```python
import pandas as pd

ex = pd.read_csv("Moto-SARP complete results - Exact Methods (Detour).csv")
```

All monetary values are in **USD**, all times in **seconds**, all distances in **km**, and gaps in
percent.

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

Results of the ILS-based matheuristic HILS-Moto: one row per run, 10 runs per instance.

| Column | Meaning |
|---|---|
| `Run` | Run number (1–10) |
| `Solution Value (USD)` | Profit of the run's solution |
| `CPU Time (s)` | Running time of the run |

### `Moto-SARP complete results - Detour Check - HILS.csv`

HILS-Moto with the linear passenger detour feasibility check and with the subsequence-concatenation
check, on the 510 instances with passenger detours allowed. One row per run, 10 runs per instance
with each check; the two checks ran with different seeds, so rows are matched only by run number.

| Column | Meaning |
|---|---|
| `Run` | Run number (1–10) |
| `Linear Solution Value (USD)`, `Linear CPU Time (s)` | Profit and running time with the linear check |
| `Concat. Solution Value (USD)`, `Concat. CPU Time (s)` | Profit and running time with the concatenation check |

### `Moto-SARP complete results - Detour Check - Stress Test.csv`

The isolated experiment on the detour feasibility check: 270 single-vehicle instances without breaks,
built like the `RD` family (sizes 10 to 200), solved with intra-route neighborhoods only. Same
columns as above, without `Family`; times have 4 decimals, as most runs take milliseconds.

### `Moto-SARP complete results - Dedicated Services.csv`

The dedicated services the joint system is compared against: a parcel-only service (`PO`) for the
parcel requests and a passenger-only service (`CO`) for the passenger and mixed requests, the latter
served as passengers. Each service keeps the instance's vehicles, working days, breaks, time windows
and fares, and allows no passenger detours. Each column name starts with the service. Solutions are
the BCP optimum where it was proven, otherwise the best of the 10 HILS-Moto runs.

| Column | Meaning |
|---|---|
| `Solution Value (USD)` | Profit |
| `Revenue (USD)` | Revenue |
| `Costs (USD)` | Travel cost |
| `Served Requests` | Requests served |
| `Requests` | Requests available to the service |
| `Distance (km)` | Distance driven |
| `Empty Distance (km)` | Distance driven with an empty vehicle (deadheading) |
| `Active Riders` | Riders that serve at least one request |

### `Moto-SARP complete results - Managerial Insights (Detour).csv`
### `Moto-SARP complete results - Managerial Insights (No Detour).csv`

The joint system's solutions behind the managerial analysis, with passenger detours allowed and
forbidden. Solutions are the BCP optimum where it was proven, otherwise the best of the 10
HILS-Moto runs. `Mixed` requests carry a passenger and a parcel at the same time.

| Column | Meaning |
|---|---|
| `Solution Value (USD)` | Profit |
| `Revenue (USD)` | Revenue |
| `Costs (USD)` | Travel cost |
| `Served Passengers` / `Served Mixed` / `Served Parcels` | Requests served, by type |
| `Passenger Requests` / `Mixed Requests` / `Parcel Requests` | Requests in the instance, by type |
| `Distance (km)` | Distance driven |
| `Empty Distance (km)` | Distance driven with an empty vehicle (deadheading) |
| `Active Riders` | Riders that serve at least one request |

## Related

Benchmark instances: <https://github.com/guidantas21/moto-sarp-instances>
