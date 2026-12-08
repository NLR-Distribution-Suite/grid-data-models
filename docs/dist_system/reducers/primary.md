# Primary Network Reduction

Use `reduce_to_primary_system` when a study needs the primary-voltage network
but not the full secondary topology. The reducer selects buses whose rated
voltage is **strictly greater than 1 kV**, then aggregates supported
single-bus equipment from removed downstream subtrees onto retained buses.
The output is a `DistributionSystem`; it is not an electrical-equivalence
calculation or a power-flow solution.

```python
from gdm.systems.distribution import DistributionSystem
from gdm.systems.distribution.model_reduction import reduce_to_primary_system

# Supply a distribution model from your own data.
system = DistributionSystem.from_json("system.json")
primary = reduce_to_primary_system(system, name="primary")
print("buses:", system.get_undirected_graph().number_of_nodes(),
      "->", primary.get_undirected_graph().number_of_nodes())
```

## Options

| Argument | Default | Meaning |
| --- | --- | --- |
| `dist_system` | required | Input distribution system. |
| `name` | required | Name of the returned system. |
| `agg_time_series` | `False` | Retain selected time series and aggregate profiles for removed assets. |
| `agg_timeseries` | `None` | Compatibility alias; when supplied it overrides `agg_time_series`. |
| `time_series_type` | `SingleTimeSeries` | Time-series class to retain and aggregate. |

For example, pass `agg_time_series=True` to request load and solar profile
aggregation. Compatible profile metadata and time axes are required; do not
assume profiles are preserved with the default. Generator time-series
aggregation is unsupported and raises an error if those profiles must be
aggregated.

## Topology and equipment

- The reducer uses a source-rooted directed network and requires exactly one
  voltage source. Closed loops are rejected; use the [radial reducer](radial.md)
  first if changing switch states is acceptable.
- Primary selection uses rated voltage, not feeder or transformer labels.
  Boundary branches and assets depend on the retained buses and subsystem
  extraction; inspect the resulting graph for your model.
- In-service loads, solar, batteries, capacitors and compatible generators are
  aggregated where applicable. Out-of-service assets are excluded from
  aggregates. This is not a general outage-preservation option; see the
  [minimal reducer](minimal-switch.md) for `retain_out_of_service`.
- Solar aggregation averages inverter apparent-power ratings rather than
  summing them. Do not assume total inverter capacity is preserved.
- Unreferenced distribution equipment is removed from the result.

After reduction, compare load and DER totals, switch states, and connectivity
against the input. A reduced model is an approximation and may not preserve
the secondary network's electrical response.
