Get bits at specified index.

> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
get(x, i)
// x: an int32
// i: bit index
```

```javascript
const xbit = require('extra-bit');

xbit.get(6, 0);
// → 0 (110,0 ⇒ 0)

xbit.get(6, 1);
// → 1 (110,1 ⇒ 1)

xbit.get(6, 2);
// → 1 (110,2 ⇒ 1)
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
