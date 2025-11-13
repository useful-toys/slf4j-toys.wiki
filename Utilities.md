This page explains some utility classes provided by `slf4j-toys`.

# Unit Formatter

The `UnitFormatter` class provides static methods to produce human-readable string representations of various measures, including amounts, time durations, memory space, and speeds. The formatter automatically selects the most appropriate unit and applies rounding for better readability.

For example, 100 bytes is represented as "100B", while 10,099 bytes is represented as "10.1kB".

**Memory Space Measures**: The `bytes(long value)` method selects the best unit among bytes (B), kilobytes (kB), megabytes (MB), and gigabytes (GB).

**Execution Time Measures**: The `nanoseconds(long value)` or `nanoseconds(double value)` methods select the best unit among nanoseconds (ns), microseconds (µs), milliseconds (ms), seconds (s), minutes (m), and hours (h).

**Speed Units (Iterations per Time)**: The `iterationsPerSecond(long)` or `iterationsPerSecond(double)` methods select the best unit among steps per second (/s), thousands of steps per second (k/s), and millions of steps per second (M/s).

**Count Units (Iterations)**: The `iterations(long)` and `iterations(double)` methods select the best unit among iterations (no unit), thousands of iterations (k), and millions of iterations (M).

**Examples:**

| Nanoseconds        | `UnitFormatter.nanoseconds()` |
| -----------------: |:-----:|
|                 0  |  0ns  |
|               126  | 126ns |
|             1,464  | 1.5µs |
|         1,356,525  | 1.4ms |
|     1,624,534,526  |  1.6s |
|    25,364,636,544  | 25.4s |
|   657,350,564,575  | 11.0m |
| 8,645,768,936,573  |  2.4h |
