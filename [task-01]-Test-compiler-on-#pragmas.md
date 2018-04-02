**CPU**: Core i7-2700, 4 core, 3.5GHz  
**OS**: Ubuntu 16.04 LTS x64  
**Compilers**: gcc 5.4, icc 18.0.1, clang 5.0.1  
**Profiler**: perf

I used [very simple code](https://gist.github.com/sergii-mamedov/f223fac9565d1c68d51991e2b224a623) to see how compilers with different flags and #pragma speed up the code. 

Test Cases (TC):
1. compiler -g -O0 -fopenmp test.c -o test -lm
2. compiler -g -O2 -fopenmp test.c -o test -lm
3. compiler -g -O2 -mavx -fopenmp test.c -o test -lm      
4. compiler -g -O2 -fopenmp test.c -o test -lm
_(in Line:29 acivate - #pragma omp parallel for)_
5. compiler -g -O2 -mavx -fopenmp test.c -o test -lm            
(in Line:29 - #pragma omp simd)
6. compiler -g -O2 -mavx -fopenmp test.c -o test_icc -lm  
(in Line:29 - #pragma omp parallel for simd)

To analyze the performance, I used the perf profiler. Each build was run 20 times to improve accuracy.

Results:

| version |   tc 1  |   tc 2  |   tc 3  |   tc 4  |   tc 5  |   tc 6  |
|:-------:|--------:|--------:|--------:|--------:|--------:|--------:|
|   gcc   |  3,051  |  2,934  |  0,989  |  0,766  |  0,989  |  0,272  |
|   icc   |  0,885  |  1,332  |  0,216  |  0,354  |  0,215  |  0,075  |
|  clang  |  3,077  |  2,968  |  0,983  |  0,939  |  0,989  |  0,985  |

time in seconds.

Raw data on [this gist](https://gist.github.com/sergii-mamedov/260093027fca8241faf94d55368721ba)