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
You can also install the `dev` extra. This extra provides Pylint on the side, allowing for easier development and testing.
```sh
pip install key-multivalue-storage[dev]
```
> [!TIP]
> No `pip` or `uv`? Install the wheel here:
> https://pypi.org/project/key-multivalue-storage/#files

# Basic Usage
- Create a Storage object to prepare the data to be stored:
```py
from key_multivalue_storage import Storage # note the module name!
my-db = Storage("my_top_level_key", mysubkey="myvalue", myothersk="anotherval")
```
- To store the object, use `Storage.store()`.
```py
my-db.store("database.json")
```
- Load data from a JSON file back into a Storage object:
```py
my-db = Storage.Load.by_key("my_top_level_key")
print(my-db)
```
>Output:
>```json
>{
>    "my_top_level_key": {
>        "mysubkey": "myvalue",
>        "myothersk": "anotherval"
>    }
>}
- Change global settings:
```py
Storage.indent = 4 #indent size of JSON files
Storage.encode = True # Whether to encode stored values
Storage.auto_delete_self = True
# Whether to automatically release the object
# from memory after certain operations
```
# Classes
## Class `Storage`
The `Storage` class is the main piece in this library, in which all operations revolve around. It