**CPU**: Core i7-2700, 4 core, 3.5GHz  
**OS**: Ubuntu 17.10 x64  
**Compilers**: icc 18.0.1  
**Profiler**: perf

I tried to vectorize the version [without if statement in the inner loop](https://github.com/sergii-mamedov/st-tasks/commit/4db6161c26d6f6649d0709f5e1f0072a84270132). For this code, OpenMP + SIMD is activated if we compile its icc. It was important to use clause lastprivate and __restrict__ for pointers. It was possible to understand this by reading the reports obtained during compilation with the flag "-qopt-report=5". The rest of the compilers could not compile the code with the support of both technologies.

Test Cases (TC):
1. #pragma omp parallel for num_threads(numThreads) - line 44
2. #pragma omp parallel for simd num_threads(numThreads) lastprivate(x0, y0, px0, py0, n, index, x1, px1, y1, py1, px2, py2) - line 44

To analyze the performance, I used the perf profiler. Each build was run 5 times to improve accuracy.

Results:

| version |  1 core | 2 cores | 3 cores | 4 cores |
|:-------:|--------:|--------:|--------:|--------:|
|   tc 1  |  7,765  |  3,887  |  2,592  |  1,973  |
|   tc 2  |  1,989  |  0,997  |  0,664  |  0,511  |
| speedup |  3,904  |  3,899  |  3,903  |  3,861  |

time in seconds.

Raw data on [this gist](https://gist.github.com/sergii-mamedov/a16d74a88ef7474e480a9f2bfc10a499)