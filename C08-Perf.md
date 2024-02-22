# Perf 

> perf is powerful: it can instrument CPU performance counters, tracepoints, kprobes, and uprobes (dynamic tracing). It is capable of lightweight profiling. It is also included in the Linux kernel, under tools/perf, and is frequently updated and enhanced.

Resources

- [Perf](https://perf.wiki.kernel.org/index.php/Main_Page)
- [Likely Array](https://gist.github.com/xe1gyq/6255501e7d145cc7d8dc76181da0e8d8)

## Setup

```sh
$ sudo apt install linux-tools-common linux-cloud-tools-generic
```

## Exercise 1

```sh
$ perf stat -e instructions,cycles performance/ipc/matrix_multiplication
```

```sh
$ bash ipc.sh <>
Instructions: 62452263
Cycles: 12301255
IPC: 5.07
```