To test local fitgrid builds (instructions specific to MKGPU)

1. activate your fitgrid development conda env, e.g., `fitgrid_compat` in this example.  

2. From the top of the fitgrid source tree , do this. Note `fitgrid.tar.bz2` is an example, the real file should have a version number

```bash
conda-build -c kutaslab conda
mkdir conda_build
cd conda_build
mkdir linux-64
cp  -r ~/.conda/envs/fitgrid_compat/conda-bld/linux-64 .
conda convert --platform all linux-64/fitgrid.tar.bz2

# DEPRECATED These are for manual upload to Anaconda ... follow the version release recipe instead
# anaconda login
# anaconda upload -i -u kutaslab ./**/*.tar.bz2
# anaconda logout
# #Having modified proxy settings (e.g. in Firefox) might interfere with the upload, revert them temporarily.
```
