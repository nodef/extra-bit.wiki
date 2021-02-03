Sets a bit.
[:package:](https://www.npmjs.com/package/@extra-bit/set)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/set)
[:vhs:](https://asciinema.org/a/319599)
[:moon:](https://www.npmjs.com/package/@extra-bit/set.min)
[:scroll:](https://unpkg.com/@extra-bit/set/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Alternatives: [set], [setAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
bit.set(x, i, [f]);
// x: an int32
// i: bit index
// f: bit value (1)
```

```javascript
const bit = require("extra-bit");

bit.set(6, 0, 1);
// 7 (110,0,1 ⇒ 111)

bit.set(6, 2, 1);
// 6 (110,2,1 ⇒ 110)

bit.set(6, 2, 0);
// 2 (110,2,0 ⇒ 010)
```

<br>
<br>


## References

- [Left-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[set]: https://github.com/nodef/extra-bit/wiki/set
[setAs]: https://github.com/nodef/extra-bit/wiki/setAs
[get]: https://github.com/nodef/extra-bit/wiki/get
[toggle]: https://github.com/nodef/extra-bit/wiki/toggle
