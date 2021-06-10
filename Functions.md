This module defines two additional functions:
- [haversine](https://github.com/IzaCoder/PyHance/wiki/Functions#haversine)
- [range_](https://github.com/IzaCoder/PyHance/wiki/Functions#range_-wip)

So, what do they do?

# haversine
The `haversine` function requires two arguments, *point1* and *point2* (both of type tuple or list). It also accepts one default parameter, called *sigfigs*, which defaults to 2, and specifies the number of digits after the decimal point.

An example with all numbers after the decimal place shown
```python
from pyhance.functions.haversine import haversine

point_1 = (0, 0)
point_2 = (1, 1)

print(haversine(point_1, point_2, sigfigs=None))
# prints 1.4142135623730951
```

Another example where no sigfigs are specified
```python
from pyhance.functions.haversine import haversine

point_1 = (0, 0)
point_2 = (1, 1)

print(haversine(point_1, point_2))
# prints 1.41
```

> **Nerdy Note**
>
> The formula the haversine uses is:
> √(x2 - x1)**2 + (x2 - x1)**2

# range_ (**WIP**)
The `range_()` function requires one argument, *stop* (of type `int`), which specifies when to stop counting. It also accepts three optional parameters, stated in the following list.
- inclusive (defaults to 0):
specifies the number at which to start
- step (defaults to 1):
specifies the number to increment the counter by
- inclusive (defaults to False):
specifies whether to make the range inclusive or not.