Toggles a bit.
[:package:](https://www.npmjs.com/package/@extra-bit/toggle)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/toggle)
[:vhs:](https://asciinema.org/a/337102)
[:moon:](https://www.npmjs.com/package/@extra-bit/toggle.min)
[:scroll:](https://unpkg.com/@extra-bit/toggle/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

<br>

> Alternatives: [toggle], [toggleAs].<br>
> Similar: [get], [set], [toggle].

```javascript
bit.toggle(x, i);
// x: an int32
// i: bit index
```

```javascript
const bit = require("extra-bit");

bit.toggle(6, 0);
// 7 (110,0 ⇒ 111)

bit.toggle(6, 1);
// 4 (110,1 ⇒ 100)

bit.toggle(6, 2);
// 2 (110,2 ⇒ 010)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Toggle%20Bits/C%2B%2B/toggle_bits.cpp)
- [Toggling k-th bit of a number: @GeeksforGeeks](https://www.geeksforgeeks.org/toggling-k-th-bit-number/)
- [How do you set, clear, and toggle a single bit?](https://stackoverflow.com/a/47990/1413259)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[toggle]: https://github.com/nodef/extra-bit/wiki/toggle
[toggleAs]: https://github.com/nodef/extra-bit/wiki/toggleAs
[get]: https://github.com/nodef/extra-bit/wiki/get
[set]: https://github.com/nodef/extra-bit/wiki/set
