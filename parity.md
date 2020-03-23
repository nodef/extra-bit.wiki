Gets n-bit [parity].

```javascript
bit.parity(x, [n]);
// x: an int32
// n: number of bits (1)
```

```javascript
const bit = require('extra-bit');

bit.parity(7);
// 1 (1,1,1 => 1)

bit.parity(5);
// 0 (1,0,1 => 0)

bit.parity(8, 2);
// 2 (10,00 => 10)

bit.parity(63, 4);
// 12 (11,1111 => 1100)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[parity]: https://en.wikipedia.org/wiki/Parity_bit
