## Installing the development pre-commit hook (kms-semver>=1.3.0a4)

**Clone the repo:**
```sh
git clone -b beta https://github.com/Boss-1s/key_multivalue_storage kms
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
git clone -b beta https://github.com/Boss-1s/key_multivalue_storage kms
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