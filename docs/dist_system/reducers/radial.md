# Radial Network Reduction

Use `reduce_to_radial_network` to break closed electrical loops before a
source-rooted radial analysis or another reducer that rejects loops. This
changes switch positions; it is not appropriate when the original switching
configuration must remain unchanged.

```python
from gdm.systems.distribution import DistributionSystem
from gdm.systems.distribution.model_reduction import reduce_to_radial_network

system = DistributionSystem.from_json("system.json")
radial = reduce_to_radial_network(system, name="radial")
print("radial buses:", radial.get_undirected_graph().number_of_nodes())
```

## Algorithm

The reducer copies the system, builds a graph of closed connections, and
repeatedly processes a deterministically selected cycle:

1. If the cycle contains a switch, open the lexicographically first switch
   by name, setting all its conductors open.
2. Otherwise, select the shortest branch on the cycle, breaking length ties
   by name, and replace it with an open matrix-impedance switch.
3. Repeat until no closed cycle remains.

Open switches remain physical connections in the undirected graph. Therefore
`get_undirected_graph()` can still show loops; radiality concerns the graph
with open switches excluded. Branches without a switch can be converted only
when they are matrix-impedance or geometry branches. Geometry conversion uses
60 Hz. Unsupported selected branch types or a cycle without an eligible
branch or switch raise `ValueError`.

## Inputs and output

- `dist_system` is the input and `name` names the returned copy.
- The reducer operates on a deep copy and does not change the input switch
  states. Existing component time series are retained by the copy; newly
  converted branches become switches, so inspect any branch-specific data
  needed by your workflow.
- Unreferenced distribution equipment is removed from the result.
- The closed-edge graph follows GDM's directed-graph convention: open
  switches are excluded, but branch `in_service` is not used as a filter.
  Check outage handling separately for your analysis.

The related directed-graph workflows require exactly one voltage source and
reach only buses connected to it through closed switches. Inspect islands and
compare switch positions before using the radial model.
