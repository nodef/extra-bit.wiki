Toggles bits as per mask.
[:package:](https://www.npmjs.com/package/@extra-bit/toggle-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/toggle-as)
[:vhs:](https://asciinema.org/a/337103)
[:moon:](https://www.npmjs.com/package/@extra-bit/toggle-as.min)
[:scroll:](https://unpkg.com/@extra-bit/toggle-as/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

<br>

> Alternatives: [toggle], [toggleAs].<br>
> Similar: [get], [set], [toggle].

```javascript
bit.toggleAs(x, m);
// x: an int32
// m: bit mask
```

```javascript
const bit = require("extra-bit");

bit.toggleAs(6, 1);
// 7 (110,000 ⇒ 111)

bit.toggleAs(6, 7);
// 1 (110,111 ⇒ 001)

bit.toggleAs(6, 3);
// 5 (110,011 ⇒ 101)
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
