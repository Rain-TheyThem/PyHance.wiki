# Table Of Contents
- [Creating a `string` object](https://github.com/IzaCoder/PyHance/wiki/Strings#creating-a-string)
- [Removing an item from the string](https://github.com/IzaCoder/PyHance/wiki/Strings#removing-an-item-from-the-string)

# Creating a string
To create a `string` object, create an instance of the `string` class.
Note: these examples assume you have already imported the `string` class.
To import the string class, copy/paste or type this into your editor: `from pyhance.string import string`

```python
st = string("Hello World!")
print(st) # prints "Hello World!"
```

# Removing an item from the string
To remove an item from the string, create a new variable, and call the `remove()` method on the old string.
```python
st = string("Hello")
st2 = st.remove("l")
print(st2) # prints "Heo"
```

# Copying a string
To copy a string, create a new variable and call the `copy()` method on the old string.
```python
st = string("Jello Jam got a Job in Jamming Jazz.")
st2 = st.copy()
print(st2) # prints "Jello Jam got a Job in Jamming Jazz."
```

# Reversing a string
To reverse a string, create a new variable and call the `reverse()` method on the old string.
Optional parameters:
- start: the index to start the reversing at
- stop: the index to stop reversing at
