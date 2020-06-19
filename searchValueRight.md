Find last index of a value using binary search.

> Alternatives: [searchValue], [searchValueRight], [searchValueAny], [searchClosestValue].

<br>

```javascript
function searchValueRight(x, v, fc, fm)
// x:  a sorted array
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
xsortedArray.searchValueRight(x, 30);
// → -4  (~3, where 3 is closest index)

xsortedArray.searchValueRight(x, 40);
// → 4
```

<br>
<br>


## References

- [List-Extra.elemIndex() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch : @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch : @soldair](https://www.npmjs.com/package/binarysearch)


[searchValueRight]: https://github.com/nodef/extra-sorted-array/wiki/searchValueRight
