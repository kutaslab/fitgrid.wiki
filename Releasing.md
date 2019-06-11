**1. For the GitHub repository**

  1.1 Update version numbers in your local repository  

  - `meta.yaml`
  - `__init__.py` (the `__version__` variable)

  Note: `setup.py` and `docs/source/conf.py` single-source the version number from `fitgrid/__init__.py` during installation

  1.2 Commit and push local version to `GitHub` with message `Release x.x.x.`.  
  1.3 Publish release on `GitHub`.

**2. For pip:**
```bash
python3 setup.py sdist bdist_wheel
twine upload dist/*
```

**3. For Anaconda Cloud (instructions specific to MKGPU):**

  3.1 activate your fitgrid development conda env, e.g., `fitgrid_compat` in this example.  
  3.2 From the top of the fitgrid source tree , do this. Note `fitgrid.tar.bz2` is an example, the real file should have a version number

```bash
conda-build -c kutaslab conda
mkdir conda_build
cd conda_build
mkdir linux-64
cp  -r ~/.conda/envs/fitgrid_compat/conda-bld/linux-64 .
conda convert --platform all linux-64/fitgrid.tar.bz2
anaconda login
anaconda upload -i -u kutaslab ./**/*.tar.bz2
anaconda logout
```
Having modified proxy settings (e.g. in Firefox) might interfere with the upload, revert them temporarily.