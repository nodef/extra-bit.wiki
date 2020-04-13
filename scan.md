Gets index of first set bit from LSB.

```javascript
bit.scan(x);
// x: an int32
```

```javascript
const bit = require('extra-bit');

bit.scan(7);
// 0 (111 => 0)

bit.scan(12);
// 2 (1100 => 2)

bit.scan(64);
// 6 (1000000 => 6)
```

### references

- [Mod37 method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ZerosOnRightModLookup)
