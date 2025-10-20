# Your First Jones Pupil

_written by Jaren N. Ashcraft_

This tutorial walks you through how to simulate a Jones pupil using `hwo_sim`

```python
from pathlib import Path
import os
from hwo_pol.models import EAC1_Barrel_Decrease
from hwo_pol.plotting import plot_jones_3x3
from hwo_pol.conf import eac1_barrel_lens_data, barrel_lens

from poke.writing import jones_to_fits

import numpy as np
import ipdb

N_RAYS = 32 # Across the edge of the pupil, actual number of rays is N_RAYS x N_RAYS 

WAVELENGTH = 550
BANDWIDTH = 0.1
FOV = -0.07302
JONES_DIR = Path.home() / "Box/Polarization PSDD/Jones Pupils/EAC1/"

COATING_OTA = "XeLiF.json"
COATING_TCA = "ProtectedAg.json"

# Initialize the EAC Model
eac = EAC_1(
    num_rays=N_RAYS,
    fov=FOV
    wavelengths=[WAVELENGTH],
    coating=COATING_OTA,
    coating_internal=COATING_TCA,
    ending="TCA"
)

# Trace rays using Poke
eac.trace_rays()

# Compute the Jones pupil
eac.compute_jones_pupil_by_wavelength()

# Grab Jones Pupil from the rayfronts dictionary
# Jones pupil is shape N_RAYS x 3 x 3
jones_pupil_data = eac.rayfronts[WAVELENGTH].jones_pupil[-1]

# Save Jones Pupils to .FITS file
rayfront = each.rayfronts[WAVELENGTH]
jones_to_fits(rayfront, str(JONES_DIR / f"jones_pupil_{WAVELENGTH}nm"))

```