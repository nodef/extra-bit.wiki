Find index of first set bit from LSB.

> Alternatives: [scan], [scanReverse].

<br>

```javascript
bit.scan(x);
// x: an int32
```

```javascript
const bit = require("extra-bit");

bit.scan(7);
// → 0 (111 ⇒ 0)

bit.scan(12);
// → 2 (1100 ⇒ 2)

bit.scan(64);
// → 6 (1000000 ⇒ 6)
```

<br>
<br>


## References

- [Mod37 method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ZerosOnRightModLookup)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-trailing-zeros: @mikolalysenko](https://www.npmjs.com/package/count-trailing-zeros)

[scan]: https://github.com/nodef/extra-bit/wiki/scan
[scanReverse]: https://github.com/nodef/extra-bit/wiki/scanReverse
