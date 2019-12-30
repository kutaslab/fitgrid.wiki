## How to release ... carefully

Releasing on github triggers actions on other repos and cannot easily be undone.

Only release fully tested master branches that are semantically versioned Major.Minor.Patch as N.N.N

## Releasing checklist

1. There are two places to update the N.N.N version numbers in your local repository, they must match exactly: 

  - `meta.yaml` `{% set version = "0.4.8" %}`
  - `__init__.py`  `__version__ = "0.4.8"`


2. Commit and push local branch to `GitHub` with message `Release N.N.N.`.

3. Pull the branch into master, and confirm all the tests pass and the version numbers as above are correct.

3. Publish a release on `GitHub` with tag `vN.N.N` and label `N.N.N` in this exact form. 

    > The tag vN.N.N triggers the Travis deployment to push the release to conda and pip automatically.

    > The github release triggers an update of fitgrid project and Zenodo which generates a new DOI for the release.

