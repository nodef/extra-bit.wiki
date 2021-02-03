Finds n-bit [parity].
[:package:](https://www.npmjs.com/package/@extra-bit/parity)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/parity)
[:vhs:](https://asciinema.org/a/319595)
[:moon:](https://www.npmjs.com/package/@extra-bit/parity.min)
[:scroll:](https://unpkg.com/@extra-bit/parity/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Similar: [count], [parity].

<br>

```javascript
bit.parity(x, [n]);
// x: an int32
// n: number of bits (1)
```

```javascript
const bit = require("extra-bit");

bit.parity(7);
// 1 (1,1,1 ⇒ 1)

bit.parity(5);
// 0 (1,0,1 ⇒ 0)

bit.parity(8, 2);
// 2 (10,00 ⇒ 10)

bit.parity(63, 4);
// 12 (11,1111 ⇒ 1100)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[parity]: https://en.wikipedia.org/wiki/Parity_bit
[count]: https://github.com/nodef/extra-bit/wiki/count
