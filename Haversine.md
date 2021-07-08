# haversine
The `haversine` function accepts two tuples or lists of coordinates to find the distance between, using the [haversine formula (wikipedia article).](https://en.wikipedia.org/wiki/Haversine_formula)
## Input
The `haversine` function takes two iterables (lists or tuples), of which the first item in each is the x coordinate, and the second is the y coordinate.
## Examples
Example 1
```python
from pyhance.haversine import haversine
print(haversine((0, 1), (0, 1))
```
Example 2
```python
from pyhance.haversine import haversine

lat = 1.200982094857028657
lon = 8.90837450298759267025
lat2 = 50.02970298805467
lon2 = 29.0987650397

print(haversine((lat, long), (lat2, lon2))
```