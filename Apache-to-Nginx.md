```
apache

```
$ ab -n 100 -c 100 http://www.syumatsu-yoho.com/38/ 
This is ApacheBench, Version 2.3 <$Revision: 655654 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking www.syumatsu-yoho.com (be patient).....done


Server Software:        Apache/2.2.31
Server Hostname:        www.syumatsu-yoho.com
Server Port:            80

Document Path:          /38/
Document Length:        76215 bytes

Concurrency Level:      100
Time taken for tests:   1.727 seconds
Complete requests:      100
Failed requests:        0
Write errors:           0
Total transferred:      7675900 bytes
HTML transferred:       7621500 bytes
Requests per second:    57.91 [#/sec] (mean)
Time per request:       1726.965 [ms] (mean)
Time per request:       17.270 [ms] (mean, across all concurrent requests)
Transfer rate:          4340.56 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        1    5   2.0      4      12
Processing:   186  975 492.5   1009    1716
Waiting:      155  972 493.1   1007    1714
Total:        187  979 493.4   1013    1726

Percentage of the requests served within a certain time (ms)
  50%   1013
  66%   1263
  75%   1501
  80%   1521
  90%   1709
  95%   1720
  98%   1725
  99%   1726
 100%   1726 (longest request)
```