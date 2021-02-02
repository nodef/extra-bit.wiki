[Sign extends] [variable bit-width integer]. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
bit.signExtend(x, [w]);
// x: variable bit-width integer
// w: bit width (32)
```

```javascript
const bit = require("extra-bit");

bit.signExtend(15, 4);
// -1 (1111 => -1)

bit.signExtend(3, 3);
// 3  (011 => 3)

bit.signExtend(4, 3);
// -4 (100 => -4)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[Sign extends]: https://en.wikipedia.org/wiki/Sign_extension
[variable bit-width integer]: https://en.wikipedia.org/wiki/Variable-length_quantity
[:running:]: https://npm.runkit.com/@extra-bit/sign-extend
[:vhs:]: https://asciinema.org/a/319601
[:package:]: https://www.npmjs.com/package/@extra-bit/sign-extend
[:moon:]: https://www.npmjs.com/package/@extra-bit/sign-extend.min
[:ledger:]: https://unpkg.com/@extra-bit/sign-extend/
