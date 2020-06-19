Obtain values not present in another sorted array.

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function difference(x, y, fc, fm)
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
xsortedArray.difference(x, y);
// → [ 10, 20, 40, 40 ]
```

<br>
<br>


## References

- [Data.List.\\ : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference() : Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference() : Lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy() : Lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith() : Lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove() : Sugar.js](https://sugarjs.com/docs/#/Array/remove)


[difference]: https://github.com/nodef/extra-sorted-array/wiki/difference
