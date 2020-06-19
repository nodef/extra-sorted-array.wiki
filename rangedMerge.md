Merge ranges of values from two sorted arrays.

> Similar: [merge], [mergeAll], [rangedMerge].

<br>

```javascript
function rangedMerge(x, i, I, y, j, J, fc, fm)
// x:  an array
// i:  begin index in x
// I:  end index in x (exclusive)
// y:  another array
// j:  begin index in y
// J:  end index in y (exclusive)
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
var y = [20, 50, 70];
xsortedArray.rangedMerge(x, 0, 3, y, 0, 3);
// → [ 10, 20, 20, 20, 50, 70 ]

xsortedArray.rangedMerge(x, 0, 2, x, 4, 6);
// → [ 10, 20, 40, 80 ]
```

<br>
<br>


## References

- [std::merge() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/merge)
- [std::inplace_merge() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/inplace_merge)


[rangedMerge]: https://github.com/nodef/extra-sorted-array/wiki/rangedMerge
