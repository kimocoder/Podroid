## 2025-05-15 - ZRLE Decoder Optimization
**Learning:** On mobile ARM architectures (Android), graphics decoding performance is heavily impacted by JVM/Native transition overhead and inefficient pixel-by-pixel loops. Increasing zlib buffers to 16KB and leveraging `java.util.Arrays.fill` (which maps to native `memset`) provides significant speedups. Additionally, avoiding integer division and modulo in tight loops by using incremental counters prevents CPU-intensive arithmetic bottlenecks.
**Action:** Always look for bulk memory operations (like `Arrays.fill`) and fast-path buffer reads when dealing with stream-based decoding. Ensure zlib-related buffers are at least 16KB to minimize JNI overhead.

## 2025-05-16 - Strength Reduction in Pixel Loops
**Learning:** Integer division and modulo are extremely expensive on mobile ARM CPUs (up to 80 cycles vs 1 for addition). In graphics code like VNC/ZRLE, calculating row/column indices with `/` and `%` in the innermost loop is a major bottleneck. Replacing these with incremental `rowBase` and `currCol` counters, combined with `System.arraycopy` or `Arrays.fill` for bulk work, provides substantial frame-rate improvements.
**Action:** Replace all division/modulo and repeated multiplications in tight pixel loops with incremental addition.
