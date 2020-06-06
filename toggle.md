Toggles a bit. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bit.toggle(x, i);
// x: an int32
// i: bit index
```

```javascript
const bit = require('extra-bit');

bit.toggle(6, 0);
// 7 (110,0 => 111)

bit.toggle(6, 1);
// 4 (110,1 => 100)

bit.toggle(6, 2);
// 2 (110,2 => 010)
```

### references

- [Left-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)

[:running:]: https://npm.runkit.com/@extra-bit/set
[:vhs:]: https://asciinema.org/a/319599
[:package:]: https://www.npmjs.com/package/@extra-bit/set
[:moon:]: https://www.npmjs.com/package/@extra-bit/set.min
[:ledger:]: https://unpkg.com/@extra-bit/set/
[:running:]: https://npm.runkit.com/@extra-bit/toggle
[:package:]: https://www.npmjs.com/package/@extra-bit/toggle
[:moon:]: https://www.npmjs.com/package/@extra-bit/toggle.min
[:ledger:]: https://unpkg.com/@extra-bit/toggle/
