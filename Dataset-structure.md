The dataset files in the `pbdl` package are essentially `.hdf5` files that follow specific conventions. An `.hdf5` file is a hierarchically structured collection of arrays (see the [official documentation](https://docs.h5py.org/en/stable/quick.html)). For `pbdl` datasets, the hierarchy is kept simple: there is a single group, `sim/`, which contains all simulations (NumPy arrays). These arrays are named by concatenating `sim` with an incremental index.

Each simulation array has the shape `(frame, field, spatial dims...)`.

The `.hdf5` format also supports attaching data to arrays, which is used in pbdl datasets to store **metadata** and **constants**:
- The metadata is **attached to `sims/` group** and can contain all key-value pairs that can be formatted in JSON; however, the following attributes are required as a minimum
  - `PDE`: Which type of PDE is represented by the dataset?
  - `Field Scheme`: Contains information about the types of physical fields represented as a string, such as `VVdp`. Consecutive identical letters indicate that the physical field comprises the corresponding indices (e.g., velocity x and velocity y form a vector field due to two consecutive `V`s, while density and pressure are scalar fields). This information determines how [normalization](Normalization) is applied: for vector fields, the vector norm is applied before calculating the standard deviation.
  - `Fields`: List of field identifiers.
  - `Constants`: List of constant identifiers.
  - `Dt`: Time delta between simulation frames.
- Metadata attributes that are not required but recommended are:
  - `Field Desc` and `Const Desc`: Description of the fields/constants in a short sentence. For global datasets, this information is used for the presentation in the [dataset gallery](https://pfistse.github.io/dataset-gallery/).
- Constants are **attached to the corresponding simulation** (e.g. `sims/sim0`). For each constant listed in the group attribute `Constants` there must be a corresponding attribute attached to each simulation.

The following code shows how the random dataset for the unit tests is created:

```python
import numpy as np
import h5py
import os

meta_all = {
    "PDE": "The Everything Formula",
    "Fields Scheme": "aBBc",
    "Fields": ["Field1", "Field2a", "Field2b", "Field3"],
    "Constants": ["Const1"],
    "Dt": 0.01,
}

with h5py.File("tests/datasets/random.hdf5", "w") as f:

    # create 3 simulations
    for i in range(3):
        # create random array with 1000 frames, 4 fields, and 128 x 64 frames
        data = np.random.random((1000, 4, 128, 64))

        # create hdf5 dataset
        sim = f.create_dataset("sims/sim" + str(i), data=data)

        # attach constant to simulation
        sim.attrs["Const1"] = np.random.random()

    # attach metadata to group
    for key, value in meta_all.items():
        f["sims/"].attrs[key] = value
```

