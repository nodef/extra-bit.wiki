Reverse all bits.

> Similar: [rotate], [reverse].

<br>

```javascript
bit.reverse(x);
// x: an int32
```

```javascript
const bit = require("extra-bit");

bit.reverse(0xFFFF0000);
// → 65535 (0x0000FFFF)

bit.reverse(0x00AABBCC);
// → 870143232 (0x33DD5500)

bit.reverse(0x1234);
// → 742916096 (0x2C480000)
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ReverseParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[rotate]: https://github.com/nodef/extra-bit/wiki/rotate
[reverse]: https://github.com/nodef/extra-bit/wiki/reverse
