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
> The formula the haversine function uses is:
> √(x2 - x1)**2 + (x2 - x1)**2