Find first index of value using binary search.

> Similar: [includes], [indexOf], [lastIndexOf].

<br>

```javascript
function indexOf(x, v, i)
// x: a sorted array
// v: search value
// i: begin index [0]
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
xsortedArray.indexOf(x, 30);
// → -1

xsortedArray.indexOf(x, 40);
// → 3
```

<br>
<br>


## References

- [List-Extra.elemIndex() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.indexOf() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
- [_.indexOf() : Lodash](https://lodash.com/docs/4.17.15#indexOf)
- [Array.indexOf() : Sugar.js](https://sugarjs.com/docs/#/ES5/Array/indexOf)


[indexOf]: https://github.com/nodef/extra-sorted-array/wiki/indexOf
