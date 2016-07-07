We can use Pilot to run a command line program to do a quick benchmark, like running ``dd`` to do a quick I/O performance benchmark. This can be done easily by using Pilot's command line interface: the ``bench`` program.

# Sample: running dd

It is a common practice to use ``dd`` to do a quick measurement of the throughput of an I/O device, such as:

```
dd if=/dev/zero of=/mnt/testdev/io_test_file bs=1m count=100
```

The output on Mac OS X would be like:

```
10+0 records in
10+0 records out
10485760 bytes transferred in 0.015194 secs (690127811 bytes/sec)
```

In order for Pilot to analyze the results, we need to extract the duration of a benchmark round. We can write a simple wrapper script to do that:

```bash
OUTPUT_FILE=$1
IO_COUNT=$2
dd if=/dev/zero of=$OUTPUT_FILE bs=1m count=$IO_COUNT 2>&1 | \
    grep "bytes transferred" | \
    sed "s/^.*transferred in \([\.0-9][\.0-9]*\) secs.*/\1/g"
```

(this file can be found at ``examples/benchmark_dd/run_dd.sh``.

Then we can use Pilot's command line program ``bench`` to run it:

```
bench run_program -d 0 --wps -w 1,5000 -- ./run_dd.sh /tmp/io_benchmark %WORK_AMOUNT%
```

If you just build Pilot from the source code and haven't installed it yet, the ``bench`` program should be located in ``build/cli/bench``.

The option ``run_program`` is a command that tells bench to run a program as designated from the command line. ``-d 0`` sets the column of the duration. bench expects the output of the workload program to be Comma Separated Values (CSV). Since our workload only prints one number as the duration, it is the 0th column so we pass ``-d 0`` to bench. ``--wps`` enables the WPS analysis that can detect warm-up and cool-down phases automatically. See the Pilot paper and manual for more information about different analytical methods. WPS works well and should be the default choice for such kind of command line benchmark. ``-w 1,5000`` set the valid range of work amount for running this workload. We are telling Pilot that it is OK to try to run this workload using to do 1 MB to 5000 MB I/O; Pilot will start from a small value and use many heuristics to pick the optimal work amount, trying to finish the workload and getting a statistical valid result fast. ``--`` indicates the end of options for Pilot and the beginning of the workload program. All the rest of the command line will be used to run the workload program, and you can pass whatever parameters you need. We can see that we pass the macro ``%WORK_AMOUNT%`` to the workload as the I/O count. Pilot will substitute that macro with the calculated work amount for running each round of workload.

For detailed information about Pilot Bench's output, read [Interpreting the benchmark output](Measuring-the-duration-of-running-CPP-functions#inpterpreting-the-benchmark-output).