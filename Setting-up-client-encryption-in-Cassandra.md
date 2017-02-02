Cassandra allows you to secure the `client transport` (CQL) as well as the cluster transport (storage transport).

SSL/TLS have some overhead. This is especially true in the JVM world which is not as performant for handling SSL/TLS unless you are using Netty/OpenSSl integration. 

If possible, use no encryption for the `cluster transport` (`storage transport`), and deploy your Cassandra nodes in a private subnet, and limit access to this subnet to the `client transport`. Also if possible avoid using TLS/SSL on the client transport and do client operations from your app tier, which is located in a non-public subnet. 

However, that is not always possible. You may work in an industry that requires the use of encrypted transports like the U.S. Health Insurance Portability and Accountability Act (HIPAA), Germany’s Federal Data Protection Act, 
The Payment Card Industry Data Security Standard (PCI DSS), or U.S. Sarbanes-Oxley Act of 2002. Or you might work for a bank or other financial institution. Or it just might be a corporate policy to encrypt such transports.

Another area of concern is authorization, and encrypted data at rest.
Cassandra’s has essential security features: authentication, role-based authorization, transport encryption (JMX, client transport, cluster transport), as well as data at rest encryption (encrypting SSTables).

This article will focus just on setting up encryption for the Cassandra `client transport` (CQL).




#### References

* Carpenter, Jeff; Hewitt, Eben (2016-06-29). ***Cassandra: The Definitive Guide: Distributed Data at Web Scale.*** O'Reilly Media. 

