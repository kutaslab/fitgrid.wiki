1. Update version numbers in `meta.yaml` and `setup.py`.
2. Commit and push with message `Release vx.x.x.`.
3. Publish release on GitHub.
4. `pip`:
```bash
python3 setup.py sdist bdist_wheel
twine upload dist/*
```
5. `conda`:
```bash
conda-build -c aportnoy conda
conda convert --platform all ~/anaconda/conda-bld/linux-64/fitgrid.tar.bz2 -o outputdir/
anaconda login
anaconda upload paths_to_package_builds
```