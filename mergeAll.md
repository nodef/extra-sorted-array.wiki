Merge values from sorted arrays.

> Similar: [merge], [mergeAll], [rangedMerge].

<br>

```javascript
function mergeAll(xs, fc, fm)
// xs: arrays
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
var y = [20, 50, 70];
var z = [30, 60, 90];
xsortedArray.mergeAll([x, y, z]);
// → [ 10, 20, 20, 20, 30, 40, 40, 50, 60, 70, 80, 90 ]
```

<br>
<br>


## References

- [std::merge() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/merge)
- [std::inplace_merge() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/inplace_merge)


[mergeAll]: https://github.com/nodef/extra-sorted-array/wiki/mergeAll
