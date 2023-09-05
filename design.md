### Preface/History 
The purpose is to continue the operational support in the NWS of sea ice drift guidance, begun in 1978 by [Ed O'Lenic](https://github.com/rgrumbine/drift_olenic) and updated/extended 1997-2023 by [Robert Grumbine](https://github.com/NOAA-EMC/drift_grumbine).

These models take in a list of points (latitude-longitude locations) and then provide forecasters guidance on where a surface drifter will be in 1-16 days in terms of drift distance and direction. These were all 'drift rule' models, ice drift being some simple function of atmospheric conditions (only)

### Design Of the New Sea Ice Drift Model/Module
The intent here is to preserve the old capabilities while moving to using a sea ice model for the ice motions.

The new code should:
* Run offline (reading in model output from, e.g. CICE, RTOFS, UFS-GFS, ...)
* Run inline (called as subroutines, under control from, e.g. namelist control file)
* * with minimal requirements on calling program
* * with minimal effect on run time for drifter counts up to tens of thousands
* Produce .netcdf output, CF compliant
* Be amenable to multiprocessing (particularly for inline use)
* * e.g. if a drifter crosses a domain boundary, it should either cleanly hand off, or positions set to unknown
* * I/O must proceed ok whether 1 or 1000 cores

### Timeline
* For UFS GFSv17 and UFS GEFSv12 -- delivery/availability November 2023
* For CICE (which is required before UFS can use) October 2023

### Other characteristics
* Fortran 2008 standard-compliant



