Interleaves bits of two int16s.
[:package:](https://www.npmjs.com/package/@extra-bit/interleave)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/interleave)
[:vhs:](https://asciinema.org/a/319593)
[:moon:](https://www.npmjs.com/package/@extra-bit/interleave.min)
[:scroll:](https://unpkg.com/@extra-bit/interleave/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Similar: [merge], [interleave].

<br>

```javascript
bit.interleave(x, y);
// x: first int16
// y: second int16
// → int32
```

```javascript
const bit = require("extra-bit");

bit.interleave(0x0000, 0xFFFF);
// 1431655765 (0x55555555)

bit.interleave(0x1234, 0x1234);
// 51121968 (0x030C0F30)

bit.interleave(0x1234, 0x4321);
// 302845473 (0x120D0E21)
```

<br>
<br>


## References

- [Binary magic method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#InterleaveBMN)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[merge]: https://github.com/nodef/extra-bit/wiki/merge
[interleave]: https://github.com/nodef/extra-bit/wiki/interleave
