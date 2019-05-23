# Testing Environment
* a Intel NUC (June Canyon Pentium)
* Ubuntu Core 18
* SanDisk USB 3.0 pendrive 16G
* rrdtool plugin parameters
    * rrd-cache-timeout: 300 (default)
    * rrd-cache-flush: 3000 (default)
    * rrd-writes-per-second: 50 (default)
    * rrd-random-timeout: 60

# Disk I/O IOPS
![system-localhost-disk_io_iops-7d-cache_timeout](https://user-images.githubusercontent.com/19427605/58219354-14fb4780-7d3d-11e9-9a4f-39e6f2bd5e3c.png)

The average is reduced from 5.x to 1.x.

# Disk I/O bandwidth
![system-localhost-disk_io_octets-7d-cache_timeout](https://user-images.githubusercontent.com/19427605/58219357-19bffb80-7d3d-11e9-83b1-587b5e384bda.png)

The average is reduced from 20~ to 5.x kbytes/sec.