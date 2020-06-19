Examine if arrays have no value in common.

> Similar: [isUnique], [isDisjoint], [intersection].

<br>

```javascript
function isDisjoint(x, y, fc, fm)
// x:  a sorted array
// y:  another sorted array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
var y = [20, 50, 70];
xsortedArray.isDisjoint(x, y);
// → false

var z = [30, 60, 90];
xsortedArray.isDisjoint(x, z);
// → true
```

<br>
<br>


## References

- [Data.Set.disjoint() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint() : Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)


[isDisjoint]: https://github.com/nodef/extra-sorted-array/wiki/isDisjoint
