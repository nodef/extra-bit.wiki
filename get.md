Gets a bit. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
bit.get(x, i);
// x: an int32
// i: bit index
```

```javascript
const bit = require("extra-bit");

bit.get(6, 0);
// 0 (110,0 => 0)

bit.get(6, 1);
// 1 (110,1 => 1)

bit.get(6, 2);
// 1 (110,2 => 1)
```

<br>
<br>


## References

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:running:]: https://npm.runkit.com/@extra-bit/get
[:vhs:]: https://asciinema.org/a/319592
[:package:]: https://www.npmjs.com/package/@extra-bit/get
[:moon:]: https://www.npmjs.com/package/@extra-bit/get.min
[:ledger:]: https://unpkg.com/@extra-bit/get/
[get]: https://github.com/nodef/extra-bit/wiki/get
[getAs]: https://github.com/nodef/extra-bit/wiki/getAs
[set]: https://github.com/nodef/extra-bit/wiki/set
[toggle]: https://github.com/nodef/extra-bit/wiki/toggle
