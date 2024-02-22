# Perf 

> perf is powerful: it can instrument CPU performance counters, tracepoints, kprobes, and uprobes (dynamic tracing). It is capable of lightweight profiling. It is also included in the Linux kernel, under tools/perf, and is frequently updated and enhanced.

Resources

- [Perf](https://perf.wiki.kernel.org/index.php/Main_Page)
- [Perf tools support for Intel® Processor Trace](https://perf.wiki.kernel.org/index.php/Perf_tools_support_for_Intel%C2%AE_Processor_Trace)
- [Likely Array](https://gist.github.com/xe1gyq/6255501e7d145cc7d8dc76181da0e8d8)

## Stat Exercise

```sh
$ perf stat -e instructions,cycles sleep 10
```

```sh
$ bash ipc.sh <application>
Instructions: 62452263
Cycles: 12301255
IPC: 5.07
```

## Record Exercise

```sh
$ perf record -F 99 -a -g -- sleep 10
```

## Flame Graph

[Flame Graph](https://perf.wiki.kernel.org/index.php/Tutorial#Flame_Graph)