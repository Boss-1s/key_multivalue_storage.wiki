# Development

[**Learn more about the versioning system**](security#official-versioning)

[**Learn about supported versions**](security#supported-versions)

## Project Branches & Release Logic
This repo has a couple branches. Each branch focuses on a specific minor version of kms. You can tell which minor version it focuses on by looking at the branch name. For example, the branch 'semver1.2.x' focuses on updates to `kms-semver1.2.x...`. Versions that have reached EOL will be named as `eol/semver...`. Legacy versions like `kms-v1.2/2026.01.04` will be named as `releases/v[PyPi Version]`. Otherwise, each branch will receive updates as usual. **The default branch will always be the branch with the latest stable minor version.**

Nightly builds will **ALWAYS** be available for each branch.

## Installing the development pre-commit hook (kms-semver>=1.3.0a4)

**Clone the repo:**
```sh
git clone -b v1.3.0.20260724rc0 https://github.com/Boss-1s/key_multivalue_storage kms
```

**Or, if you wish, you can fork this repo and create a codespace.**

**`cd` into the created folder, create a .venv (if you haven't already) and install the hook:**
```sh
cd kms
uv sync --dev
pre-commit install
```

## Running all tests at once (kms-semver>=1.3.0a4)

**Clone the repo**:
```sh
git clone -b v1.3.0.20260724rc0 https://github.com/Boss-1s/key_multivalue_storage kms
```

**Or, if you wish, you can fork this repo and create a codespace.**

`cd` into the created folder, sync your venv, then run the test command:
```sh
cd kms
uv sync --dev
python test/
```
_This may change in the near future, perhaps with a new test library in the first beta._

> [!note]
> If you forked the repo and opened a codespace instead of cloning, don't run the `cd` commands.