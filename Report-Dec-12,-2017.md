## Modified Benchmarks

bfs (Input -> Output)

```
Modified (medium)

- old: 3000000 -> 26321966
- new: 1250000 -> 10034460

Modified (large)

- old: 12000000 -> 116244974
- new: 5000000  -> 45437950
```

backprop

```
Modified (large)

- old: 10000000 -> 7929377
- new: 5700000 -> 3236415
```

nw

```
Modified (medium)

- old: (4096, 1) -> (13714, 42479)
- new: (8192, 1) -> (57218, 12478)

Modified (large)

- old: (8192, 1) -> (57218, 12478)
- new: (16384,1) -> (47425, 18445)
```


## Memory Usage

```
| Name         | Peak Memory (small) | Peak Memory (Medium)  | Peak Memory (large) |
| :----------- | :------------------ | :-------------------- | :------------------ |
| backprop     | 74 MB (75312 KB)    | 792 MB  (811204 KB)   | 1.5 GB (1587308 KB) |
| bfs          | 73 MB (75040 KB)    | 755 MB  (773212 KB)   | 2.8 GB (2943184 KB) |
| crc          | 78 MB (79916 KB)    | 102 MB  (104680 KB)   | 102 MB (104568  KB) |
| fft          | 75 MB (77284 KB)    | 95  MB  (97552 KB)    | 614 MB (628452  KB) |
| hmm          | 76 MB (77396 KB)    | 75  MB  (77132 KB)    | 80  MB (81756   KB) |
| lavamd       | 75 MB (77072 KB)    | 73  MB  (75116 KB)    | 190 MB (194488  KB) |
| lud          | 123 MB (126380 KB)  | 113 MB (115388 KB)    | 125 MB (127712  KB) |
| nqueens      | 76 MB (78204 KB)    | 76  MB  (77680 KB)    | 74  MB (75648   KB) |
| nw           | 75 MB (77076 KB)    | 547 MB  (560324 KB)   | 2   GB (2132140 KB) |
| pagerank     | 74 MB (75916 KB)    | 76  MB  (77320 KB)    | 321 MB (328536  KB) |
| spmv         | 77 MB (78888 KB)    | 73  MB  (74568 KB)    | 334 MB (344416  KB) |
| srad         | 73 MB (75104 KB)    | 74  MB  (75728 KB)    | 76  MB (77920   KB) |
```

## Execution Time

```
### Invariants (configuration parameters that are the same for all runs) ###

| category       | short-name  |
| -------------- | ----------- |
| implementation | js          |
| compiler       | browserify  |
| platform       | sable-intel |
| environment    | node        |

### Results ###

| benchmark | input-size | mean      | std       | min       | max       | repetitions |
| --------- | ---------- | --------- | --------- | --------- | --------- | ----------- |
| backprop  | small      | 0.0014s   | +-36.89%  | 0.0010s   | 0.0020s   | 10          |
| bfs       | small      | 0.0047s   | +-10.28%  | 0.0040s   | 0.0050s   | 10          |
| crc       | small      | 0.0021s   | +-35.14%  | 0.0010s   | 0.0030s   | 10          |
| fft       | small      | 0.0145s   | +-16.66%  | 0.0120s   | 0.0190s   | 10          |
| hmm       | small      | 0.0442s   | +-7.68%   | 0.0400s   | 0.0480s   | 10          |
| lud       | small      | 0.0002s   | +-210.82% | 0.0000s   | 0.0010s   | 10          |
| lavamd    | small      | 0.0383s   | +-5.37%   | 0.0360s   | 0.0430s   | 10          |
| nqueens   | small      | 0.0014s   | +-36.89%  | 0.0010s   | 0.0020s   | 10          |
| nw        | small      | 0.1420s   | +-0.33%   | 0.1410s   | 0.1430s   | 10          |
| pagerank  | small      | 0.1975s   | +-0.69%   | 0.1960s   | 0.2000s   | 10          |
| spmv      | small      | 0.0003s   | +-161.02% | 0.0000s   | 0.0010s   | 10          |
| srad      | small      | 0.0764s   | +-0.68%   | 0.0760s   | 0.0770s   | 10          |
| backprop  | medium     | 3.8153s   | +-3.04%   | 3.7360s   | 4.0530s   | 10          |
| bfs       | medium     | 0.5604s   | +-3.03%   | 0.5150s   | 0.5760s   | 10          |
| fft       | medium     | 19.1702s  | +-3.76%   | 18.0830s  | 20.0230s  | 10          |
| crc       | medium     | 2.6731s   | +-0.40%   | 2.6580s   | 2.6920s   | 10          |
| lud       | medium     | 2.0002s   | +-2.07%   | 1.9690s   | 2.0730s   | 10          |
| lavamd    | medium     | 1.3948s   | +-0.08%   | 1.3930s   | 1.3960s   | 10          |
| nqueens   | medium     | 11.7576s  | +-0.37%   | 11.7070s  | 11.8260s  | 10          |
| nw        | medium     | 1.7344s   | +-1.31%   | 1.7250s   | 1.7990s   | 10          |
| hmm       | medium     | 7.3223s   | +-0.25%   | 7.2860s   | 7.3520s   | 10          |
| pagerank  | medium     | 0.7158s   | +-1.37%   | 0.7000s   | 0.7310s   | 10          |
| srad      | medium     | 13.7692s  | +-0.16%   | 13.7510s  | 13.8210s  | 10          |
| spmv      | medium     | 4.8524s   | +-3.39%   | 4.6990s   | 5.1910s   | 10          |
| backprop  | large      | 7.4815s   | +-0.68%   | 7.4120s   | 7.5930s   | 10          |
| bfs       | large      | 2.2412s   | +-1.59%   | 2.2060s   | 2.3230s   | 10          |
| crc       | large      | 23.9223s  | +-0.51%   | 23.6760s  | 24.1280s  | 10          |
| fft       | large      | 306.5305s | +-5.27%   | 292.8230s | 338.4110s | 10          |
| hmm       | large      | 29.8511s  | +-2.44%   | 29.0430s  | 31.1900s  | 10          |
| lud       | large      | 15.1328s  | +-1.00%   | 14.9120s  | 15.4300s  | 10          |
| lavamd    | large      | 57.1905s  | +-1.47%   | 56.5350s  | 58.8970s  | 10          |
| nqueens   | large      | 499.9671s | +-0.27%   | 499.0610s | 502.6160s | 10          |
| nw        | large      | 6.8082s   | +-1.18%   | 6.7740s   | 7.0340s   | 10          |
| pagerank  | large      | 2.8441s   | +-2.32%   | 2.8000s   | 3.0030s   | 10          |
| spmv      | large      | 257.7873s | +-0.82%   | 255.0390s | 261.2170s | 10          |
| srad      | large      | 73.2429s  | +-0.19%   | 73.1020s  | 73.5630s  | 10          |
```