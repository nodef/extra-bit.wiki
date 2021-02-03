Swaps bit sequences.
[:package:](https://www.npmjs.com/package/@extra-bit/swap)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/swap)
[:vhs:](https://asciinema.org/a/319612)
[:moon:](https://www.npmjs.com/package/@extra-bit/swap.min)
[:scroll:](https://unpkg.com/@extra-bit/swap/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

<br>

```javascript
bit.swap(x, i, j, [n]);
// x: an int32
// i: first bit index
// j: second bit index
// n: bit width (1)
```

```javascript
const bit = require("extra-bit");

bit.swap(6, 1, 0);
// 5 (110 ⇒ 101)

bit.swap(0x1234, 8, 4, 4);
// 4900 (0x1234 ⇒ 0x1324)

bit.swap(0x4AAB, 8, 0, 8);
// 43850 (0x4AAB ⇒ 0xAB4A)
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#SwappingBitsXOR)
