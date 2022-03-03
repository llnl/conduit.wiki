helper to convert a bov (bof) file to a mesh bp uniform mesh
```
import conduit
import conduit.blueprint
import conduit.relay
import numpy as np

def bov_to_blueprint(fname):
    res = conduit.Node()
    ls = open(fname).readlines()
    res["coordsets/coords/type"] = "uniform";
    dinfo = conduit.Node()
    # parse meta data lines
    for l in ls:
        if not l.strip() == "" and not l.strip().startswith("#"):
            key, val = l.strip().split(":") 
            print(key,val)
            # entries we care about:
            if key == "DATA FILE":
                # read data
                pass
            elif key == "DATA SIZE":
                # shape of grid
                vals = [ int(v) for v in val.split()]
                res["coordsets/coords/dims/i"] = vals[0]
                dinfo["npts"] = vals[0]
                dinfo["neles"] = vals[0]-1
                if len(vals) > 1:
                    res["coordsets/coords/dims/j"] = vals[1]
                    dinfo["npts"]  *= vals[1]
                    dinfo["neles"] *= vals[1]-1
                if len(vals) > 2:
                    res["coordsets/coords/dims/k"] = vals[2]
                    dinfo["npts"]  *= vals[2]
                    dinfo["neles"] *= vals[2]-1
            elif key == "BRICK ORIGIN":
                # where we start in space
                vals = [ float(v) for v in val.split()]
                res["coordsets/coords/origin/x"] = vals[0]
                if len(vals) > 1:
                    res["coordsets/coords/origin/y"] = vals[1]
                if len(vals) > 2:
                    res["coordsets/coords/origin/z"] = vals[2]
            elif key == "BRICK SIZE":
                # use to get dx,dy,dz
                # note, this assumes that DATA SIZE
                # is presented before we parse this info
                vals = [ float(v) for v in val.split()]
                res["coordsets/coords/spacing/dx"] = vals[0]/ float(res["coordsets/coords/dims/i"]-1)
                if len(vals) > 1:
                    res["coordsets/coords/spacing/dy"]= vals[1]/ float(res["coordsets/coords/dims/j"]-1)
                if len(vals) > 2:
                    res["coordsets/coords/spacing/dz"]= vals[2]/ float(res["coordsets/coords/dims/k"]-1)
            elif key == "DATA_FILE":
                dinfo["file"] = val.strip()
            elif key == "DATA FORMAT":
                dinfo["format"] = val.strip().lower()
            elif key == "VARIABLE":
                if val.count('"') > 0:
                    val = val.replace('"','')
                if val.count('/') > 0:
                    val = val[val.find("/"):]
                dinfo["name"] = val
    # describe our topo
    res["topologies/topo/type"] = "uniform"
    res["topologies/topo/coordset"] = "coords"
    # now read the data and create a field
    np_dtype = np.float64
    if dinfo["format"] == "floats":
        np_dtype = np.float32
    val_array =np.fromfile(dinfo["file"],np_dtype)
    n_field = res["fields"][dinfo["name"]]
    n_field["association"]="vertex"
    n_field["topology"]="topo"
    n_field["values"]= val_array
    info = conduit.Node()
    if not conduit.blueprint.mesh.verify(res,info):
        print("Mesh Verify Failed!")
        print(info.to_yaml())
    return res
```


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