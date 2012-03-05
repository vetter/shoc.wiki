# Quality Threshold Clustering (QTC)

**Description**: Measures performance of the Quality Threshold Clustering algorithm.

**Problem Sizes** (number of points, threshold)

* s=1 (8192, 3)
* s=2 (16384, 1)
* s=3 (16384, 3)
* s=4 (32768, 1)

With these sizes, a run on a Tesla C2070, will take approximately: 7, 20, 50, and 1200 seconds respectively

**Precision**: float

**Includes PCIe Transfer Time**: Yes, in [testName]_PCIe measurements

**Parameters**

* --s, preselected problem sizes (overrides all other parameters)
* --PointCount,  point count
* --DataFile, BLAST data input file name
* --Threshold, cluster diameter threshold
* --SaveOutput, save the resulting clusters in different files
* --Verbose, print cluster cardinalities
* --TextureMem, use Texture memory for distance matrix
* --Dense, use the compact storage distance matrix regardless of problem size


**Specific Tests**

* TBD - achieved GFLOPS?
* TBD - achieved GFLOPS
