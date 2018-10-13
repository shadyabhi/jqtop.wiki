# October 13

https://github.com/shadyabhi/jqtop/commit/91636f33e2f06108545e1d34ff91da8bb42c5ddd

```
➜ $?=1 @arastogi-ld2 shadyabhi/jqtop [ 6:51AM] (master↑1|✚1…)➤ go test -v -bench=Jqtop -run=^$
goos: linux
goarch: amd64
pkg: github.com/shadyabhi/jqtop
BenchmarkJqtop/Process_1_lines-12                   5000            252215 ns/op
BenchmarkJqtop/Process_10000_lines-12                100          22324387 ns/op
BenchmarkJqtop/Process_100000_lines-12                 5         232207080 ns/op
BenchmarkJqtop/Process_1000000_lines-12                1        1965308244 ns/op

Results: Get stats for non-existent field
---------------------------------------------
Average time elapsed in processing 1          lines: 248.858µs
Average time elapsed in processing 10000      lines: 9.261307ms
Average time elapsed in processing 100000     lines: 87.410875ms
Average time elapsed in processing 1000000    lines: 683.663217ms

BenchmarkJqtop/Process_1_lines#01-12                5000            298077 ns/op
BenchmarkJqtop/Process_10000_lines#01-12              30          43946478 ns/op
BenchmarkJqtop/Process_100000_lines#01-12              5         240337184 ns/op
BenchmarkJqtop/Process_1000000_lines#01-12                     1        2222557323 ns/op

Results: Get stats for one field
---------------------------------------------
Average time elapsed in processing 1          lines: 292.262µs
Average time elapsed in processing 10000      lines: 30.108516ms
Average time elapsed in processing 100000     lines: 162.154688ms
Average time elapsed in processing 1000000    lines: 1.255949215s

BenchmarkJqtop/Process_1_lines#02-12                        5000            432152 ns/op
BenchmarkJqtop/Process_10000_lines#02-12                     100          27081358 ns/op
BenchmarkJqtop/Process_100000_lines#02-12                      5         245233467 ns/op
BenchmarkJqtop/Process_1000000_lines#02-12                     1        2631994219 ns/op

Results: Get stats for one field with basic filter (domain contains .com)
---------------------------------------------
Average time elapsed in processing 1          lines: 417.915µs
Average time elapsed in processing 10000      lines: 16.185026ms
Average time elapsed in processing 100000     lines: 147.647186ms
Average time elapsed in processing 1000000    lines: 1.67217978s

BenchmarkJqtop/Process_1_lines#03-12                        5000            318375 ns/op
BenchmarkJqtop/Process_10000_lines#03-12                       5         299082325 ns/op
BenchmarkJqtop/Process_100000_lines#03-12                      1        2923306203 ns/op
BenchmarkJqtop/Process_1000000_lines#03-12                     1        27561148586 ns/op

Results: Get stats for creating new field via regex
---------------------------------------------
Average time elapsed in processing 1          lines: 313.629µs
Average time elapsed in processing 10000      lines: 268.766025ms
Average time elapsed in processing 100000     lines: 2.811107412s
Average time elapsed in processing 1000000    lines: 26.592339963s

BenchmarkJqtop/Process_1_lines#04-12                        5000            459580 ns/op
BenchmarkJqtop/Process_10000_lines#04-12                       5         295182038 ns/op
BenchmarkJqtop/Process_100000_lines#04-12                      1        2855652398 ns/op
BenchmarkJqtop/Process_1000000_lines#04-12                     1        26857124893 ns/op

Results: Get stats for creating new field via regex and filter only google.com
---------------------------------------------
Average time elapsed in processing 1          lines: 453.882µs
Average time elapsed in processing 10000      lines: 272.952062ms
Average time elapsed in processing 100000     lines: 2.757399478s
Average time elapsed in processing 1000000    lines: 25.910507604s

PASS
ok      github.com/shadyabhi/jqtop      103.442s

>>>  104s elapsed...
➜ $?=0 @arastogi-ld2 shadyabhi/jqtop [ 6:53AM] (master↑1|✚1…)➤
```