Merge values from two sorted arrays.

> Similar: [merge], [mergeAll], [rangedMerge].

<br>

```javascript
function merge(x, y, fc, fm)
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
var y = [20, 50, 70];
xsortedArray.merge(x, y);
// → [ 10, 20, 20, 20, 40, 40, 50, 70, 80 ]
```

<br>
<br>


## References

- [std::merge() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/merge)
- [std::inplace_merge() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/inplace_merge)


[merge]: https://github.com/nodef/extra-sorted-array/wiki/merge
