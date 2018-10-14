# October 14 

https://github.com/shadyabhi/jqtop/commit/b8201489d659e821e993eeee709d7746a0b2c133

```
+--------------------------------+---------------+-----------+
|          DESCRIPTION           | TIME ELAPSED  |    QPS    |
+--------------------------------+---------------+-----------+
| 1 Go Routines: (1000000        | 0.69 seconds  | 1,443,196 |
| lines): Parse non-existent     |               |           |
| field                          |               |           |
+--------------------------------+---------------+-----------+
| 1 Go Routines: (1000000        | 1.27 seconds  | 789,002   |
| lines): Parse one simple field |               |           |
+--------------------------------+---------------+-----------+
| 1 Go Routines: (1000000        | 1.63 seconds  | 613,448   |
| lines): Parse one simple field |               |           |
| with basic filter (domain      |               |           |
| contains .com)                 |               |           |
+--------------------------------+---------------+-----------+
| 1 Go Routines: (1000000        | 26.16 seconds | 38,229    |
| lines): Parse one derived      |               |           |
| field via regex                |               |           |
+--------------------------------+---------------+-----------+
| 6 Go Routines: (1000000        | 8.68 seconds  | 115,202   |
| lines): Parse one derived      |               |           |
| field via regex                |               |           |
+--------------------------------+---------------+-----------+
| 1 Go Routines: (1000000        | 26.03 seconds | 38,420    |
| lines): Parse one derived      |               |           |
| field with basic filter        |               |           |
| (domain equals google.com)     |               |           |
+--------------------------------+---------------+-----------+
| 4 Go Routines: (1000000        | 9.83 seconds  | 101,777   |
| lines): Parse one derived      |               |           |
| field with basic filter        |               |           |
| (domain equals google.com)     |               |           |
+--------------------------------+---------------+-----------+
| 12 Go Routines: (1000000       | 8.14 seconds  | 122,891   |
| lines): Parse one derived      |               |           |
| field with basic filter        |               |           |
| (domain equals google.com)     |               |           |
+--------------------------------+---------------+-----------+
```