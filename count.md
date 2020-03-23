Counts bits set ([parallel method]).

```javascript
bit.count(x);
// x: an int32
```

```javascript
const bit = require('extra-bit');

bit.count(7);
// 3 (111 => 3)

bit.count(12);
// 2 (1100 => 2)

bit.count(63);
// 6 (111111 => 6)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[parallel method]: http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel
