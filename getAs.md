Gets bits as per mask. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
bit.getAs(x, m);
// x: an int32
// m: bit mask
```

```javascript
const bit = require("extra-bit");

bit.getAs(6, 4);
// 4 (110,100 => 100)

bit.getAs(6, 7);
// 6 (110,111 => 110)

bit.getAs(6, 5);
// 4 (110,101 => 100)
```

<br>
<br>


## References

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:running:]: https://npm.runkit.com/@extra-bit/get-as
[:package:]: https://www.npmjs.com/package/@extra-bit/get-as
[:moon:]: https://www.npmjs.com/package/@extra-bit/get-as.min
[:ledger:]: https://unpkg.com/@extra-bit/get-as/
[:vhs:]: https://asciinema.org/a/337106
[get]: https://github.com/nodef/extra-bit/wiki/get
[getAs]: https://github.com/nodef/extra-bit/wiki/getAs
[set]: https://github.com/nodef/extra-bit/wiki/set
[toggle]: https://github.com/nodef/extra-bit/wiki/toggle
