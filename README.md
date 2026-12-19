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
opencl.ura
opencl/bindings.ura
opencl/device.ura
```

If the library is missing, `OpenCL::open` fails with a clear reason. `gpu` then tries CUDA.
