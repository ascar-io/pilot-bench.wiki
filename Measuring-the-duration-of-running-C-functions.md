Programmers often need to do quick measurements of functions in their programs. Most of them are done in an ad hoc way and produce unreliable and irreproducible results. We can use libpilot to handle all the details so that you can get scientifically and reliable results easily and fast, and you can also use libpilot to compare results.

All tutorials assume that you have already either installed a Pilot package or compiled it successfully from the source. Check [system requirements and installation instructions](Requirements and Installation Instructions) if you haven't done so. The tutorial title says C but the samples here are actually C++ code (the wiki doesn't allow `++` in the title).

In the following sample we need to compare the performance of two hash functions (courtesy to [Daniel Lemire](http://lemire.me/blog/2015/10/22/faster-hashing-without-effort/) for the hash function samples).

# Sample 1: benchmark a hash function
We want to measure the duration of running the following hash function, which hashes a continuous memory region of 1 GB pseudo random data.

```C++
// We use global variables to store the result so the compiler would not
// optimize them away.
const size_t max_len = 1024 * 1024 * 1024;
char buf[max_len];
int hash1;

int hash_func_one(void) {
    hash1 = 1;
    for (size_t i = 0; i < max_len; ++i) {
        hash1 = 31 * hash1 + buf[i];
    }
    // 0 means correct
    return 0;
}
```

Benchmarking this function is quite simple:
```C++
int main() {
    // init buffer with some pseudo random data
    for (size_t i = 0; i != max_len; ++i) {
        buf[i] = (char)(i * 42);
    }
    simple_runner(hash_func_one);
}
```

The only thing you need to do is:

1.  Including ``<pilot/libpilot.h>``.
2.  Passing the function name to ``simple_runner()``, which requires the function to take no parameter and return 0 on success. If your workload function does not match this requirement, just wrap it in a wrapper function.

To compile and run it, run
```bash
g++ -lpilot -o benchmark_hash benchmark_hash.cc
./benchmark_hash
```

Alternatively, just go to the ``example`` directory as shipped as part of the Pilot package or source code, and run ``./make.sh`` to compile all examples.

# Interpreting the benchmark output


# TROUBLESHOOTING
## I get error "Running at max_work_amount_ still cannot meet round duration requirement. Please increase the max work amount upper limit."

Pilot has a builtin safety mechanism that checks that the benchmark rounds are not too short. The default short round threshold is one second. A very short benchmark round usually indicates that there is an error in the benchmark setup or running process, and very short rounds usually have very high overhead and cannot reflect the real property you want to benchmark.

If this error happens, you should try to increase the duration of a benchmark round, probably by increasing the ``max_work_amount``.