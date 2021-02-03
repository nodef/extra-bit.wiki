Sets bits as per mask.
[:package:](https://www.npmjs.com/package/@extra-bit/set-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/set-as)
[:vhs:](https://asciinema.org/a/319600)
[:moon:](https://www.npmjs.com/package/@extra-bit/set-as.min)
[:scroll:](https://unpkg.com/@extra-bit/set-as/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Alternatives: [set], [setAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
bit.setAs(x, m, [f]);
// x: an int32
// m: bit mask
// f: bit value (1)
```

```javascript
const bit = require("extra-bit");

bit.setAs(8, 2, 1);
// 10 (0x8 set 0x2 ⇒ 0xA)

bit.setAs(15, 3, 0);
// 12 (0xF clear 0x3 ⇒ 0xC)

bit.setAs(0x1234, 0x430, 1);
// 5684 (0x1234 set 0x430 ⇒ 0x1634)
```

<br>
<br>


## References

- [Not method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ConditionalSetOrClearBitsWithoutBranching)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[set]: https://github.com/nodef/extra-bit/wiki/set
[setAs]: https://github.com/nodef/extra-bit/wiki/setAs
[get]: https://github.com/nodef/extra-bit/wiki/get
[toggle]: https://github.com/nodef/extra-bit/wiki/toggle
