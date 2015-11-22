This page explains some utility classes packaged within SLF4J-TOYS.

# Unit Formatter

The class `UnitFormatter` groups static methods that produce readable string representation of _amount_, _time_, _space_ and _speed_ measures. The formatter chooses unit and rounding for better readability.

For example 100 bytes is represented as 100B, while 10,099 bytes is represented as 10,1kB.

**Memory space measures**. The method `bytes(long value)` chooses the best unit among _bytes_ (B), _kilobytes_ (kB), _megabytes_ (MB), _gigabytes_ (GB). 

**Execution time measures**. The methods `nanoseconds(long value)` or `nanoseconds(double value)` choose the best unit among _nanoseconds_ (ns), _microseconds_ (us), _milliseconds_ (ms), _seconds_ (s), _minutes_ (m) and _hours_ (h).

**Speed units**, or iterations per time. The methods `iterationsPerSecond(long)` or `iterationsPerSecond(double)` choose the best unit among _steps per second_ (/s), _thousands steps per second_ (k/s), _million steps per second_ (M/s).

**Count units**, or iterations. The methods `iterations(long)` and `iterations(double)` choose the best unit among _iterations_ (no unit), _thousands-iterations_ (k) and _million-iterations_ (M).

**Examples:**

| Nanoseconds        | UnitFormatter.nanoseconds() |
| -----------------: |:-----:|
|                 0  |  0ns  |
|               126  | 126ns |
|             1.464  | 1,5us |
|         1.356.525  | 1,4ms |
|     1.624.534.526  |  1,6s |
|    25.364.636.544  | 25,4s |
|   657.350.564.575  | 11,0m |
| 8.645.768.936.573  |  2,4h |

