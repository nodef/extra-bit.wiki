Merges bits as per mask.
[:package:](https://www.npmjs.com/package/@extra-bit/merge)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/merge)
[:vhs:](https://asciinema.org/a/319594)
[:moon:](https://www.npmjs.com/package/@extra-bit/merge.min)
[:scroll:](https://unpkg.com/@extra-bit/merge/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Similar: [merge], [interleave].

<br>

```javascript
bit.merge(x, y, m);
// x: first int32
// y: second int32
// m: bit mask (0 ⇒ from x)
```

```javascript
const bit = require("extra-bit");

bit.merge(0x12, 0x24, 0x0F);
// 20 (0x14)

bit.merge(0x1234, 0xABCD, 0x0F0F);
// 6973 (0x1B3D)

bit.merge(0xAAAA, 0xBBBB, 0x3333);
// 48059 (0xBBBB)
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#MaskedMerge)

[merge]: https://github.com/nodef/extra-bit/wiki/merge
[interleave]: https://github.com/nodef/extra-bit/wiki/interleave
