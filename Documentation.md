> [!Note]
> **To use this library, you must have Python installed on your device.**
>
> *Don't have Python? Install it here: https://python.org/downloads*

# Installation
You can install `kms` with `pip`:
```sh
pip install key-multivalue-storage
```
Or, install it with uv:
```sh
uv add key-multivalue-storage
```
You can also install the `dev` extra. This extra provides Pylint and Griffe on the side, allowing for easier development and testing.
```sh
pip install key-multivalue-storage[dev]
```
> [!warning]
> This extra is only available on versions later than kms-v1.2.2/2026.05.06b.

> [!TIP]
> No `pip` or `uv`? Install the wheel here:
> https://pypi.org/project/key-multivalue-storage/#files

# Basic Usage
> [!TIP]
> When importing just logic related to `Storage` (i.e. `Storage`, `Load`, `Edit`, `Delete`), the recommended import statement is:
> ```py
> from key_multivalue_storage import Storage # note the module name!
> ```
> Otherwise, the main recommended import statement stands as:
> ```py
> import key_multivalue_storage as kms # note the module name!
> ```
- Create a Storage object to prepare the data to be stored:
```py
from key_multivalue_storage import Storage # note the module name!
my_db = Storage("my_top_level_key", mysubkey="myvalue", myothersk="anotherval")
```
- To store the object, use `Storage.store()`.
```py
my_db.store("database.json")
```
- Load data from a JSON file back into a Storage object:
```py
my_db = Storage.Load.by_key("my_top_level_key")
print(my_db)
```
>Output:
>```json
>{
>    "my_top_level_key": {
>        "mysubkey": "myvalue",
>        "myothersk": "anotherval"
>    }
>}
>```
- Change global settings:
```py
Storage.indent = 4 #indent size of JSON files
Storage.encode = True # Whether to encode stored values
Storage.auto_delete_self = True
# Whether to automatically release the object
# from memory after certain operations
```

# Structure of the Library

> [!note]
> Certain items that aren't part of the public API and/or are part of repo systems like workflows are not shown here

- `README.md`               — project overview & quick usage
- `pyproject.toml`          — packaging, dependencies, dev/test config
- `LICENSE`                 — GPL-2.0-only license
- `src/key_multivalue_storage/`
  - `__init__.py`           — package exports, version, rich help
  - `storage.py`            — main Storage class (core functionality)
  - `storage.pyi`           — type stubs for Storage API
  - `load.py`               — loading helpers (Load class)
  - `edit.py`               — editing helpers (Edit class)
  - `delete.py`             — deletion helpers (Delete class)
  - `utils/`
    - `exceptions.py`       — custom exceptions (KeyNotFoundError, NoInstantiationError)
    - `warnings.py`         — custom warning classes and deprecation helpers
- `test/`
  - `test-*.py`             — extensive test scripts exercising storage and helpers
  - `__main__.py`           — test runner entrypoint / automation helpers

# Main Classes

> [!note]
> Note that each main class **has a help() method**, accessible via `<class>.help()`. These `help()` methods are simply docstring printers and hinters, so they will not be touched on in this documentation.

## `Storage`
The `Storage` class is the main class in this library, in which all operations revolve around. It is (so far) the only class in the library that can be instantiated.

### Arguments
- `key: Any` - Represents the **top level key** of the Storage object. Recommended to be a string, however, it is type `Any` to allow for a broader range of choices.
- `**kwargs: Any` - The keyword arguments that are converted into the instance variable `values`. It is, in technicality, a `dict[str, Any]`.

> [!important]
> These two parameters make the Storage object's type to be `dict[str, dict[str, Any]]`. However, since Storage does not (and won't) inhierit from `dict`, static type checkers get confused and say that `Storage` cannot be assignable to `dict[str, dict[str, Any]]`. See [#26](https://github.com/Boss-1s/key_multivalue_storage/issues/26) for more information.

### Attributes

#### Global Attributes

> [!note]
> Global attributes can be set at a global scale (i.e. `Storage.attribute = value`) and affect
> all new instances of `Storage`.

- `indent` -> indent size of JSON files.
- `encode` -> whether or not to encode entries.
- `auto_delete_self` -> whether or not an instance releases from memory automatically.

#### Instance Attributes

> [!note]
> Instance attributes cannot be set unless an instance is created and assigned to a variable.

- `instance_id` -> the specific identifier of a `Storage` instance. On creation of a new instance, it is automatically assigned as a `uuid.UUID` object.
- `key` -> the top level key of a `Storage` instance. Set directly by the parameter `key`.
- `values` -> the subkey-value pairs of a `Storage` instance. Set directly by the parameter `kwargs`.

### Example Usage

```py
from key_multivalue_storage import Storage

# Prepare data to be stored by wrapping it in a Storage object
simple_db = Storage("top_lv_key", subkey="value", foo="bar")

# You can also unpack a dictionary for kwargs.
my_dict: dict = {"foo": "bar", "subkey": "subval"}
from_dict = Storage("from_dict", **my_dict)

# There are also global attributes that we can change.
# Changing them will affect future instances.
Storage.indent = 4
Storage.encode = True
Storage.auto_delete_self = False

# To grab an instance's attributes, just call it.
print(simple_db.key) # Output: "top_lv_key"
print(from_dict.values) # Output: "{'foo': 'bar', 'subkey': 'subval'}"
```

### Methods

#### `Storage.store()`

```py
def store(self,
          file_path: str,
          instant_delete: bool | None = None,
          indent: int | None = None,
          encode: bool | None = None
         ) -> None:
```

Stores a key-multivalue pair (a `Storage` instance) into a JSON file.

This method must be run on a `Storage` instance for it to work properly.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|The path to the JSON file. If there is no file extension provided, ".json" will automatically be appended.|
|`instant_delete`|`bool` or `None`|`None`|Whether or not to delete the object from memory after storing. Useful in memory-limited applications. The default fallback for this if set to `None` is the instance attribute `self.auto_delete_self`.|
|`indent`|`int` or `None`|`None`|An integer representing the JSON file's indent. The default fallback for this if set to `None` is the instance attribute `self.indent`.|
|`encode`|`bool` or `None`|`None`|Whether or not to encode the data stored. Useful in applications requiring privacy. The default fallback for this if set to `None` is the instance attribute `self.encode`.|

##### Output

This method does not return anything.

##### Examples

> [!note]
> Continuing from the above example...

```py

# Now that we have the data wrapped, we can store it!
# Store data by appending `.store()` to the end of the Storage instance.
simple_db.store("a_json_file.json", indent=4)

# Setting the argument 'instant_delete' will delete the object after storage.
# You can also change this globally by setting 'Storage.auto_delete_self' to 'True'.
will_be_delete = Storage("foo", bar="val")
will_be_delete.store("db.json", instant_delete=True)

try:
    will_be_delete # Will raise NameError
except NameError:
    pass

# Setting 'encode' to 'True' will encode the VALUES to be stored.
# Keys WILL NOT BE ENCODED.
# The values are encoded with a simple character-matching system.
# This may be refactored in the future.
from_dict.store("a_json_file.json", encode=True) # You can store multiple objects in one file!

```

### Special Methods

### Other Info

## `Storage.Load`

### Methods

#### `Storage.Load.by_key()`

```py
@classmethod
def by_key(cls,
           file_path: str,
           key: Any,
           raw: bool=False
          ) -> Storage | None:
```

Load a json file and find the key to extract
a single key-multivalue pair and its values.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|Path to JSON file.|
|`key`|`Any`|Required|Top-level key to search for (strings recommended).|
|`raw`|`bool`|`False`|If `False` attempt to decode encoded values; if `True` return raw stored values.|

##### Output

- `Storage`: Returns a Storage object containing the loaded data if found.
- `None`: Returns None if the key was not found or if there was an error.

##### Example

```py
s = Storage.Load.by_key("db.json", "users")
print(repr(s))
```

---

#### `Storage.Load.by_index()`

```py
@classmethod
def by_index(cls,
             file_path: str,
             index: int,
             raw: bool=False
            ) -> Storage | None:
```

Load a json file and find the index at which to
extract a single key-multivalue pair and its values.

Do note that this method bases the start index at 0.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|Path to JSON file.|
|`index`|`int`|Required|0-based index of top-level key to return.|
|`raw`|`bool`|`False`|If `False` attempt to decode encoded values; if `True` return raw stored values.|

##### Returns

- `Storage`: If sucessful, a Storage object will be returned with the loaded data.
- `None`: Only returned on failure to load the file or if the index is out of bounds.

##### Example

```py
```

---

#### `Storage.Load.keys()`

```py
@classmethod
def keys(cls,
         file_path: str
        ) -> list[str] | None:
```

Load a json file and returns the keys of that file.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|Path to JSON file.|

##### Returns
- `list[str]`: A list containing strings of the top level keys in the loaded JSON file.
- `None`: May return None on error or if no keys were found.

##### Example

```py
```

---

#### `Storage.Load.values()`

```py
@classmethod
def values(cls,
           file_path: str,
           key: Any,
           keys: bool=False,
           raw: bool=True
          ) -> list[str] | None:
```

Loads a json file and returns the values under the inputed key.

Unlike other loading methods, this one returns the raw values by default.

Keys can also be returned as a key-value pair if keys=True.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|Path to JSON file.|
|`key`|`Any`|Required|Top-level key to fetch values for.|
|`keys`|`bool`|`False`|If `True`, returns `["prop: value", ...]` strings; otherwise returns list of values.|
|`raw`|`bool`|`True`|If `True`, return raw stored values (no decode). If `False`, attempt to decode encoded ints.|

##### Returns
- `list[str]`: A list containing the values under the specified key in the loaded data. If `keys=True`, then the list will contain key-value pairs in the format "key: value".
- `None`: Returns None if the key was not found or if there was an error.

##### Example

```py
```

### Other Info

- This class cannot be instantiated. Attempting to do so will raise [`kms.NoInstantiationError`](#kmsnoinstantiationerror).
- Aside from `Storage`, this is the only class with [a] method(s) that return(s) a `Storage` object.

## `Storage.Edit`

### Methods

### Other Info

- This class cannot be instantiated. Attempting to do so will raise [`kms.NoInstantiationError`](#kmsnoinstantiationerror).

## `Storage.Delete`

### Methods

#### `Delete.by_propkey()`

```py
@classmethod
def by_propkey(cls,
               file_path: str,
               top_lv_key: Any,
               property_key: str
              ) -> None
```

Delete a property/subkey inside a top-level key.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|Path to JSON file.|
|`top_lv_key`|`Any`|Required|Top-level key (recommended `str`).|
|`property_key`|`str`|Required|Subkey to delete.|

##### Outputs
- None. Writes file without the subkey. Raises `KeyNotFoundError` if key or property missing.

##### Examples
```py
Storage.Delete.by_propkey("db.json", "users", "temp")
```

---

#### `Delete.by_key()`

```py
@classmethod
def by_key(cls, file_path: str, key: Any) -> None
```

Delete a top-level key (and its subkeys) entirely from the JSON file.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|Path to JSON file.|
|`key`|`Any`|Required|Top-level key to delete.|

##### Outputs
- None. Writes updated JSON. Raises `KeyNotFoundError` if key missing.

##### Examples
```py
Storage.Delete.by_key("db.json", "old_key")
```

---

#### `Delete.all()`

```py
@staticmethod
def all(file_path: str, warn: bool=True) -> None
```

Delete all data in the JSON file (overwrite with `{}`). Shows a `DeleteWarning` unless `warn=False` or the `DeleteWarning` is being ignored via `warnings` filters.

##### Arguments

| Symbol | Type Hint | Default | Description |
|----|----|----|----|
|`file_path`|`str`|Required|Path to JSON file.|
|`warn`|`bool`|`True`|If `True` show a `DeleteWarning` before deleting. If `False`, skip the warning. Ignoring `DeleteWarning` via `warnings.filterwarnings` also suppresses the prompt.|

##### Outputs
- None. Writes `{}` to file.

##### Examples
```py
# Normal run: warns
Storage.Delete.all("db.json")

# To force without warning:
Storage.Delete.all("db.json", warn=False)
```

### Other Info

- This class cannot be instantiated. Attempting to do so will raise [`kms.NoInstantiationError`](#kmsnoinstantiationerror).

# Custom Warnings and Exceptions

> [!warning]
> From kms-semver1.3.0 onward, the usage of `kms.Storage.<warning or exception>` has been deprecated. Please use the format `kms.<warning or exception>` instead.

## Warnings

Custom warnings for `kms` are stored in the `utils.warnings` module.

### `kms.DeleteWarning`

**Inherits from:** `UserWarning`

> Warns you about deleting all contents of a database file.

### `kms.AdditionFailureWarning`

**Inherits from:** `RuntimeWarning`

> Warns you when attempting to add a Storage instance and a dictionary or list.

### `kms.SubtractionFailureWarning`

**Inherits from:** `RuntimeWarning`

> Warns you when attempting to subtract a Storage instance by a dictionary, and vice versa.
> 
> Also applies to division, despite the name.

### `kms.CastWarning`

**Inherits from:** `UserWarning`

> Warns you about attempting to pass a key argument as something other than a string.

## Exceptions

Custom exceptions for `kms` are stored in the `utils.exceptions` module.

#### `kms.KeyNotFoundError`

**Inherits from:** `KeyError`

> Custom exception raised when a key is not found.

**Example**: if attempting to search for a nonexistent key with
`Storage.Load.by_key`, this would be raised.

#### `kms.NoInstantiationError`

**Inherits from:** `TypeError`

> Custom exception raised when attempting to instantiate a
non-instantiable class.

**Example**: if attempting to instantiate a helper class like `Load`,
this would be raised.