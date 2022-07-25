Interleave bits of two int16s.

> Similar: [merge], [interleave].

<br>

```javascript
interleave(x, y)
// x: first int16
// y: second int16
// → int32
```

```javascript
const xbit = require('extra-bit');

xbit.interleave(0x0000, 0xFFFF);
// → 1431655765 (0x55555555)

xbit.interleave(0x1234, 0x1234);
// → 51121968 (0x030C0F30)

xbit.interleave(0x1234, 0x4321);
// → 302845473 (0x120D0E21)
```

<br>
<br>


## References

- [Binary magic method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#InterleaveBMN)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[merge]: https://github.com/nodef/extra-bit/wiki/merge
[interleave]: https://github.com/nodef/extra-bit/wiki/interleave
