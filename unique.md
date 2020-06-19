Remove duplicate values.

> Similar: [unique], [isUnique].

<br>

```javascript
function unique(x, fc, fm)
// x:  a sorted array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
xsortedArray.unique(x);
// → [ 10, 20, 40, 80 ]
```

<br>
<br>


## References

- [Data.List.nub() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:nub)
- [List-Extra.unique() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#unique)
- [List-Extra.uniqueBy() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#uniqueBy)
- [_.uniq() : Lodash](https://lodash.com/docs/4.17.15#uniq)
- [_.uniqBy() : Lodash](https://lodash.com/docs/4.17.15#uniqBy)
- [_.uniqWith() : Lodash](https://lodash.com/docs/4.17.15#uniqWith)
- [Array.unique() : Sugar.js](https://sugarjs.com/docs/#/Array/unique)


[unique]: https://github.com/nodef/extra-sorted-array/wiki/unique
