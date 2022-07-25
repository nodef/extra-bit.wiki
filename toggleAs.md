Toggle bits as per mask.

<br>

> Alternatives: [toggle], [toggleAs].<br>
> Similar: [get], [set], [toggle].

```javascript
toggleAs(x, m)
// x: an int32
// m: bit mask
```

```javascript
const xbit = require('extra-bit');

xbit.toggleAs(6, 1);
// → 7 (110,000 ⇒ 111)

xbit.toggleAs(6, 7);
// → 1 (110,111 ⇒ 001)

xbit.toggleAs(6, 3);
// → 5 (110,011 ⇒ 101)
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
