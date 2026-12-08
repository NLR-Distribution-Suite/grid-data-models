# Three-Phase Network Reduction

Use `reduce_to_three_phase_system` to retain the largest connected region of
buses carrying phases A, B and C and aggregate supported equipment on removed
downstream buses. A bus may have additional phases such as neutral. This is a
**topology selection**, not a balancing operation: it does not make phase
loads or impedances equal.

```python
from gdm.systems.distribution import DistributionSystem
from gdm.systems.distribution.model_reduction import reduce_to_three_phase_system

system = DistributionSystem.from_json("system.json")
three_phase = reduce_to_three_phase_system(
    system,
    name="three_phase",
    include_intermediate_buses=True,
)
print("retained buses:", three_phase.get_undirected_graph().number_of_nodes())
```

## Options

| Argument | Default | Meaning |
| --- | --- | --- |
| `dist_system` | required | Input distribution system. |
| `name` | required | Name of the returned system. |
| `agg_time_series` | `False` | Retain selected time series and aggregate profiles for removed assets. |
| `agg_timeseries` | `None` | Compatibility alias; when supplied it overrides `agg_time_series`. |
| `time_series_type` | `SingleTimeSeries` | Time-series class to retain and aggregate. |
| `include_intermediate_buses` | `False` | Include qualifying phase-split intermediate buses before selecting the largest connected region. |

With `include_intermediate_buses=True`, non-three-phase connected clusters
between at least two three-phase buses can be retained when clusters sharing
the same three-phase boundary collectively cover A, B and C. This helps retain
parallel single-phase representations of an otherwise three-phase corridor;
it does not retain every single-phase lateral.

## Limitations

- One voltage source is required. With the default options, closed loops
  are rejected; see [radial reduction](radial.md). Enabling intermediate buses
  permits cycles for phase-split topology, but the source-rooted subsystem
  uses a directed traversal, so verify alternate paths in the result.
- Only the largest connected candidate region is selected; other islands are
  not guaranteed to remain.
- In-service equipment on removed subtrees is aggregated where supported.
  Out-of-service assets are excluded from aggregates. Generator time-series
  aggregation is unsupported if the generator must be aggregated.
- Solar aggregation averages inverter apparent-power ratings rather than
  summing them; total inverter capacity can change.
- Time series are omitted by default. If requested, profile compatibility
  and matching time axes are required. Unreferenced distribution equipment is
  removed from the result.

Compare phase-specific load and generation as well as total power and
connectivity before using the reduced model.
