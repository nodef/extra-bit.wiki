Set bits as per mask.

> Alternatives: [set], [setAs].<br>
> Similar: [get], [set], [toggle].

<br>

```javascript
setAs(x, m, [f])
// x: an int32
// m: bit mask
// f: bit value (1)
```

```javascript
const xbit = require('extra-bit');

xbit.setAs(8, 2, 1);
// → 10 (0x8 set 0x2 ⇒ 0xA)

xbit.setAs(15, 3, 0);
// → 12 (0xF clear 0x3 ⇒ 0xC)

xbit.setAs(0x1234, 0x430, 1);
// → 5684 (0x1234 set 0x430 ⇒ 0x1634)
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
