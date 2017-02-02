

#### A? Read private IP from Amazon (why not just get this from ifconfig)
Needs more discovery. 

#### A1 Need to be able to setup TLS/SSL for client

```
# enable or disable client/server encryption.
client_encryption_options:
    enabled: false
    # If enabled and optional is set to true encrypted and unencrypted connections are handled.
    optional: false
    keystore: conf/.keystore
    keystore_password: cassandra
    # require_client_auth: false
    # Set trustore and truststore_password if require_client_auth is true
    # truststore: conf/.truststore
    # truststore_password: cassandra
    # More advanced defaults below:
    # protocol: TLS
    # algorithm: SunX509
    # store_type: JKS
    # cipher_suites: [TLS_RSA_WITH_AES_128_CBC_SHA,TLS_RSA_WITH_AES_256_CBC_SHA,TLS_DHE_RSA_WITH_AES_128_CBC_SHA,TLS_DHE_RSA_WITH_AES_256_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA]

```

#### A1 Need to be able to setup TLS/SSL for cluster 

```

# Enable or disable inter-node encryption
# JVM defaults for supported SSL socket protocols and cipher suites can
# be replaced using custom encryption options. This is not recommended
# unless you have policies in place that dictate certain settings, or
# need to disable vulnerable ciphers or protocols in case the JVM cannot
# be updated.
# FIPS compliant settings can be configured at JVM level and should not
# involve changing encryption settings here:
# https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/FIPS.html
# *NOTE* No custom encryption options are enabled at the moment
# The available internode options are : all, none, dc, rack
#
# If set to dc cassandra will encrypt the traffic between the DCs
# If set to rack cassandra will encrypt the traffic between the racks
#
# The passwords used in these options must match the passwords used when generating
# the keystore and truststore.  For instructions on generating these files, see:
# http://download.oracle.com/javase/6/docs/technotes/guides/security/jsse/JSSERefGuide.html#CreateKeystore
#
server_encryption_options:
    internode_encryption: none
    keystore: conf/.keystore
    keystore_password: cassandra
    truststore: conf/.truststore
    truststore_password: cassandra
    # More advanced defaults below:
    # protocol: TLS
    # algorithm: SunX509
    # store_type: JKS
    # cipher_suites: [TLS_RSA_WITH_AES_128_CBC_SHA,TLS_RSA_WITH_AES_256_CBC_SHA,TLS_DHE_RSA_WITH_AES_128_CBC_SHA,TLS_DHE_RSA_WITH_AES_256_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA]
    # require_client_auth: false
    # require_endpoint_verification: false
```

#### C1 JMX Setup

#### A1 Need unit testing. 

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


#### B2 concurrent_materialized_view_writes

Add new variable called `concurrent_materialized_view_writes`. If set to "AUTO", it will be the smaller of `concurrent_writes` or `concurrent_reads`.

#### C1 memtable_allocation_type

Add new variable called `memtable_allocation_type` which defaults to "AUTO". If "AUTO", if on linux defaults to "offheap_objects" but if on other OS defaults to `offheap_buffers`.

Since we are targeting Linux, we can make the default template always use `offheap_objects` for now.


#### B1 concurrent_compactors

```
# If your data directories are backed by SSD, you should increase this
# to the number of cores.
#concurrent_compactors: 1
```

Assume SSD for SSTABLES. 

Add variable called `concurrent_compactors` if set to "AUTO", it will be set to the number of cores on the machine, or it uses the number assigned. 

#### C1 stream_throughput_outbound_megabits_per_sec

```
# Throttles all outbound streaming file transfers on this node to the
# given total throughput in Mbps. This is necessary because Cassandra does
# mostly sequential IO when streaming data during bootstrap or repair, which
# can lead to saturating the network connection and degrading rpc performance.
# When unset, the default is 200 Mbps or 25 MB/s.
# stream_throughput_outbound_megabits_per_sec: 200
```

We could add this and have it auto adjust to 25% of the NiC card speed attached. 
For now 25 MB is ok. 

#### C1 cassandra_default_password 

Add password of default cassandra user (as part of config)

Add password of default cassandra user (as part of config).
Image tool should create Linux user cassandra and only this user can see /opt/conf/ files. 

Only the config files. 


#### C1 cassandra_client_keystore_password

`cassandra_client_keystore_password` default value is "AUTO" and defaults to `cassandra_default_password`.


#### C1 cassandra_client_keystore_password

`cassandra_client_keystore_password` default value is "AUTO" and defaults to `cassandra_default_password`.

#### C1 cassandra_cluster_keystore_password

`cassandra_cluster_keystore_password` default value is "AUTO" and defaults to `cassandra_client_keystore_password`.



#### C1 cassandra_client_truststore_password

`cassandra_client_truststore_password` default value is "AUTO" and defaults to `cassandra_client_keystore_password`.

#### C1 cassandra_cluster_truststore_password

`cassandra_cluster_truststore_password` default value is "AUTO" and defaults to `cassandra_cluster_keystore_password`.





