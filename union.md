Obtain values present in any sorted array.

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function union(x, y, fc, fm)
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
xsortedArray.union(x, y);
// → [ 10, 20, 20, 40, 40, 50, 70, 80 ]
```

<br>
<br>


## References

- [Data.Set.union() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union() : Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union() : Lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy() : Lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith() : Lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union() : Sugar.js](https://sugarjs.com/docs/#/Array/union)


[union]: https://github.com/nodef/extra-sorted-array/wiki/union
