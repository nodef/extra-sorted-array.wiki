Check if sorted array has a value using binary search.

<br>

```javascript
function hasValue(x, v, fc, fm)
// x:  a sorted array
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xsortedArray = require('extra-sorted-array');

var x = [10, 20, 20, 40, 40, 80];
xsortedArray.hasValue(x, 30);
// → false

xsortedArray.hasValue(x, 40);
// → true
```

<br>
<br>


## References

- [Array.includes() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains : @75lb](https://www.npmjs.com/package/array-tools)
