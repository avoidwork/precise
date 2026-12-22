# precise

Nanosecond-precision timer for Node.js using `process.hrtime.bigint()`.

## Installation

```bash
npm install precise
```

## Why precise over `performance.now()`?

`performance.now()` returns a floating-point millisecond value with sub-millisecond fractional parts. **`precise` uses Node.js's `process.hrtime.bigint()` API**, which returns an integer nanosecond count — no floating-point rounding, and monotonic (never goes backwards):

| Method | Return type | Resolution |
|--------|-------------|------------|
| `performance.now()` | float (ms) | ~0.1-1ms (clock-dependent) |
| `precise` | integer (ns) | nanosecond integers (clock-dependent) |

For performance-critical applications measuring code execution, benchmarking, or profiling, the integer nanosecond count can reveal timing differences that the floating-point millisecond value of `performance.now()` cannot represent.

> **Note:** the underlying clock's actual resolution is hardware- and OS-dependent (typically ~1µs on Linux, coarser on Windows). `hrtime.bigint()` reports in nanosecond integers; it does not manufacture precision the clock does not have.

## Using the factory

```javascript
import {precise} from "precise";
const timer = precise().start();
setTimeout(() => console.log(timer.stop().diff()), 1000);
```

## Using the Class

```javascript
import {Precise} from "precise";
const timer = new Precise().start();
setTimeout(() => console.log(timer.stop().diff()), 1000);
```

```javascript
import {Precise} from "precise";
class MyTimer extends Precise {}
```

## Testing

Precise has 100% code coverage. Run `npm test` to verify.

## API

### diff(ms = false)

Returns the time delta between `start()` & `stop()`; setting optional parameter to `true` will return the delta as milliseconds

### elapsed(ms = false)

Returns the elapsed time since `start()` without stopping the timer

### format(ms = false, delta)

Returns a human-readable string of the elapsed time, e.g. `"1h 2m 3s 456ms"`. Optional `delta` parameter allows formatting a custom nanosecond value.

```javascript
const timer = precise().start();
// ... later
timer.stop().format(true); // "0s 62ms"
```

### reset()

Reset a timer

### start()

Starts a timer

### stop()

Stops a timer

## Errors

The timer throws an `Error` on misuse:

- `start()` on an already-started timer: `"Timer has been started"`
- `stop()` before `start()`: `"Timer has not been started"`
- `stop()` on an already-stopped timer: `"Timer has been stopped"`
- `diff()` before `start()` or before `stop()`: `"Timer has not been started"` / `"Timer has not been stopped"`

Use `reset()` to return a timer to its initial state after an error or between measurements.

## License

Copyright (c) 2026 Jason Mulligan
Licensed under the BSD-3 license
