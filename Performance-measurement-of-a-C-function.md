**The function on this page is planned, has not been implemented yet, and is subject to change. We welcome your inputs and comments.**

> Even though the samples in this page use C++, pilot fully supports pure C. Just change the few cout to printf and they should compile as a pure C program. 

Programmers often need to do quick measurements of functions in their programs. Most of them are done in an ad hoc way and produce unreliable and irreproducible results. We can use libpilot to handle all the details so that you can get scientifically and reliable results easily, and you can also use libpilot to compare results.

In the following sample we need to compare the performance of two hash functions. There are two methods to do this. Courtesy to [Daniel Lemire](http://lemire.me/blog/2015/10/22/faster-hashing-without-effort/) for the hash function samples.

# Method 1
The first is to give libpilot a function name, and libpilot will take care of the rest:

```c++
#include <libpilot.h>

const int len = 10000;
char val[len];
int h1, h2;

BENCHMARK(hash_func_one) {
    for (int loop = 0; loop != 500; ++loop)
        for (int i = 0; i < len; i++)
            h1 = 31 * h1 + val[i];
}

BENCHMARK(hash_func_two) {
    for (int loop = 0; loop != 500; ++loop)
        for (int i; i + 3 < len; i += 4)
            h2 = 31 * 31 * 31 * 31 * h2 
               + 31 * 31 * 31 * val[i] 
               + 31 * 31 * val[i + 1] 
               + 31 * val[i + 2] 
               + val[i + 3];
}

int main() {
    // init val with some pseudo random data
    for (int i = 0; i != len; ++i)
        val[i] = (char)(i * 42);
    pilot_run_benchmarks();
    assert (h1 == h2);

    pilot_comparison_t cmp_result = pilot_compare_workloads("hash_func_one", "hash_func_two");
    std::cout << cmp_result << std::endl;
}
```

# Method 2
In method 1 we used a fixed work amount (500 loops). If we can let Pilot control the work amount, we can collect more samples in a shorter time. Also Pilot would be able to apply the WPS analysis to detect the warm-up and tear-down phases.

```c++
#include <libpilot.h>

const int len = 10000;
char val[len];
int h1, h2;

BENCHMARK(hash_func_one, work_amount) {
    for (int loop = 0; loop != work_amount; ++loop)
        for (int i = 0; i < len; i++)
            h1 = 31 * h1 + val[i];
}

BENCHMARK(hash_func_two, work_amount) {
    for (int loop = 0; loop != work_amount; ++loop)
        for (int i; i + 3 < len; i += 4)
            h2 = 31 * 31 * 31 * 31 * h2 
               + 31 * 31 * 31 * val[i] 
               + 31 * 31 * val[i + 1] 
               + 31 * val[i + 2] 
               + val[i + 3];
}

int main() {
    // init val with some pseudo random data
    for (int i = 0; i != len; ++i)
        val[i] = (char)(i * 42);
    pilot_run_benchmarks();
    assert (h1 == h2);

    pilot_comparison_t cmp_result = pilot_compare_workloads("hash_func_one", "hash_func_two");
    std::cout << cmp_result << std::endl;
}
```

# Method 3
If you already have a complex program and cannot use libpilot as shown in Method 1. You can do the measurement by yourself and feed the results to libpilot, using it as an easy-to-use analysis tool.

```c++
#include <iostream>
#include <libpilot.h>
#include "my_hash_funcs.h"

int main() {
    pilot_workload_t *wl1 = pilot_new_workload("hash_func_one");
    for (int round = 0; round != 200; ++round) {
        timer t;        
        test_hash_func_one()
        pilot_workload_store_round_readings(wl1, t.elapsed());
    }

    pilot_workload *wl2 = pilot_new_workload("hash_func_two");
    for (int round = 0; round != 200; ++round) {
        timer t;        
        test_hash_func_two()
        pilot_workload_store_round_readings(wl2, t.elapsed());
    }

    pilot_comparison_t cmp_result = pilot_compare_workloads(wl1, wl2);
    std::cout << cmp_result << std::endl;
}

```