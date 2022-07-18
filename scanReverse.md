Find index of first set bit from MSB.

> Alternatives: [scan], [scanReverse].

<br>

```javascript
bit.scanReverse(x);
// x: an int32
```

```javascript
const bit = require("extra-bit");

bit.scanReverse(13);
// → 13 (1101 ⇒ 3)

bit.scanReverse(5);
// → 2 (101 ⇒ 2)

bit.scanReverse(1);
// → 0 (1 ⇒ 0)
```

<br>
<br>


## References

- [DeBruijn method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn)

[scan]: https://github.com/nodef/extra-bit/wiki/scan
[scanReverse]: https://github.com/nodef/extra-bit/wiki/scanReverse
