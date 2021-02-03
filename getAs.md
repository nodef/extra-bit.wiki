Gets bits as per mask.
[:package:](https://www.npmjs.com/package/@extra-bit/get-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-bit)
[:running:](https://npm.runkit.com/@extra-bit/get-as)
[:vhs:](https://asciinema.org/a/337106)
[:moon:](https://www.npmjs.com/package/@extra-bit/get-as.min)
[:scroll:](https://unpkg.com/@extra-bit/get-as/)
[:newspaper:](https://nodef.github.io/extra-bit/)
[:blue_book:](https://github.com/nodef/extra-bit/wiki/)

> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
bit.getAs(x, m);
// x: an int32
// m: bit mask
```

```javascript
const bit = require("extra-bit");

bit.getAs(6, 4);
// 4 (110,100 ⇒ 100)

bit.getAs(6, 7);
// 6 (110,111 ⇒ 110)

bit.getAs(6, 5);
// 4 (110,101 ⇒ 100)
```

<br>
<br>


## References

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[get]: https://github.com/nodef/extra-bit/wiki/get
[getAs]: https://github.com/nodef/extra-bit/wiki/getAs
[set]: https://github.com/nodef/extra-bit/wiki/set
[toggle]: https://github.com/nodef/extra-bit/wiki/toggle
