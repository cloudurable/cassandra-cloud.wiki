* Read private IP from Amazon (why not just get this from ifconfig)
* Need to be able to setup TLS/SSL for client 
* Need to be able to setup TLS/SSL for cluster 
* JMX Setup
* Need unit testing. 
* home_dir, data_dirs, cluster_address/port/ssl port, cluster_interface, client_address/port, 


#### C1 MultiDataCenter max_hints_delivery_threads should be AUTO or configurable. 
```
# YAML Template
{{if .MultiDataCenter}}max_hints_delivery_threads: 16{{else}}max_hints_delivery_threads: 2{{end}}
```
It could be 16 threads per data center but then we would have to have numDataCenters var. 



#### B1 concurrent_reads 

"concurrent_reads" should be set to (16 * number_of_drives) in order to allow the operations to enqueue low enough in the stack that the OS and drives can reorder them. 

Since we are using JBOD instead of RAID for throughput improvements, concurrent_reads should be set to len(data_dirs)*16 where 16 can be a new variable called `concurrent_reads_factor_per_disk`.

#### B1 concurrent_reads in YAML config
```
concurrent_reads: 32

```

Add two variable to cassandra cloud `concurrent_reads` and `concurrent_reads_factor_per_disk`.
`concurrent_reads` defaults to AUTO, and will use the above logic to determine what to set concurrent_reads to.
 


#### B1 concurrent_writes
Writes are almost never IO bound, the ideal "concurrent_writes" is dependent on the number of cores in
your system. Thus  concurrent_writes = number_of_cores * 8. Where 8 is a new variable called `concurrent_writes_factor_per_core`.

```
concurrent_writes: 32
concurrent_counter_writes: 32
```

Add four variables to `cassandra cloud`, namely, `concurrent_writes`, `concurrent_counter_writes` and `concurrent_writes_factor_per_core`.

`concurrent_writes` defaults to AUTO, and will use the above logic to determine what to set `concurrent_writes` to.
Ditto `concurrent_counter_writes`.


## B2 concurrent_materialized_view_writes

Add new variable called `concurrent_materialized_view_writes`. If set to "AUTO", it will be the smaller of `concurrent_writes` or `concurrent_reads`.

## C1 memtable_allocation_type

Add new variable called `memtable_allocation_type` which defaults to "AUTO". If "AUTO", if on linux defaults to "offheap_objects" but if on other OS defaults to `offheap_buffers`.

Since we are targeting Linux, we can make the default template always use `offheap_objects` for now.



