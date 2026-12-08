# Trivial-Node Reduction

Use `reduce_trivial_nodes` to remove pass-through buses without aggregating
loads or changing the representation of incompatible branches.

```python
from gdm.systems.distribution import DistributionSystem
from gdm.systems.distribution.model_reduction import reduce_trivial_nodes

system = DistributionSystem.from_json("system.json")
reduced = reduce_trivial_nodes(system, name="without_trivial_nodes")
print("buses:", system.get_undirected_graph().number_of_nodes(),
      "->", reduced.get_undirected_graph().number_of_nodes())
```

`dist_system` is required. `name` is optional and defaults to the input
system's name. The reducer deep-copies the input and requires one voltage
source to identify the source bus.

## Eligibility and result

A bus can be removed when:

- It is not the source bus, has graph degree two, and has no attached
  non-branch component.
- Its two incident branches are `MatrixImpedanceBranch` instances with the
  same phases, construction, ampacity, and resistance, reactance and
  capacitance matrices. Numeric comparisons use `rtol=1e-6`.

Compatible consecutive branches are merged. The resulting length is their
sum, equipment is taken from the first merged branch, and its `in_service`
value is the logical AND of the merged branches' values. The reducer does not
filter branches by service status before selecting them. Transformers,
switches, incompatible line types, and buses with attached assets prevent
the corresponding merge.

The output is cleaned of unreferenced distribution equipment. Review
supplemental attributes and time series associated with removed buses or
branches before using this reducer: eligibility does not explicitly protect
them, and their retention is not guaranteed. Compare connectivity and
service status in the output.
