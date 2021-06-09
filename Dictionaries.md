# Extended Dictionaries

## Methods
- `key_at()`
- `value_at()`
- `item_at()`

### Finding a key by index
To find a key by index, you’ll need to call the `key_at(index)` method.
This method takes one argument, called *index*, which is used to specify the index of the key you would like to retrieve, and returns the key at the specified index.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.key_at(0)) # prints the key at index 0, which in this case, is "a"
```

### Finding a value by index
To find a value by index, you’ll need to call the `value_at(index)` method.
This method takes one argument, called *index*, which is used to specify the index of the value you would like to retrieve, and returns the key at the specified index.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.value_at(0)) # prints the value at index 1, which in this case, is 2
```

### Finding a key-value pair by index
To find a key-value pair by index, you’ll need to call the `item_at(index)` method.
This method takes one argument, called *index*, which is used to specify the index of the key-value pair you would like to retrieve, and returns a dictionary of the key-value pair at the specified index.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.item_at(0)) # prints the key-value pair at index 0, which in this case, is {"a": 1}
```