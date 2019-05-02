1. Update version numbers in
  - `meta.yaml`
  - `__init__.py` (the `__version__` variable)
  - `docs/source/conf.py`

Note: `setup.py` and `docs/source/conf.py` import the version from `fitgrid/__init__.py` during installation

2. Commit and push with message `Release x.x.x.`.
3. Publish release on GitHub.
4. `pip`:
```bash
python3 setup.py sdist bdist_wheel
twine upload dist/*
```
5. `conda` (instructions specific to MKGPU):
```bash
conda-build -c kutaslab conda
mkdir conda_build
cd conda_build
mkdir linux-64
cp  -r ~/.conda/envs/fitgrid_compat/conda-bld/linux-64 .
conda convert --platform all linux-64/fitgrid.tar.bz2
anaconda login
anaconda upload -u kutaslab ./**/*.tar.bz2
```
Having modified proxy settings (e.g. in Firefox) might interfere with the upload, revert them temporarily.