## 2025-05-15 - ZRLE Decoder Optimization
**Learning:** On mobile ARM architectures (Android), graphics decoding performance is heavily impacted by JVM/Native transition overhead and inefficient pixel-by-pixel loops. Increasing zlib buffers to 16KB and leveraging `java.util.Arrays.fill` (which maps to native `memset`) provides significant speedups. Additionally, avoiding integer division and modulo in tight loops by using incremental counters prevents CPU-intensive arithmetic bottlenecks.
**Action:** Always look for bulk memory operations (like `Arrays.fill`) and fast-path buffer reads when dealing with stream-based decoding. Ensure zlib-related buffers are at least 16KB to minimize JNI overhead.

## 2025-05-20 - Hot Path Inlining and Strength Reduction
**Learning:** Inlining the `avail == 0` check in `ZInput.readByte` before calling `fill()` avoids the overhead of a function call for every byte read from the stream. In graphics loops, replacing repeated `/` and `%` operations with incremental counters (`currCol`, `rowBase`) is critical for performance on mobile CPUs where division is expensive.
**Action:** Identify extremely hot methods (called millions of times per frame) and manually inline guards or simplify arithmetic to basic additions.
