Reverses all bits.

```javascript
bit.reverse(x);
// x: an int32
```

```javascript
const bit = require('extra-bit');

bit.reverse(0xFFFF0000);
// 65535 (0xFFFF0000 => 0x0000FFFF)

bit.reverse(0x00AABBCC);
// 870143232 (0x00AABBCC => 0x33DD5500)

bit.reverse(0x1234);
// 742916096 (0x00001234 => 0x2C480000)
```

### references

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ReverseParallel)
