Get bits as per mask.

> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
getAs(x, m)
// x: an int32
// m: bit mask
```

```javascript
const xbit = require('extra-bit');

xbit.getAs(6, 4);
// → 4 (110,100 ⇒ 100)

xbit.getAs(6, 7);
// → 6 (110,111 ⇒ 110)

xbit.getAs(6, 5);
// → 4 (110,101 ⇒ 100)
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
