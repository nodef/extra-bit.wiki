Rotates bits.
[:package:](https://www.npmjs.com/package/@extra-bit/rotate)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/rotate)
[:vhs:](https://asciinema.org/a/337097)
[:moon:](https://www.npmjs.com/package/@extra-bit/rotate.min)
[:scroll:](https://unpkg.com/@extra-bit/rotate/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Similar: [rotate], [reverse].

<br>

```javascript
bit.rotate(x, [n]);
// x: an int32
// n: rotate amount (+ve: left, -ve: right)
```

```javascript
const bit = require("extra-bit");

bit.rotate(0x11112222, 4);
// 286401057 (0x11122221)

bit.rotate(0x11112222, -4);
// 554766882 (0x21111222)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Rotate%20Bits/C%2B%2B/rotate_bits.cpp)
- [Rotate bits of an integer: GeeksforGeeks](https://www.geeksforgeeks.org/rotate-bits-of-an-integer/)
- [Implementing circular shifts: Circular shift](https://en.wikipedia.org/wiki/Circular_shift#Implementing_circular_shifts)
- [Rotate: Bitwise operation](https://en.wikipedia.org/wiki/Bitwise_operation#Rotate)

[rotate]: https://github.com/nodef/extra-bit/wiki/rotate
[reverse]: https://github.com/nodef/extra-bit/wiki/reverse
