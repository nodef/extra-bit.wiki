Sets bits as per mask ([not method]).

```javascript
bit.setAs(x, m, [f]);
// x: an integer
// m: bit mask
// f: bit value (1)
```

```javascript
const bit = require('extra-bit');

bit.setAs(8, 2, 1);
// 10 (0x8 set 0x2 => 0xA)

bit.setAs(15, 3, 0);
// 12 (0xF clear 0x3 => 0xC)

bit.setAs(0x1234, 0x430, 1);
// 5684 (0x1234 set 0x430 => 0x1634)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[not method]: http://graphics.stanford.edu/~seander/bithacks.html#ConditionalSetOrClearBitsWithoutBranching
