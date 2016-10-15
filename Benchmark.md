# targets
- **[json-patch-touch@0.11.0](https://github.com/mohayonao/json-touch-patch)**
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
[A] fast-json-patch    x  3,116,930 ops/sec ±0.87% (88 runs sampled)
[S] <json-touch-patch> x  2,335,792 ops/sec ±0.95% (89 runs sampled)
[D] jiff               x  1,085,916 ops/sec ±0.68% (88 runs sampled)
[A] json8-patch        x    874,707 ops/sec ±0.66% (89 runs sampled)
[S] jsonpatch          x    760,493 ops/sec ±1.07% (89 runs sampled)
[A] json-patch         x    548,317 ops/sec ±0.83% (84 runs sampled)
[A] rfc6902            x    361,661 ops/sec ±0.65% (87 runs sampled)

# A-2-add-array.js
[A] fast-json-patch    x  1,741,141 ops/sec ±0.67% (92 runs sampled)
[S] <json-touch-patch> x  1,118,052 ops/sec ±0.76% (92 runs sampled)
[D] jiff               x    664,709 ops/sec ±1.41% (90 runs sampled)
[S] jsonpatch          x    396,846 ops/sec ±0.79% (86 runs sampled)
[A] json-patch         x    252,728 ops/sec ±0.63% (92 runs sampled)
[A] rfc6902            x    201,437 ops/sec ±0.81% (90 runs sampled)
[A] json8-patch        x    128,290 ops/sec ±0.79% (89 runs sampled)

# A-3-remove-object.js
[A] fast-json-patch    x  1,436,260 ops/sec ±0.68% (91 runs sampled)
[S] <json-touch-patch> x  1,119,233 ops/sec ±0.72% (92 runs sampled)
[A] json8-patch        x    809,170 ops/sec ±0.72% (91 runs sampled)
[D] jiff               x    679,935 ops/sec ±0.62% (93 runs sampled)
[S] jsonpatch          x    547,188 ops/sec ±1.03% (86 runs sampled)
[A] json-patch         x    433,964 ops/sec ±1.01% (91 runs sampled)
[A] rfc6902            x    317,962 ops/sec ±0.94% (92 runs sampled)

# A-4-remove-array.js
[A] fast-json-patch    x  1,632,872 ops/sec ±0.66% (91 runs sampled)
[S] <json-touch-patch> x  1,027,885 ops/sec ±0.60% (90 runs sampled)
[D] jiff               x    589,923 ops/sec ±1.04% (86 runs sampled)
[S] jsonpatch          x    402,317 ops/sec ±0.68% (94 runs sampled)
[A] json-patch         x    242,102 ops/sec ±0.55% (93 runs sampled)
[A] rfc6902            x    191,814 ops/sec ±0.65% (94 runs sampled)
[A] json8-patch        x    123,581 ops/sec ±0.80% (87 runs sampled)

# A-5-replace.js
[A] fast-json-patch    x  3,305,865 ops/sec ±0.66% (90 runs sampled)
[S] <json-touch-patch> x  1,925,299 ops/sec ±0.74% (88 runs sampled)
[A] json8-patch        x  1,046,148 ops/sec ±0.78% (89 runs sampled)
[D] jiff               x    983,519 ops/sec ±0.69% (92 runs sampled)
[S] jsonpatch          x    705,295 ops/sec ±0.80% (91 runs sampled)
[A] json-patch         x    515,738 ops/sec ±1.50% (92 runs sampled)
[A] rfc6902            x    375,882 ops/sec ±0.69% (91 runs sampled)

# A-6-move.js
[S] <json-touch-patch> x    420,531 ops/sec ±0.60% (93 runs sampled)
[A] json8-patch        x    346,114 ops/sec ±0.76% (91 runs sampled)
[A] fast-json-patch    x    324,786 ops/sec ±0.61% (92 runs sampled)
[D] jiff               x    296,539 ops/sec ±1.20% (93 runs sampled)
[S] jsonpatch          x    201,139 ops/sec ±0.73% (92 runs sampled)
[A] json-patch         x    200,979 ops/sec ±0.70% (93 runs sampled)
[A] rfc6902            x    141,417 ops/sec ±0.75% (94 runs sampled)

# A-7-move-array.js
[S] <json-touch-patch> x    514,958 ops/sec ±0.92% (85 runs sampled)
[D] jiff               x    387,056 ops/sec ±0.80% (89 runs sampled)
[A] fast-json-patch    x    323,605 ops/sec ±0.65% (92 runs sampled)
[S] jsonpatch          x    195,491 ops/sec ±0.85% (93 runs sampled)
[A] json-patch         x    140,387 ops/sec ±0.68% (89 runs sampled)
[A] rfc6902            x    116,924 ops/sec ±0.79% (89 runs sampled)
[A] json8-patch        x     72,197 ops/sec ±1.27% (92 runs sampled)

# A-8-test-success.js
[S] <json-touch-patch> x  1,362,230 ops/sec ±0.56% (94 runs sampled)
[A] fast-json-patch    x  1,260,267 ops/sec ±0.81% (93 runs sampled)
[D] jiff               x    466,781 ops/sec ±0.76% (89 runs sampled)
[S] jsonpatch          x    343,832 ops/sec ±0.70% (89 runs sampled)
[A] json-patch         x    181,062 ops/sec ±0.82% (90 runs sampled)
[A] rfc6902            x    166,861 ops/sec ±0.64% (92 runs sampled)
[A] json8-patch        x    154,822 ops/sec ±1.13% (92 runs sampled)
```