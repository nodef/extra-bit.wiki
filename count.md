Count bits set.

> Similar: [count], [parity].

<br>

```javascript
count(x)
// x: an int32
```

```javascript
const xbit = require('extra-bit');

xbit.count(7);
// → 3 (111 ⇒ 3)

xbit.count(12);
// → 2 (1100 ⇒ 2)

xbit.count(63);
// → 6 (111111 ⇒ 6)
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[count]: https://github.com/nodef/extra-bit/wiki/count
[parity]: https://github.com/nodef/extra-bit/wiki/parity
