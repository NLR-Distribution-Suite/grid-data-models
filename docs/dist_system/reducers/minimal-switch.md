# Switch-Boundary Minimal Reduction

Use `reduce_to_minimal_system_with_sw` for a reduced primary model organized
around source and switch connectivity. The function is imported from its
module, rather than the top-level reduction package:

```python
from gdm.systems.distribution import DistributionSystem
from gdm.systems.distribution.model_reduction.minimal import (
    reduce_to_minimal_system_with_sw,
)

system = DistributionSystem.from_json("system.json")
minimal = reduce_to_minimal_system_with_sw(
    system,
    reduce_series_laterals=True,
    retain_out_of_service=True,
)
print("retained buses:", minimal.get_undirected_graph().number_of_nodes())
```

## Options

| Argument | Default | Meaning |
| --- | --- | --- |
| `system` | required | Input distribution system. |
| `reduce_series_laterals` | `False` | Also merge eligible compatible series corridors. |
| `agg_time_series` | `False` | Retain the selected time-series type and aggregate supported profiles. |
| `agg_timeseries` | `None` | Compatibility alias; when supplied it overrides `agg_time_series`. |
| `time_series_type` | `SingleTimeSeries` | Time-series class to retain and aggregate. |
| `retain_out_of_service` | `False` | Retain out-of-service components individually and the buses and paths needed to keep them. |

The output system is named `minimal_system`. The reducer first performs primary
reduction, identifies the source, switch terminals and any protected outage
buses, then retains fixed corridors connecting those terminals. Removed
subtrees are assigned to a nearest retained bus using closed-graph hop count;
ties are resolved deterministically by bus name. In-service assets are
aggregated at their assigned bus. Disconnected buses without a reachable
retained bus raise `ValueError`.

During primary and switch-boundary aggregation, solar aggregation averages
inverter apparent-power ratings rather than summing them. Total inverter
capacity can therefore change, even though the optional series stage sums
inverter ratings when it combines solar assets.

Switches and their positions are important boundaries, but verify the result
against your original primary and secondary topology, particularly when
islands, open switches, or outages occur. The input's closed-edge graph
excludes open switches but does not generally filter out-of-service branches.
Use `retain_out_of_service=True` when outaged components must remain as
individual components rather than being excluded from active aggregates.
This option can retain secondary buses, transformers, paths and islands.

## Optional series reduction

With `reduce_series_laterals=True`, eligible corridors are reduced after
the switch-boundary step. Series reduction is not a separate public reducer;
its helpers live in `series.py`.

- Source buses, junctions, switches, outaged branches, protected components,
  incompatible phases or branch types, and relevant time series or
  supplemental attributes can prevent a merge. Eligible islands must have
  more than two non-junction buses with matching bus phases.
- Compatible branches must have the same type, phases, feeder and substation.
  Matrix, sequence and geometry branches are supported; geometry is converted
  to matrix form at 60 Hz with 100 ohm-m soil resistivity.
- Merged length is the sum of branch lengths, ampacity is the minimum, and
  per-unit electrical values are length-weighted. Removed intermediate assets
  move toward the endpoint nearest the source in the closed graph, measured
  in hops. This remains an approximation, not a power-flow equivalence.

## Time series and validation

With `agg_time_series=True`, load and solar profiles are aggregated when
components must be combined. Profile names and features must match apart from
`use_actual`, and time axes must be compatible. Multiplier profiles are
converted to actual values. Unsupported or mismatched profiles raise an error
when their components must be removed; profiled branches and other protected
components remain series boundaries. Generator time-series aggregation is
unsupported.

Compare load, capacitor and DER ratings, source and switch connectivity,
switch positions, and outages before and after reduction. Unreferenced
distribution equipment is removed from the result. The reducer does not
guarantee identical electrical behavior.
