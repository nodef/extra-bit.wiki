Toggles bits as per mask. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
bit.toggleAs(x, m);
// x: an int32
// m: bit mask
```

```javascript
const bit = require('extra-bit');

bit.toggleAs(6, 1);
// 7 (110,000 => 111)

bit.toggleAs(6, 7);
// 1 (110,111 => 001)

bit.toggleAs(6, 3);
// 5 (110,011 => 101)
```

### references

- [Not method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ConditionalSetOrClearBitsWithoutBranching)

[:running:]: https://npm.runkit.com/@extra-bit/set-as
[:vhs:]: https://asciinema.org/a/319600
[:package:]: https://www.npmjs.com/package/@extra-bit/set-as
[:moon:]: https://www.npmjs.com/package/@extra-bit/set-as.min
[:ledger:]: https://unpkg.com/@extra-bit/set-as/
[:running:]: https://npm.runkit.com/@extra-bit/toggle-as
[:package:]: https://www.npmjs.com/package/@extra-bit/toggle-as
[:moon:]: https://www.npmjs.com/package/@extra-bit/toggle-as.min
[:ledger:]: https://unpkg.com/@extra-bit/toggle-as/
