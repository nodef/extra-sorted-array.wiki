Obtain values present in both sorted arrays.

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function intersection(x, y, fc, fm)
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
xsortedArray.intersection(x, y);
// → [ 20, 80 ]
```

<br>
<br>


## References

- [Data.Set.intersection() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection() : Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection() : Lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy() : Lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith() : Lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect() : Sugar.js](https://sugarjs.com/docs/#/Array/intersect)


[intersection]: https://github.com/nodef/extra-sorted-array/wiki/intersection
