Sets a bit (left-shift method).

```javascript
bit.set(x, i, [f]);
// x: an integer
// i: bit index
// f: bit value (1)
```

```javascript
const bit = require('extra-bit');

bit.set(6, 0, 1);
// 7 (110,0,1 => 111)

bit.set(6, 2, 1);
// 6 (110,2,1 => 110)

bit.set(6, 2, 0);
// 2 (110,2,0 => 010)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
