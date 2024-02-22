# Perf 

> perf is powerful: it can instrument CPU performance counters, tracepoints, kprobes, and uprobes (dynamic tracing). It is capable of lightweight profiling. It is also included in the Linux kernel, under tools/perf, and is frequently updated and enhanced.

Resources

- [Perf](https://perf.wiki.kernel.org/index.php/Main_Page)

```sh
$ perf stat -a > perf_output.txt
```

```sh
$ perf record 
$ perf record -e instructions:u,instructions:k
```

```sh
$ git clone https://github.com/brendangregg/FlameGraph  # or download it from GitHub
$ cd FlameGraph 
$ perf record -F 99 -a -g -- sleep 60
$ perf script | ./stackcollapse-perf.pl > out.perf-folded
$ ./flamegraph.pl out.perf-folded > perf.svg
```

