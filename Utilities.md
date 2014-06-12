This page explains some utility classes packaged within Slf4J-Toys.

# Unit Formatter

The class `UnitFormatter` groups static methods intended to produce easy readable string representation of _amount_, _time_, _space_ and _speed_ measures. The formatter chooses a proper unit of measure and a proper number rounding to enhance readability, but may loose precision.

For example 100 bytes is represented as 100B, while 10,099 bytes is represented as 10,1kB.

The unit formatter is implemented by 

**Memory space measures**. The method `bytes(long value)` chooses the best unit among _bytes_ (B), _kilobytes_ (kB), _megabytes_ (MB), _gigabytes_ (GB). 

**Execution time measures**. The methods `nanoseconds(long value)` or `nanoseconds(double value)` choose the best unit among _nanoseconds_ (ns), _microseconds_ (us), _milliseconds_ (ms), _seconds_ (s), _minutes_ (m) and _hours_ (h).

**Speed units**, or iterations per time. The methods `iterationsPerSecond(long)` or `iterationsPerSecond(double)` choose the best unit among _steps per second_ (/s), _thousands steps per second_ (k/s), _million steps per second_ (M/s).

**Count units**, or iterations. The methods `iterations(long)` and `iterations(double)` choose the best unit among _iterations_ (no unit), _thousands-iterations_ (k) and _million-iterations_ (M).

