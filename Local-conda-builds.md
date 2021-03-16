To test local fitgrid builds

1. activate your fitgrid enviroment where conda-build is installed

2. From the top of the fitgrid source tree , do this.

```bash
conda build -c defaults -c conda-forge -c ejolly conda
```
This will build a conda package tarball named "fitgrid-XXXX.tar.bz2" in your local <path_to>/conda-bld/linux_64 directory where the XXXXs are the version number and conda build string. The <path_to> depends on your conda installation and where conda-build lives, it may be something like "~/.conda/envs" or "~/miniconda3/envs/" or down in the tree of a specific environment. 

3. Convert the package to other platforms for testing like so:

```
mkdir conda_build
cd conda_build
mkdir linux-64
cp  -r <path_to>.conda/envs/fitgrid_compat/conda-bld/linux-64 .
conda convert --platform all linux-64/fitgrid.tar.bz2
```


DEPRECATED ... these were for manual upload to Anaconda, now automated in the Actions CI but good to know.
```
# anaconda login
# anaconda upload -i -u kutaslab ./**/*.tar.bz2
# anaconda logout
# #Having modified proxy settings (e.g. in Firefox) might interfere with the upload, revert them temporarily.
```
