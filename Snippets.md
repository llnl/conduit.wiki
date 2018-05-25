Python to create blueprint json file with a uniform mesh, readable by VisIt's Blueprint plugin. (VisIt 3.0)
```
import conduit
import conduit.blueprint
import numpy as np

ofname = "basic_uniform.root"
protocol = "json"

n = conduit.Node()
n["mesh/coordsets/coords/type"] = "uniform"
n["mesh/coordsets/coords/dims/i"] = 21
n["mesh/coordsets/coords/dims/j"] = 31
n["mesh/topologies/topo/type"] = "uniform"
n["mesh/topologies/topo/coordset"] = "coords"
n["mesh/fields/vals/association"] = "element"
n["mesh/fields/vals/topology"] = "topo"
n["mesh/fields/vals/values"] = np.linspace(0.0, 20 * 30, num=(20 * 30))

conduit.blueprint.mesh.generate_index(n["mesh"],
                                      "mesh",
                                      1,
                                      n["blueprint_index/mesh"])

n["protocol/name"] = protocol
n["protocol/version"] = "0.4.0";
n["number_of_files"] = 1;
n["number_of_trees"] = 1;
n["file_pattern"] = ofname;
n["tree_pattern"] = "/";

n.save(ofname,protocol)

```