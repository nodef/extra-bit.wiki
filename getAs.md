Gets bits as per mask. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bit.getAs(x, m);
// x: an int32
// m: bit mask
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
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:vhs:]: https://asciinema.org/a/319592
[:running:]: https://npm.runkit.com/@extra-bit/get-as
[:package:]: https://www.npmjs.com/package/@extra-bit/get-as
[:moon:]: https://www.npmjs.com/package/@extra-bit/get-as.min
[:ledger:]: https://unpkg.com/@extra-bit/get-as/
