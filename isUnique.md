Examine if there are no duplicate values.

> Similar: [unique], [isUnique].

<br>

```javascript
function isUnique(x, fc, fm)
// x:  a sorted array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
xsortedArray.isUnique(x);
// → false

var y = [10, 20, 30, 40, 80]
xsortedArray.isUnique(y);
// → true
```

<br>
<br>


## References

- [Data.List.Unique.isUnique() : Haskell](https://hackage.haskell.org/package/Unique-0.4.7.7/docs/Data-List-Unique.html#v:isUnique)
- [List-Extra.allDifferent() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferent)
- [List-Extra.allDifferentBy() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferentBy)
- [is-iterable-uniq : @Richienb](https://www.npmjs.com/package/is-iterable-uniq)


[isUnique]: https://github.com/nodef/extra-sorted-array/wiki/isUnique
