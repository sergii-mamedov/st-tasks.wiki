**CPU**: Core i7-2700, 4 core, 3.5GHz  
**OS**: Ubuntu 16.04 LTS x64  
**Compiler**: gcc 5.4

**Compilation**: gcc -O2 -fopenmp main.c -lm  
**Profiling**: perf stat -r COUNTS ./a.out  
**Commit**: [link](https://github.com/sergii-mamedov/st-tasks/commit/575d172a2b452c5cc93094655ce0687319dbcaac)

Refactoring the [initial OpenMP version](https://github.com/sergii-mamedov/st-tasks/commit/e58a2d7fddd5f75da3fb08c06c5167cc5ebda5c1):

* I made a preliminary selection of points that satisfy the condition x^2 + y^2 < 1.0
* Introduced the function`s code _one_particle_ inside the _calculation_ function, to avoid unnecessary overhead for OpenMP  
* Added command line arguments for the number of threads and ticks  

***

**Ticks = 10**; repeat = 50; time in ms.  

| version | 1 thread | 2 threads | 3 threads | 4 threads |
|:-------:|---------:|----------:|----------:|----------:|
|   new   |    21    |    12     |      9    |      7    |
|   old   |   141    |    72     |     74    |     73    |
| speedup |   6.7    |   6.0     |    8.2    |   10.4    |


**Ticks = 25**; repeat = 50; time in ms.  

| version | 1 thread | 2 threads | 3 threads | 4 threads |
|:-------:|---------:|----------:|----------:|----------:|
|   new   |    55    |    28     |     19    |     15    |
|   old   |   353    |   181     |    183    |    181    |
| speedup |   6.4    |   6.5     |    9.6    |   12.1    |


**Ticks = 100**; repeat = 20; time in ms.  

| version | 1 thread | 2 threads | 3 threads | 4 threads |
|:-------:|---------:|----------:|----------:|----------:|
|   new   |   250    |   123     |     83    |     64    |
|   old   |  1635    |   818     |    688    |    695    |
| speedup |   6.5    |   6.7     |    8.3    |   10.9    |


**Ticks = 250**; repeat = 10; time in ms.  

| version | 1 thread | 2 threads | 3 threads | 4 threads |
|:-------:|---------:|----------:|----------:|----------:|
|   new   |    808   |    400    |    272    |    206    |
|   old   |   5308   |   2710    |   1824    |   1713    |
| speedup |   6.6    |   6.8     |    6.7    |    8.3    |


**Ticks = 1000**; repeat = 5; time in ms.  

| version | 1 thread | 2 threads | 3 threads | 4 threads |
|:-------:|---------:|----------:|----------:|----------:|
|   new   |   7705   |   3886    |   2598    |   1959    |
|   old   |  51362   |  26099    |  17660    |  13174    |
| speedup |   6.7    |   6.7     |    6.8    |    6.7    |