# targets
- [fast-json-patch@1.1.1](https://github.com/Starcounter-Jack/JSON-Patch)
- [json-patch@0.5.0](https://github.com/bruth/jsonpatch-js)
- [jsonpatch@3.0.1](https://github.com/dharmafly/jsonpatch.js)
- [jiff@0.7.3](https://github.com/cujojs/jiff)
- [json8-patch@0.4.0](https://github.com/json8/patch)
- [rfc6902@1.2.2](https://github.com/chbrown/rfc6902)
- **[json-patch-touch](https://github.com/mohayonao/json-touch-patch)**

# test case
- [RFC6902 Appendix A.  Examples](https://tools.ietf.org/html/rfc6902)

# benchmark scripts
- https://github.com/mohayonao/json-touch-patch/tree/master/assets/benchmark

# result

_updated: 2016-10-15_

```
# A-1-add-object.js
[A] fast-json-patch    x  2,785,366 ops/sec ±0.76% (86 runs sampled)
[S] <json-touch-patch> x  1,707,038 ops/sec ±2.54% (80 runs sampled)
[D] jiff               x    997,302 ops/sec ±1.14% (88 runs sampled)
[A] json8-patch        x    813,290 ops/sec ±1.04% (86 runs sampled)
[S] jsonpatch          x    749,739 ops/sec ±0.94% (86 runs sampled)
[A] json-patch         x    490,157 ops/sec ±1.06% (86 runs sampled)
[A] rfc6902            x    326,164 ops/sec ±0.86% (85 runs sampled)

# A-2-add-array.js
[A] fast-json-patch    x  1,522,456 ops/sec ±0.94% (84 runs sampled)
[S] <json-touch-patch> x    752,039 ops/sec ±1.01% (85 runs sampled)
[D] jiff               x    572,020 ops/sec ±1.09% (85 runs sampled)
[S] jsonpatch          x    366,218 ops/sec ±0.91% (84 runs sampled)
[A] json-patch         x    218,246 ops/sec ±1.06% (86 runs sampled)
[A] rfc6902            x    180,714 ops/sec ±1.01% (88 runs sampled)
[A] json8-patch        x    113,181 ops/sec ±1.27% (84 runs sampled)

# A-3-remove-object.js
[A] fast-json-patch    x  1,285,277 ops/sec ±0.98% (86 runs sampled)
[S] <json-touch-patch> x    854,844 ops/sec ±1.30% (79 runs sampled)
[A] json8-patch        x    756,663 ops/sec ±1.18% (83 runs sampled)
[D] jiff               x    606,247 ops/sec ±0.91% (83 runs sampled)
[S] jsonpatch          x    477,199 ops/sec ±1.13% (87 runs sampled)
[A] json-patch         x    372,235 ops/sec ±0.93% (87 runs sampled)
[A] rfc6902            x    288,190 ops/sec ±0.80% (87 runs sampled)

# A-4-remove-array.js
[A] fast-json-patch    x  1,428,379 ops/sec ±0.88% (86 runs sampled)
[S] <json-touch-patch> x    723,047 ops/sec ±1.02% (88 runs sampled)
[D] jiff               x    522,315 ops/sec ±1.00% (85 runs sampled)
[S] jsonpatch          x    358,066 ops/sec ±1.32% (84 runs sampled)
[A] json-patch         x    205,735 ops/sec ±1.29% (85 runs sampled)
[A] rfc6902            x    176,420 ops/sec ±0.99% (87 runs sampled)
[A] json8-patch        x    105,730 ops/sec ±1.03% (88 runs sampled)

# A-5-replace.js
[A] fast-json-patch    x  2,910,385 ops/sec ±1.00% (88 runs sampled)
[S] <json-touch-patch> x  1,215,038 ops/sec ±0.98% (80 runs sampled)
[A] json8-patch        x    910,496 ops/sec ±0.93% (86 runs sampled)
[D] jiff               x    753,377 ops/sec ±1.06% (87 runs sampled)
[S] jsonpatch          x    631,673 ops/sec ±1.12% (84 runs sampled)
[A] json-patch         x    458,679 ops/sec ±1.10% (86 runs sampled)
[A] rfc6902            x    332,110 ops/sec ±1.08% (88 runs sampled)

# A-6-move.js
[S] <json-touch-patch> x    352,067 ops/sec ±1.14% (88 runs sampled)
[A] json8-patch        x    306,996 ops/sec ±0.93% (87 runs sampled)
[A] fast-json-patch    x    284,786 ops/sec ±1.00% (85 runs sampled)
[D] jiff               x    270,673 ops/sec ±1.24% (86 runs sampled)
[S] jsonpatch          x    185,800 ops/sec ±0.99% (89 runs sampled)
[A] json-patch         x    173,594 ops/sec ±0.96% (88 runs sampled)
[A] rfc6902            x    126,889 ops/sec ±0.95% (87 runs sampled)

# A-7-move-array.js
[S] <json-touch-patch> x    384,783 ops/sec ±1.06% (85 runs sampled)
[D] jiff               x    331,534 ops/sec ±1.31% (85 runs sampled)
[A] fast-json-patch    x    323,978 ops/sec ±1.05% (89 runs sampled)
[S] jsonpatch          x    180,684 ops/sec ±1.14% (82 runs sampled)
[A] json-patch         x    121,774 ops/sec ±1.11% (85 runs sampled)
[A] rfc6902            x    106,765 ops/sec ±0.90% (86 runs sampled)
[A] json8-patch        x     62,869 ops/sec ±1.10% (87 runs sampled)

# A-8-test-success.js
[A] fast-json-patch    x  1,120,329 ops/sec ±1.07% (86 runs sampled)
[S] <json-touch-patch> x    863,474 ops/sec ±2.26% (81 runs sampled)
[D] jiff               x    431,215 ops/sec ±1.18% (86 runs sampled)
[S] jsonpatch          x    299,871 ops/sec ±1.06% (86 runs sampled)
[A] json-patch         x    167,172 ops/sec ±1.00% (85 runs sampled)
[A] rfc6902            x    151,522 ops/sec ±1.11% (86 runs sampled)
[A] json8-patch        x    134,660 ops/sec ±1.06% (87 runs sampled)
```