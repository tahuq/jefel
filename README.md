# kowic

kowic is a measuring wrapper that launches a program and tracks consumption across the entire family of processes it spawns.

## Why the usual tools miss

Standard timers give the largest individual footprint and never the combined one. Parallel compilation can seem light while actually exhausting the machine. Manual observation rarely catches a brief spike.

## Usage

```sh
kowic -- cargo build --release
kowic --csv profile.csv --interval 100ms -- npm run bundle
kowic --limit 2G -- ./import.py
```

Program output is unaffected; the report follows on stderr.

## Summary fields

| Entry | What it tells you |
|---|---|
| peak memory | maximum resident total of the group |
| max concurrency | largest simultaneous process count |
| cpu time | user plus system, all children |
| wall | elapsed time |
| top consumer | biggest individual member |

## Shared memory

Adding resident sizes counts shared pages many times. Where the kernel provides PSS it is preferred, and the label reflects that. Where only resident size is available the figure is marked as an overestimate.

## Short lived children

Sampling can miss a process that starts and ends between two readings. Processor accounting stays accurate through exit statistics, though momentary allocations may go unseen. Tighten sampling when needed and accept slightly more load.

## Exact measurement

With `--cgroup`, on a system where you have permission, the command runs in its own group and the kernel's peak counter is read directly, which is exact. Containerised runs should use it.

## Limits

`--limit` terminates the whole tree when the combined figure crosses the threshold and reports which process was largest then. It beats leaving the kernel to shoot some unrelated service.

## Process result

You receive the program's own code, or 137 if kowic stopped it. Interrupts reach the whole family.

## Comparing runs

Stored results can be diffed field by field to catch growth between builds.

## Installing

One interpreter and one file. No daemon is left behind.

## Plotting

Each sample is a line of time, memory, processor load and count, ready to chart. A sawtooth usually means sequential jobs, and a steady climb suggests a leak.

## Interpreting results

Many more workers than CPUs signals contention, where a lower job count can cut both runtime and footprint. The report also shows effective parallelism, computed as processor seconds over elapsed seconds. A ratio near one on a parallel build suggests a serial bottleneck worth finding.

## Overhead

The monitor itself is almost free at its standard rate. Very large trees take longer to enumerate, and the interval stretches automatically in that case.
