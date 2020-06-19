Find last index of value using binary search.

> Similar: [includes], [indexOf], [lastIndexOf].

<br>

```javascript
function lastIndexOf(x, v, i)
// x: a sorted array
// v: search value
// i: begin index [|x|-1]
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
xsortedArray.lastIndexOf(x, 30);
// → -1

xsortedArray.lastIndexOf(x, 40);
// → 4
```

<br>
<br>


## References

- [List-Extra.elemIndex() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.indexOf() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
- [_.lastIndexOf() : Lodash](https://lodash.com/docs/4.17.15#lastIndexOf)
- [Array.lastIndexOf() : Sugar.js](https://sugarjs.com/docs/#/ES5/Array/lastIndexOf)


[lastIndexOf]: https://github.com/nodef/extra-sorted-array/wiki/lastIndexOf
