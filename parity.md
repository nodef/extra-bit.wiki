Calculate n-bit [parity].

> Similar: [count], [parity].

<br>

```javascript
parity(x, [n])
// x: an int32
// n: number of bits (1)
```

```javascript
const xbit = require('extra-bit');

xbit.parity(7);
// → 1 (1,1,1 ⇒ 1)

xbit.parity(5);
// → 0 (1,0,1 ⇒ 0)

xbit.parity(8, 2);
// → 2 (10,00 ⇒ 10)

xbit.parity(63, 4);
// → 12 (11,1111 ⇒ 1100)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[parity]: https://en.wikipedia.org/wiki/Parity_bit
[count]: https://github.com/nodef/extra-bit/wiki/count
