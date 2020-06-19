Obtain values present in either sorted array but not both.

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function symmetricDifference(x, y, fc, fm)
// x:  a sorted array
// y:  another sorted array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
var y = [20, 50, 80];
xsortedArray.symmetricDifference(x, y);
// → [ 10, 20, 40, 40, 50 ]
```

<br>
<br>


## References

- [Data.List.\\ : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference() : Python](https://www.programiz.com/python-programming/methods/set/difference)


[symmetricDifference]: https://github.com/nodef/extra-sorted-array/wiki/symmetricDifference
