# List of Level 2 Benchmarks
  * [[S3D|S3D]] - Measures performance for S3D's getrates kernel.  Getrates computes the rate of various chemical reactions across a regular 3D grid.
  * [[QTC|QTC]] - Measures performance of the quality threshold clustering algorithm.

# Problem Sizes
SHOC contains several predefined problem sizes, specified with the -s parameter.  The sizes are as follows:

1 - CPUs

2 - Mobile/Integrated GPUs

3 - Discrete GPUs (e.g. GeForce 8 series)

4 - HPC-Focused or Large Memory GPUs (e.g. Tesla Series)


Based on these 4 classes, discrete problem sizes are defined for each benchmark.  These sizes represent an attempt to fully stress the hardware, but also enable the suite to run in a reasonable amount of time.