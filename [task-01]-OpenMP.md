**CPU**: Core i7-2700, 4 core, 3.5GHz  
**OS**: Ubuntu 16.04 LTS x64  
**Compiler**: gcc 5.4

**Compilation**: gcc -O2 -fopenmp main.c -lm  
**Profiling**: perf stat ./a.out

Working in a box [0,0] [1,1]. We divide it into "ticks" [10, 25, 100, 250, 500, 1000]. The number of points is equal to the square of "ticks". We use the dynamic distribution of points between CPU core. [Commit](https://github.com/sergii-mamedov/st-tasks/commit/e58a2d7fddd5f75da3fb08c06c5167cc5ebda5c1).

CPU util - average use of core in CPU.  
Cycle - how exactly CPU cycle used our application.

| Ticks | Threads | CPU util | Time, ms | Cycle, 10^9|
|------:|:-------:|:--------:|---------:|-----------:|
|   10  |     1   |   0.998  |    138   |    0.460   |
|   10  |     2   |   1.928  |     71   |    0.473   |
|   10  |     3   |   1.930  |     75   |    0.481   |
|   10  |     4   |   1.933  |     73   |    0.491   |
|       |         |          |          |            |
|   25  |     1   |   0.999  |    361   |    1.209   |
|   25  |     2   |   1.968  |    184   |    1.232   |
|   25  |     3   |   2.029  |    184   |    1.249   |
|   25  |     4   |   2.021  |    179   |    1.256   |
|       |         |          |          |            |
|  100  |     1   |   1.000  |   1642   |    5.574   |
|  100  |     2   |   1.995  |    833   |    5.668   |
|  100  |     3   |   2.474  |    722   |    5.697   |
|  100  |     4   |   2.534  |    714   |    5.709   |
|       |         |          |          |            |
|  250  |     1   |   0.998  |   5353   |   18.521   |
|  250  |     2   |   1.997  |   2749   |   18.814   |
|  250  |     3   |   2.997  |   1893   |   18.953   |
|  250  |     4   |   3.288  |   1706   |   18.964   |
|       |         |          |          |            |
|  500  |     1   |   0.998  |  15473   |   53.854   |
|  500  |     2   |   1.997  |   7870   |   54.786   |
|  500  |     3   |   2.997  |   5284   |   55.098   |
|  500  |     4   |   3.994  |   4007   |   55.278   |
|       |         |          |          |            |
| 1000  |     1   |   1.000  |  51306   |  179.004   |
| 1000  |     2   |   1.999  |  26130   |  182.071   |
| 1000  |     3   |   3.000  |  17524   |  183.117   |
| 1000  |     4   |   3.996  |  12174   |  183.673   |