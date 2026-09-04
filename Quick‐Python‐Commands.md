## Count land and water cells from `landmask`

```bash
python - <<'PY'
from netCDF4 import Dataset
import numpy as np

f = Dataset("conus12km.invariant.nc_L65_GFS")
landmask = np.asarray(f.variables["landmask"][:])

print("Land :", np.sum(landmask == 1))
print("Water:", np.sum(landmask == 0))
print("Total:", landmask.size)

f.close()
PY