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






