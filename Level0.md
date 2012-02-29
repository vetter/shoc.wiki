# List of Level 0 Benchmarks

Level 0 tests measure basic hardware feeds and speeds.

* [[BusSpeedDownload and BusSpeedReadback|BusSpeed]] - Measures the bandwidth of the PCIe bus by repeatedly transferring data of various sizes to and from the device.
* [[Device Memory|DeviceMemory]] - Measures device memory bandwidth, including global, constant, and local (shared) memory
* [[Kernel Compilation|KernelCompilation]] - Measures the speed at which the OpenCL implementation compiles various example kernels  
* [[MaxFlops|MaxFlops]] - Measures maximum achievable FLOPS by executing synthetic kernels composed of different combinations of floating-point arithmetic operations
* [[Queue Delay|QueueDelay]] - Measures overhead of the OpenCL implementation's queueing system