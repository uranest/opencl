# opencl

OpenCL for Ura.

Find a GPU platform and read the device name.

## Use

```
use "@/core"
use "@/opencl"

fn main() i32:
    match OpenCL::open():
        case ok(gpu):
            io::out($"{gpu.name()}\n")
        case fail(why):
            io::err($"{why}\n")
            return 1
    return 0
```

The machine needs OpenCL, and a GPU device on some platform.

## Files

```
_.ura
bindings/_.ura
device/_.ura
```

If the library is missing, `OpenCL::open` fails with a clear reason. `gpu` then tries CUDA.

## Examples

This is a reusable library. It stays in [uranest](https://github.com/uranest).
Apps and demos that use it live on [mohammedhrima](https://github.com/mohammedhrima).
