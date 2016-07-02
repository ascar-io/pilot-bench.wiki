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

# What Pilot Does For You

Pilot wraps the execution of your function with timers to measure the duration. That part is simple. What not simple is that the execution time is a random variable because your computer has billions of transistors and runs billions line of code, also currently there are probably more than a few dozens process running at the same time on your computer.

A simple way to understand a random variable is to measure its [expected value](https://en.wikipedia.org/wiki/Expected_value) (or _mean_ using layman's term) and [variance](https://en.wikipedia.org/wiki/Variance). The expected value of a random variable describes its central tendency and is probably the most widely used way to describe the performance of a computer system. When we say "the function takes 1.5 seconds to run on average", we mean to say that the expected value of the duration of running the function is 1.5 seconds, and we expect future durations of running this function be centered around 1.5 seconds. How far those future run durations would be away from the expected value can be measured by its variance.

However we have no way to directly measure the expected value or variance of a random variable. What we can do is to take several _samples_ of the random variable and calculate the _sample mean_ and _sample variance_. Sample mean and sample variance will be a good approximation of the expected value and variance of the random variable if a series of conditions can be met, among which the two most important ones are:

1.  The samples have to be independent and identically distributed ([_i.i.d._](https://en.wikipedia.org/wiki/Independent_and_identically_distributed_random_variables))
2.  The sample size has to be sufficiently large (at least several hundreds)

There are many steps that you have to carry out to make sure your measurement meet these conditions so that you can know that your measured sample mean is not very far from the real expected value. If you are to use make some decision based on these measurements, like picking a faster algorithm or choosing a faster Internet Service Provider, you wouldn't want to bet your decision on wrongly measured means.

On a high level, Pilot does the following for you when measuring the duration of running this function:

1.  Checke if the samples are i.i.d. by calculating the autocorrelation among samples, and take necessary steps to mitigate the autocorrelation if it is too high.
2.  Calculate the sample mean's [_confidence interval_, or CI](https://en.wikipedia.org/wiki/Confidence_interval), which describes a range within which the expected value will likely fall.
3.  Use student _t_-distribution to calculate how many samples are needed to make the CI tight so that you can know the expected value is how far from the measured sample mean.
4.  Detect and remove the warm-up and cool-down phases.
5.  Run the benchmark just long enough to collect enough samples so that you can get an accurate measurement and does not waste time to collect more than necessary samples.

If you want to know more about these steps, please read the [Pilot paper](https://github.com/ascar-io/pilot-bench/releases/download/v0.1.0/pilot-mascots16-draft-2016-06-20.pdf).

# Interpreting the benchmark output


# TROUBLESHOOTING
## I get error "Running at max_work_amount_ still cannot meet round duration requirement. Please increase the max work amount upper limit."

Pilot has a builtin safety mechanism that checks that the benchmark rounds are not too short. The default short round threshold is one second. A very short benchmark round usually indicates that there is an error in the benchmark setup or running process, and very short rounds usually have very high overhead and cannot reflect the real property you want to benchmark.

If this error happens, you should try to increase the duration of a benchmark round, probably by increasing the ``max_work_amount``.