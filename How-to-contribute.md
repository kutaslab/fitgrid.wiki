This tutorial assumes that you were provided write access to this repo. If any of the following is not making sense, please [create an issue](https://github.com/kutaslab/fitgrid/issues/new) with your question/suggestion or email Andrey Portnoy at aportnoy@ucsd.edu.

Prerequisites
-------------

- a Linux machine
- `git`
- `conda`

Setup
-----

1. **Clone** the repository:

```bash
git clone https://github.com/kutaslab/fitgrid.git
```

2. **Create a development environment** from `environment.yml` provided in the repo:

```bash
cd fitgrid
conda env create -f conda/environment.yml
```

This can take a couple minutes and will create an environment called `fitgrid_compat`. When it's done, activate the environment:

```bash
conda activate fitgrid_compat
```

3. **Install** `fitgrid` in development mode, so that `import fitgrid` imports this repo:

```bash
pip install -e .
```

Making changes
--------------

1. Branch off `master`, for example:

```bash
git checkout -b new-branch
```

2. If you are working on a new feature or fixing a bug, add tests that will pass when the feature is added or the bug is fixed.

3. Make your changes.

4. Run `pytest` regularly as you are iterating on your feature/bugfix.

5. `fitgrid` uses a code formatter called Black to enforce a uniform code style. Install it if you don't have it:

```bash
pip install black
```
We use the draconian convention of a maximum line length of 79, so run the following to format your code accordingly:

```bash
black -S --line-length=79 .
```
`-S` is there to allow both single quotes and double quotes for strings.

6. Make sure all tests pass and your code is formatted appropriately. You are almost ready to submit your changes. While you've been working on your branch, someone might have merged something into master, so you need to ensure you are up-to-date:

```bash
git checkout master
git pull
git checkout - # switch back to your branch
git rebase master
```

7. Assuming the previous step didn't fail, you are now ready to submit your changes and push your branch to the repo:

```bash
git push --set-upstream origin new-branch
```
where `new-branch` is the name of your branch.

8. Using the GitHub interface, make a pull request to master. Check the status of the Travis builds at https://travis-ci.org/kutaslab/fitgrid.