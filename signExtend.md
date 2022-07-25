[Sign extend] [variable bit-width integer].

<br>

```javascript
signExtend(x, [w])
// x: variable bit-width integer
// w: bit width (32)
```

```javascript
const xbit = require('extra-bit');

xbit.signExtend(15, 4);
// → -1 (1111 ⇒ -1)

xbit.signExtend(3, 3);
// → 3  (011 ⇒ 3)

xbit.signExtend(4, 3);
// → -4 (100 ⇒ -4)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[Sign extends]: https://en.wikipedia.org/wiki/Sign_extension
[variable bit-width integer]: https://en.wikipedia.org/wiki/Variable-length_quantity
