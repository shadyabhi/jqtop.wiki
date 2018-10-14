# October 14 

https://github.com/shadyabhi/jqtop/commit/b8201489d659e821e993eeee709d7746a0b2c133

```
+--------------------------------+---------------+---------+
|          DESCRIPTION           | TIME ELAPSED  |   QPS   |
+--------------------------------+---------------+---------+
| 1 Go Routines: (1000000        | 0.69 seconds  | 1455027 |
| lines): Parse non-existent     |               |         |
| field                          |               |         |
+--------------------------------+---------------+---------+
| 1 Go Routines: (1000000        | 1.26 seconds  |  794249 |
| lines): Parse one simple field |               |         |
+--------------------------------+---------------+---------+
| 1 Go Routines: (1000000        | 1.65 seconds  |  607421 |
| lines): Parse one simple field |               |         |
| with basic filter (domain      |               |         |
| contains .com)                 |               |         |
+--------------------------------+---------------+---------+
| 1 Go Routines: (1000000        | 25.81 seconds |   38747 |
| lines): Parse one derived      |               |         |
| field via regex                |               |         |
+--------------------------------+---------------+---------+
| 6 Go Routines: (1000000        | 8.79 seconds  |  113818 |
| lines): Parse one derived      |               |         |
| field via regex                |               |         |
+--------------------------------+---------------+---------+
| 1 Go Routines: (1000000        | 25.78 seconds |   38787 |
| lines): Parse one derived      |               |         |
| field with basic filter        |               |         |
| (domain equals google.com)     |               |         |
+--------------------------------+---------------+---------+
| 4 Go Routines: (1000000        | 9.91 seconds  |  100912 |
| lines): Parse one derived      |               |         |
| field with basic filter        |               |         |
| (domain equals google.com)     |               |         |
+--------------------------------+---------------+---------+
| 12 Go Routines: (1000000       | 8.26 seconds  |  121072 |
| lines): Parse one derived      |               |         |
| field with basic filter        |               |         |
| (domain equals google.com)     |               |         |
+--------------------------------+---------------+---------+
```