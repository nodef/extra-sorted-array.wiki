Check if sorted array has a value using binary search.

> Similar: [includes], [indexOf], [lastIndexOf].

<br>

```javascript
function includes(x, v, i)
// x: a sorted array
// v: search value
// i: begin index [0]
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
xsortedArray.includes(x, 30);
// → false

xsortedArray.includes(x, 40);
// → true
```

<br>
<br>


## References

- [Array.includes() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [Array.includes() : Sugar.js](https://sugarjs.com/docs/#/ES7/Array/includes)
- [array-tools.contains : @75lb](https://www.npmjs.com/package/array-tools)


[indexOf]: https://github.com/nodef/extra-array/wiki/indexOf
[includes]: https://github.com/nodef/extra-sorted-array/wiki/includes
