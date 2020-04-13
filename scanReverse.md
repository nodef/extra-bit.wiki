Gets index of first set bit from MSB.

```javascript
bit.scanReverse(x);
// x: an int32
```

```javascript
const bit = require('extra-bit');

bit.scanReverse(13);
// 13 (1101 => 3)

bit.scanReverse(5);
// 2 (101 => 2)

bit.scanReverse(1);
// 0 (1 => 0)
```

### references

- [DeBruijn method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn)
