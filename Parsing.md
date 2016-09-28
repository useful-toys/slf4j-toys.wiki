## Purpose

The Meter and Watcher produce short, readable messages  and optionally produces detailed TRACE message for automatic parsing by another diagnoses or supervision tool.
This page explains how to parse details out from the TRACE message.

Example from Watcher TRACE message: '''(may vary according to your logger message pattern)'''

```
TRACE watcher - W{s=...;c=watcher;#=1;t=32614223085474;m=3251616|62390272|908066816;sl=1.0}
TRACE watcher - W{s=...;c=watcher;#=2;t=32615222890857;m=3251616|62390272|908066816;sl=0.5648}
```

Example from Meter TRACE message:
```
DEBUG dao - Started: saveUser; 5,4ms; 5,4MB
TRACE dao - M{s=0384d520796d481db54515ca463375a9;c=dao;n=saveUser;#=1;t0=176148279447222;t1=176148279515994;m=5389720|514850816|7624720384}
INFO dao - OK: saveUser; 1030,9ms; 5,4MB; login=alice; role=admin
TRACE dao - M{s=0384d520796d481db54515ca463375a9;c=dao;n=saveUser;#=1;t0=176148279447222;t1=176148279515994;t2=176149310461406;ctx=[login:alice,role:admin];m=5389720|514850816|7624720384}
```

A message from Watcher starts with `W{` and ends with `}`.
A message from Meter starts with `M{` and ends with `}`.

Each message contains a collection of `key=value` attributes, separated with semicolons `;`.
The value may be a string, a number, a tuple of numbers or a map.

Examples:
 * A string attribute: `W{...;s=e3d707c896404f9ebb89f47d9028f368;...}`
 * A number attribute: `W{...;t=175624948281295;...}` 
 * A tuple of numbers attribute: `W{...;m=13474664|514850816|7624720384;...}`
 * A map attribute: `M{...;ctx=[login:alice,role:admin];...} 

### 
