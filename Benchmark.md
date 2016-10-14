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
```
# A-1-add-object.js
[A] fast-json-patch    x 2,761,712 ops/sec ±1.11% (88 runs sampled)
[S] <json-touch-patch> x 1,105,053 ops/sec ±0.94% (87 runs sampled)
[D] jiff               x   980,725 ops/sec ±1.58% (86 runs sampled)
[A] json8-patch        x   749,952 ops/sec ±1.03% (87 runs sampled)
[S] jsonpatch          x   723,157 ops/sec ±1.28% (86 runs sampled)
[A] json-patch         x   485,957 ops/sec ±1.03% (84 runs sampled)
[A] rfc6902            x   318,983 ops/sec ±1.39% (84 runs sampled)

# A-2-add-array.js
[A] fast-json-patch    x 1,498,161 ops/sec ±1.52% (86 runs sampled)
[D] jiff               x   584,986 ops/sec ±1.26% (85 runs sampled)
[S] <json-touch-patch> x   496,749 ops/sec ±0.98% (86 runs sampled)
[S] jsonpatch          x   360,443 ops/sec ±1.42% (85 runs sampled)
[A] json-patch         x   221,718 ops/sec ±1.16% (88 runs sampled)
[A] rfc6902            x   180,267 ops/sec ±1.09% (88 runs sampled)
[A] json8-patch        x   108,170 ops/sec ±1.13% (87 runs sampled)

# A-3-remove-object.js
[A] fast-json-patch    x 1,262,347 ops/sec ±0.97% (87 runs sampled)
[A] json8-patch        x   733,759 ops/sec ±1.18% (85 runs sampled)
[S] <json-touch-patch> x   664,004 ops/sec ±1.08% (88 runs sampled)
[D] jiff               x   604,764 ops/sec ±1.68% (83 runs sampled)
[S] jsonpatch          x   523,531 ops/sec ±1.89% (87 runs sampled)
[A] json-patch         x   379,314 ops/sec ±1.07% (88 runs sampled)
[A] rfc6902            x   286,189 ops/sec ±1.07% (89 runs sampled)

# A-4-remove-array.js
[A] fast-json-patch    x 1,420,040 ops/sec ±1.46% (85 runs sampled)
[D] jiff               x   491,097 ops/sec ±1.45% (86 runs sampled)
[S] <json-touch-patch> x   472,283 ops/sec ±0.76% (86 runs sampled)
[S] jsonpatch          x   365,964 ops/sec ±1.19% (82 runs sampled)
[A] json-patch         x   215,691 ops/sec ±0.92% (86 runs sampled)
[A] rfc6902            x   169,006 ops/sec ±1.89% (85 runs sampled)
[A] json8-patch        x   108,461 ops/sec ±1.36% (87 runs sampled)

# A-5-replace.js
[A] fast-json-patch    x 2,866,754 ops/sec ±1.15% (88 runs sampled)
[A] json8-patch        x   988,629 ops/sec ±1.09% (88 runs sampled)
[S] <json-touch-patch> x   948,056 ops/sec ±0.82% (86 runs sampled)
[D] jiff               x   855,088 ops/sec ±1.23% (85 runs sampled)
[S] jsonpatch          x   647,644 ops/sec ±1.14% (87 runs sampled)
[A] json-patch         x   444,298 ops/sec ±1.13% (86 runs sampled)
[A] rfc6902            x   329,595 ops/sec ±1.12% (88 runs sampled)

# A-6-move.js
[A] json8-patch        x   296,915 ops/sec ±0.98% (88 runs sampled)
[A] fast-json-patch    x   276,480 ops/sec ±1.00% (89 runs sampled)
[S] <json-touch-patch> x   269,501 ops/sec ±1.19% (87 runs sampled)
[D] jiff               x   262,053 ops/sec ±1.32% (86 runs sampled)
[S] jsonpatch          x   195,284 ops/sec ±1.05% (87 runs sampled)
[A] json-patch         x   174,669 ops/sec ±1.09% (87 runs sampled)
[A] rfc6902            x   125,840 ops/sec ±1.14% (87 runs sampled)

# A-7-move-array.js
[D] jiff               x   336,758 ops/sec ±1.10% (87 runs sampled)
[A] fast-json-patch    x   327,481 ops/sec ±1.23% (86 runs sampled)
[S] <json-touch-patch> x   269,249 ops/sec ±1.18% (87 runs sampled)
[S] jsonpatch          x   188,162 ops/sec ±1.26% (85 runs sampled)
[A] json-patch         x   122,736 ops/sec ±1.23% (85 runs sampled)
[A] rfc6902            x   103,345 ops/sec ±1.13% (85 runs sampled)
[A] json8-patch        x    61,660 ops/sec ±1.24% (87 runs sampled)

# A-8-test-success.js
[A] fast-json-patch    x 1,084,261 ops/sec ±1.11% (84 runs sampled)
[S] <json-touch-patch> x   465,184 ops/sec ±0.90% (89 runs sampled)
[D] jiff               x   427,512 ops/sec ±1.04% (85 runs sampled)
[S] jsonpatch          x   309,785 ops/sec ±1.48% (87 runs sampled)
[A] json-patch         x   167,997 ops/sec ±1.11% (86 runs sampled)
[A] rfc6902            x   147,497 ops/sec ±1.12% (87 runs sampled)
[A] json8-patch        x   137,375 ops/sec ±1.28% (87 runs sampled)
```