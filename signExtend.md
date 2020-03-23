[Sign extends] [variable bit-width integer].

```javascript
bit.signExtend(x, n);
// x: variable bit-width integer
// n: bit width
// --> int32
```

```javascript
const bit = require('extra-bit');

bit.signExtend(15, 4);
// -1

bit.signExtend(3, 3);
// 3

bit.signExtend(4, 3);
// -4
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[Sign extends]: https://en.wikipedia.org/wiki/Sign_extension
[variable bit-width integer]: https://en.wikipedia.org/wiki/Variable-length_quantity
