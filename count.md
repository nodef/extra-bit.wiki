Counts bits set.
[:package:](https://www.npmjs.com/package/@extra-bit/count)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/count)
[:vhs:](https://asciinema.org/a/319591)
[:moon:](https://www.npmjs.com/package/@extra-bit/count.min)
[:scroll:](https://unpkg.com/@extra-bit/count/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Similar: [count], [parity].

<br>

```javascript
bit.count(x);
// x: an int32
```

```javascript
const bit = require("extra-bit");

bit.count(7);
// 3 (111 ⇒ 3)

bit.count(12);
// 2 (1100 ⇒ 2)

bit.count(63);
// 6 (111111 ⇒ 6)
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[count]: https://github.com/nodef/extra-bit/wiki/count
[parity]: https://github.com/nodef/extra-bit/wiki/parity
