# targets
- **[json-patch-touch@0.10.2](https://github.com/mohayonao/json-touch-patch)**
- [fast-json-patch@1.1.1](https://github.com/Starcounter-Jack/JSON-Patch)
- [json-patch@0.5.0](https://github.com/bruth/jsonpatch-js)
- [jsonpatch@3.0.1](https://github.com/dharmafly/jsonpatch.js)
- [jiff@0.7.3](https://github.com/cujojs/jiff)
- [json8-patch@0.4.0](https://github.com/json8/patch)
- [rfc6902@1.2.2](https://github.com/chbrown/rfc6902)

# test case
- [RFC6902 Appendix A.  Examples](https://tools.ietf.org/html/rfc6902)

# benchmark scripts
- https://github.com/mohayonao/json-touch-patch/tree/master/assets/benchmark

# result

_updated: 2016-10-15_

```
# A-1-add-object.js
[A] fast-json-patch    x  2,794,674 ops/sec ±0.82% (87 runs sampled)
[S] <json-touch-patch> x  1,572,216 ops/sec ±2.54% (79 runs sampled)
[D] jiff               x    962,462 ops/sec ±1.11% (86 runs sampled)
[A] json8-patch        x    814,798 ops/sec ±1.00% (85 runs sampled)
[S] jsonpatch          x    787,113 ops/sec ±0.93% (87 runs sampled)
[A] json-patch         x    484,380 ops/sec ±1.10% (85 runs sampled)
[A] rfc6902            x    326,870 ops/sec ±0.87% (89 runs sampled)

# A-2-add-array.js
[A] fast-json-patch    x  1,544,402 ops/sec ±0.88% (86 runs sampled)
[S] <json-touch-patch> x    754,296 ops/sec ±0.97% (88 runs sampled)
[D] jiff               x    553,732 ops/sec ±0.85% (85 runs sampled)
[S] jsonpatch          x    380,352 ops/sec ±1.15% (86 runs sampled)
[A] json-patch         x    218,544 ops/sec ±0.85% (85 runs sampled)
[A] rfc6902            x    181,635 ops/sec ±0.88% (89 runs sampled)
[A] json8-patch        x    113,946 ops/sec ±0.94% (86 runs sampled)

# A-3-remove-object.js
[A] fast-json-patch    x  1,084,389 ops/sec ±0.99% (85 runs sampled)
[S] <json-touch-patch> x    725,721 ops/sec ±1.57% (81 runs sampled)
[A] json8-patch        x    701,401 ops/sec ±0.94% (88 runs sampled)
[D] jiff               x    598,538 ops/sec ±0.92% (87 runs sampled)
[S] jsonpatch          x    536,646 ops/sec ±1.20% (81 runs sampled)
[A] json-patch         x    384,945 ops/sec ±0.91% (87 runs sampled)
[A] rfc6902            x    286,502 ops/sec ±1.08% (86 runs sampled)

# A-4-remove-array.js
[A] fast-json-patch    x  1,449,452 ops/sec ±1.16% (85 runs sampled)
[S] <json-touch-patch> x    731,775 ops/sec ±1.22% (87 runs sampled)
[D] jiff               x    511,773 ops/sec ±1.07% (85 runs sampled)
[S] jsonpatch          x    386,259 ops/sec ±0.98% (86 runs sampled)
[A] json-patch         x    211,514 ops/sec ±1.20% (89 runs sampled)
[A] rfc6902            x    173,795 ops/sec ±0.99% (88 runs sampled)
[A] json8-patch        x    108,763 ops/sec ±1.23% (85 runs sampled)

# A-5-replace.js
[A] fast-json-patch    x  2,918,264 ops/sec ±1.11% (88 runs sampled)
[S] <json-touch-patch> x  1,211,008 ops/sec ±1.25% (87 runs sampled)
[A] json8-patch        x    981,267 ops/sec ±0.89% (83 runs sampled)
[D] jiff               x    835,130 ops/sec ±0.90% (88 runs sampled)
[S] jsonpatch          x    703,701 ops/sec ±1.03% (84 runs sampled)
[A] json-patch         x    466,054 ops/sec ±1.02% (87 runs sampled)
[A] rfc6902            x    336,755 ops/sec ±1.01% (85 runs sampled)

# A-6-move.js
[A] json8-patch        x    316,812 ops/sec ±0.96% (89 runs sampled)
[S] <json-touch-patch> x    297,568 ops/sec ±1.23% (86 runs sampled)
[A] fast-json-patch    x    276,520 ops/sec ±0.90% (86 runs sampled)
[D] jiff               x    253,745 ops/sec ±1.03% (87 runs sampled)
[S] jsonpatch          x    198,614 ops/sec ±1.04% (85 runs sampled)
[A] json-patch         x    177,862 ops/sec ±0.94% (87 runs sampled)
[A] rfc6902            x    127,121 ops/sec ±0.92% (87 runs sampled)

# A-7-move-array.js
[S] <json-touch-patch> x    386,316 ops/sec ±0.98% (87 runs sampled)
[D] jiff               x    334,614 ops/sec ±0.97% (87 runs sampled)
[A] fast-json-patch    x    324,789 ops/sec ±0.98% (85 runs sampled)
[S] jsonpatch          x    189,807 ops/sec ±1.11% (85 runs sampled)
[A] json-patch         x    123,564 ops/sec ±1.22% (86 runs sampled)
[A] rfc6902            x    105,751 ops/sec ±1.00% (85 runs sampled)
[A] json8-patch        x     64,799 ops/sec ±1.04% (87 runs sampled)

# A-8-test-success.js
[A] fast-json-patch    x  1,113,822 ops/sec ±0.96% (85 runs sampled)
[S] <json-touch-patch> x    860,182 ops/sec ±2.01% (86 runs sampled)
[D] jiff               x    438,853 ops/sec ±1.16% (89 runs sampled)
[S] jsonpatch          x    321,766 ops/sec ±1.07% (85 runs sampled)
[A] json-patch         x    161,346 ops/sec ±1.05% (87 runs sampled)
[A] rfc6902            x    149,344 ops/sec ±0.95% (89 runs sampled)
[A] json8-patch        x    138,463 ops/sec ±0.86% (88 runs sampled)
```