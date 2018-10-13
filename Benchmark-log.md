# October 13

https://github.com/shadyabhi/jqtop/commit/fd49ad903a31386f265fe9f81a63c130758d851c

```
➜ $?=0 @arastogi-ld2 shadyabhi/jqtop [ 7:50AM] (master↑2|✚1…)➤ go test -bench=Jqtop -run=^$
goos: linux
goarch: amd64
pkg: github.com/shadyabhi/jqtop
BenchmarkJqtop/Process_1_lines-12                   5000            367348 ns/op
BenchmarkJqtop/Process_10000_lines-12                100          24577298 ns/op
BenchmarkJqtop/Process_100000_lines-12                 5         230204554 ns/op
BenchmarkJqtop/Process_1000000_lines-12                1        1952424920 ns/op

Results: Get stats for non-existent field
---------------------------------------------
Average time elapsed in processing 1          lines: 360.993µs
Average time elapsed in processing 10000      lines: 10.273751ms
Average time elapsed in processing 100000     lines: 89.129116ms
Average time elapsed in processing 1000000    lines: 690.678644ms
QPS :: 1447851.339675

BenchmarkJqtop/Process_1_lines#01-12                5000            307362 ns/op
BenchmarkJqtop/Process_10000_lines#01-12              30          43658071 ns/op
BenchmarkJqtop/Process_100000_lines#01-12              5         236682006 ns/op
BenchmarkJqtop/Process_1000000_lines#01-12                     1        2224437602 ns/op

Results: Get stats for one field
---------------------------------------------
Average time elapsed in processing 1          lines: 302.958µs
Average time elapsed in processing 10000      lines: 30.936434ms
Average time elapsed in processing 100000     lines: 158.712335ms
Average time elapsed in processing 1000000    lines: 1.254843293s
QPS :: 796912.256358

BenchmarkJqtop/Process_1_lines#02-12                        5000            520629 ns/op
BenchmarkJqtop/Process_10000_lines#02-12                      50          25928260 ns/op
BenchmarkJqtop/Process_100000_lines#02-12                      5         245245658 ns/op
BenchmarkJqtop/Process_1000000_lines#02-12                     1        2788657524 ns/op

Results: Get stats for one field with basic filter (domain contains .com)
---------------------------------------------
Average time elapsed in processing 1          lines: 482.908µs
Average time elapsed in processing 10000      lines: 16.157008ms
Average time elapsed in processing 100000     lines: 145.290645ms
Average time elapsed in processing 1000000    lines: 1.77476517s
QPS :: 563454.825970

BenchmarkJqtop/Process_1_lines#03-12                        5000            348334 ns/op
BenchmarkJqtop/Process_10000_lines#03-12                       5         306915949 ns/op
BenchmarkJqtop/Process_100000_lines#03-12                      1        2803742992 ns/op
BenchmarkJqtop/Process_1000000_lines#03-12                     1        27047452266 ns/op

Results: Get stats for creating new field via regex
---------------------------------------------
Average time elapsed in processing 1          lines: 341.174µs
Average time elapsed in processing 10000      lines: 289.726679ms
Average time elapsed in processing 100000     lines: 2.707202551s
Average time elapsed in processing 1000000    lines: 26.081931604s
QPS :: 38340.718593

BenchmarkJqtop/Process_1_lines#04-12                        3000            459155 ns/op
BenchmarkJqtop/Process_10000_lines#04-12                       5         300740700 ns/op
BenchmarkJqtop/Process_100000_lines#04-12                      1        2683540665 ns/op
BenchmarkJqtop/Process_1000000_lines#04-12                     1        26636211749 ns/op

Results: Get stats for creating new field via regex and filter only google.com
---------------------------------------------
Average time elapsed in processing 1          lines: 453.578µs
Average time elapsed in processing 10000      lines: 271.300551ms
Average time elapsed in processing 100000     lines: 2.587568682s
Average time elapsed in processing 1000000    lines: 25.6844277s
QPS :: 38934.097021

BenchmarkJqtop/Process_1_lines#05-12                        3000            563173 ns/op
BenchmarkJqtop/Process_10000_lines#05-12                      10         164113610 ns/op
BenchmarkJqtop/Process_100000_lines#05-12                      1        1603312091 ns/op
BenchmarkJqtop/Process_1000000_lines#05-12                     1        11147591815 ns/op

Results: Get stats for creating new field via regex and filter only google.com(parallal = 4)
---------------------------------------------
Average time elapsed in processing 1          lines: 554.91µs
Average time elapsed in processing 10000      lines: 149.995952ms
Average time elapsed in processing 100000     lines: 1.499161689s
Average time elapsed in processing 1000000    lines: 9.908949206s
QPS :: 100918.874364

BenchmarkJqtop/Process_1_lines#06-12                        3000            560775 ns/op
BenchmarkJqtop/Process_10000_lines#06-12                      10         134542855 ns/op
BenchmarkJqtop/Process_100000_lines#06-12                      1        1482236646 ns/op
BenchmarkJqtop/Process_1000000_lines#06-12                     1        10019000219 ns/op

Results: Get stats for creating new field via regex and filter only google.com(parallal = 12)
---------------------------------------------
Average time elapsed in processing 1          lines: 553.72µs
Average time elapsed in processing 10000      lines: 96.150157ms
Average time elapsed in processing 100000     lines: 1.156282357s
Average time elapsed in processing 1000000    lines: 8.840642781s
QPS :: 113113.947116

PASS
ok      github.com/shadyabhi/jqtop      140.062s

>>>  141s elapsed...
➜ $?=0 @arastogi-ld2 shadyabhi/jqtop [ 7:53AM] (master|…)➤
```