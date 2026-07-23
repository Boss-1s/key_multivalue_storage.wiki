# Roadmap
> [!Tip]
> **This is the roadmap for kms.** As time goes on, more and more items and information will be added to this roadmap.

[**Learn more about the versioning system**](https://github.com/Boss-1s/key_multivalue_storage/blob/main/SECURITY.md#official-versioning)

[**Learn about supported versions**](https://github.com/Boss-1s/key_multivalue_storage/blob/main/SECURITY.md#supported-versions)

## Project Branches & Release Logic
This repo has two branches: a [`main`](https://github.com/Boss-1s/key_multivalue_storage/tree/main) branch, and a [`beta`](https://github.com/Boss-1s/key_multivalue_storage/tree/beta) branch. A `dev` branch may also be added. `dev` will be sourced from `beta`, and `beta` is sourced from `main`.

- The `main` branch will always contain updates for the **current minor version**. As of May 16th, this would be `kms-semver1.2.x.x.x`. A nightly build for this will always be released *every push*, regardless of official *patch* releases in between. *There will not be scheduled beta releases for this branch.*

- The `beta` branch will always contain features for the **next minor version**. As of May 16th, this would be `kms-semver1.3.x.x.x`. A nightly build for this will always be released *every push*, and a beta release for this branch will be released *every 2-4 weeks* until the official release of the version.

- The `dev` branch currently does not exist. I am currently deciding how this branch will function when it comes to releases. kms-semver2.0 will most likely be either on its own branch, or be the dev branch itself, sourced from `beta`.

Nightly builds will **ALWAYS** be available for each branch.

## The "No" List
kms will **NEVER** have the following features:
* The ability to interact with the following file extensions: `*.txt`, `*.rtf`, `*.dbf`, `*.html`, `*.mdb`, `*.accdb`
* The reliance on other libraries that function similar to kms

## Known Bugs
> [!important]
> Some of these bugs may be fixed in the release of kms-semver1.3 instead of kms-semver1.2.x. These bugs are notated with a **'ሴ'**.
* None right now

## Possible Future Features
#### kms-semver1.3 (2026/07/27):
* Separate modules for each class (`Load`, `Edit`, and `Delete` classes) instead of nesting them under `Storage`
* Complete metadata
* Complete docstring refactorization
* Complete module separation

#### kms-semver1.4 (2026/09/30):
* Make certain functions accept a `Storage` object so that arithmetic/bitwise operators can be avoided
* Make certain functions return `Storage` objects instead of `None`
* New methods allowing for easy modification of `Storage` objects in `Edit` class instead of using operators
* Partial logging.Logger support
* Native scratchattach support
* more...?

#### kms-semver1.5 (2027/01/29):
* Complete logging.Logger support
* Partial YAML parsing support for automation... (will talk more about this when it comes up)
* Begin shift to 2.0
* more...?

#### kms-semver1.6 (2027/04/15):
* Custom UUIDv7 library so that no fallback to UUIDv4 is necessary
* Complete YAML parsing support for automation...
* more...?

## Breaking Changes in kms-semver1.3
> [!note]
> This list is actively being updated. You can see the changes by checking out the [PR](/Boss-1s/key_multivalue_storage/pull/4) or checking out the [`beta`](/Boss-1s/key_multivalue_storage/tree/beta) branch.

> [!important]
> **None of these are true breaking changes** - instead, all old features will *still remain in the code* carrying `DeprecationWarning`s until **kms-semver2.0**.

* **All metadata variables from `kms-semver1.2.2` was renamed.** Consider updating to `kms-v1.2.3/2026.06.05` (using `pip install key-multivalue-storage===1.2.3.20260605`) or later and changing the old names to the new ones in your code. *You can still use the old names, however they are no longer recommended for use and will display a `DeprecationWarning` warning.*

| Old name | New name |
| :------: | :------: |
| `VERSION` | `semver` |
| `DATE_VERSION` |`calver` |
| `LAST_UPDATE` | `last_update` |

* In `Storage.Delete.by_propkey`: **the required argument `top_level_key` will be renamed to `top_lv_key`, to match with other methods with the same parameter. *This should not affect normal performance***, *unless* you assign the arguments like this:
```py
Storage.Delete.by_propkey(_,top_lv_key='key')
```
* All warnings and exceptions will no longer be under `kms.Storage` but rather be under just `kms`.

```py
import key_multivalue_storage as kms

warnings.filterwarning(category=kms.Storage.DeleteWarning) # Old, will raise DeprecationWarning
warnings.filterwarning(category=kms.DeleteWarning) # New, will work properly
```

See all other new features in the [release notes](/Boss-1s/key_multivalue_storage/releases).


## `kms-semver2.0` (2027/08/17)
**kms-semver2.0.0 is an upcoming, backwards-incompatible update planned for release on August 17th, 2027, exactly two years after the release of kms-v1.0.0/2026.08.17.** This update will bring many changes and features, including the ability to store and read JSON data with SQL querying, store data in YAML files, `MultiStorage` which makes nesting `Storage` in `Storage` easier and more Pythonic, and more. All of these features will be built up slowly in the kms-semver1.x releases leading up to this version.

> [!Note]
> These lists is incomplete. As time passes and the release gets closer, more things will be added in the lists below.

> [!warning]
> These are all planned features and projected (breaking) changes; they are not guaranteed to make it into the final
> release.

### Breaking Changes
- **Module name changes**: Import `kms` to use the library, and `kms.storage` for `Storage`.
```py
# before v2.0.0
import key_multivalue_storage as kms
from key_multivalue_storage import Storage
# after v2.0.0
import kms
from kms.storage import Storage
```
- **Explicit submodule import style**: When importing classes, the format `from kms.<module> import <class>` will be used.
### New Features

#### `MultiStorage`
`MultiStorage` will be a new class that takes the original `Storage` object a step further, **allowing for *key-multivalue pairs INSIDE a key-multivalue pair*!**

The original Storage object only supported this:
```json
{
    "key1": {
        "subkey1": "val1",
        "subkey2": "val2"
    }
}
```
To store another key-multivalue pair, you would've needed a `Storage` object passed in another's `**kwargs` argument to allow that, which would have been very messy.

`MultiStorage` makes that easier by taking in an arbitrary number of Storage arguments and combining them behind-the-scenes to allow key-multivalue pairs in a key-multivalue pair.

```py
from kms.storage import MultiStorage
# Currently, MultiStorage's usage is planned to look like this
MultiStorage(top_lv_key, *storages, **kwargs)
# When typing in this...
MultiStorage("key1", Storage("subkey", subsubkey="val1", subsubkey2="val2"), subkey2="val3")
```
It would return a `MultiStorage` instance. You can then cast it to a `dict`, which would make it look like this:
```json
{
   "key1": {
        "subkey": {
            "subsubkey": "val1",
            "subsubkey2": "val2"
        },
        "subkey2": "val3"
    }
}
```
### Important Changes