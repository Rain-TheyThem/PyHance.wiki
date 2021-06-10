# Table Of Contents
- [Finding elements by index](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#finding-elements-by-index)
    - [Finding a key by index](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#finding-a-key-by-index)
    - [Finding a value by index](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#finding-a-value-by-index)
    - [Finding a key-value pair by index](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#finding-a-key-value-pair-by-index)
- [Getting the index of elements](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#getting-the-index-of-elements-1)
    - [Getting the index of a key](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#finding-a-key-value-pair-by-index)
    - [Getting the index of a value](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#getting-the-index-of-a-value)
    - [Getting the index of a key-value pair](https://github.com/IzaCoder/PyHance/wiki/Dictionaries#getting-the-index-of-a-key-value-pair)
# Finding elements by index
## Finding a key by index
To find a key by index, you’ll need to call the `key_at()` method.
### Parameters
#### Index
The `index` argument is used to specify the index of the key you would like to retrieve.
The `index` parameter accepts values of type `int`, and will raise a `TypeError` when a value of another type is passed.


Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.key_at(0)) # prints the key at index 0, which in this case, is "a"
```

## Finding a value by index
To find a value by index, you’ll need to call the `value_at()` method.
This method takes one argument, called *index*, which specifies the index of the value you would like to retrieve, and returns the key at the specified index.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.value_at(0)) # prints the value at index 1, which in this case, is 2
```

## Finding a key-value pair by index
To find a key-value pair by index, you’ll need to call the `item_at()` method.
This method takes one argument, called *index*, which specifies the index of the key-value pair you would like to retrieve, and returns a dictionary of the key-value pair at the specified index.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.item_at(0)) # prints the key-value pair at index 0, which in this case, is {"a": 1}
```

# Getting the index of elements
## Getting the index of a key
To get the index of a key, you'll need to call the `key_index()` method.
This method takes one argument, called *key*, which specifies the key to get the index of, and returns the index of the key.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.key_index("b")) # this prints the index of the key, which in this case, is 1
```

## Getting the index of a value
To get the index of a value, you'll need to call the `value_index()` method.
This method takes one argument, called *value*, which specifies the value to get the index of, and returns the index of the value.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.value_index("b")) # this prints the index of the key, which in this case, is 1
```

## Getting the index of a key-value pair
To get the index of a key-value pair, you'll need to call the `item_index()` method.
This method takes one argument, called *item*, which specifies the key-value pair to get the index of, and returns the index of the key-value pair.

Example:
```python
from pyhance.dict import dictionary

di = dictionary({"a": 1, "b": 2})
print(di.item_index({"b": 2}) # this prints the index of the key-value pair, which in this case, is 1
```