**GPU**: NVidia GeForce 1080Ti 3584 core (SP), 112 core (DP).
**OS**: Ubuntu 16.04 LTS x64  
**Compiler**: nvcc 9.1 (CUDA 9.1)

**Compilation**: nvcc -O2 main.cu  
**Profiling**: nvprof ./a.out  

Rows - number of ticks.  
Columns - block size in CUDA. Last column - better result on CPU with OpenMP.  
In cells, the time in ms.  

In this task there is no work with GPU RAM, so it makes sense to use the smallest block size. We see that starting from a grid of 100x100, we get better performance than 4 CPU core. It is important to remember that the GeForce 1080Ti is a consumer GPU, therefore, the double/single precision rate is 1/32 (112 DP core). For server GPU Tesla rate is 1/2. I used linear threading over data. I think that 2D grouping should improve performance, because of the symmetry of the task.

|       |    32   |    64   |   128   |   256   |   512   |  1024   | OpenMP |
|------:|--------:|--------:|--------:|--------:|--------:|--------:|-------:|
|   10  |   392   |   426   |   426   |   426   |   426   |   426   |    73  |
|   25  |   397   |   428   |   428   |   535   |  1036   |  1296   |   179  | 
|  100  |   528   |   533   |   535   |   576   |   607   |  1024   |   714  |
|  250  |  1118   |  1062   |  1062   |  1180   |  1551   |  1533   |  1706  |
|  500  |  2111   |  2088   |  2192   |  2364   |  2322   |  3922   |  4007  |
| 1000  |  4584   |  4682   |  4659   |  4387   |  4398   | 14241   | 12174  |