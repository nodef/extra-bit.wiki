Gets a bit.

```javascript
bit.get(x, i);
// x: an int32
// i: bit index
```

```javascript
const bit = require('extra-bit');

bit.get(6, 0);
// 0 (110,0 => 0)

bit.get(6, 1);
// 1 (110,1 => 1)

bit.get(6, 2);
// 1 (110,2 => 1)
```

### references

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
