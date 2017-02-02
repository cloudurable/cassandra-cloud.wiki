Cassandra allows you to secure the `client transport` (CQL) as well as the cluster transport (storage transport).

SSL/TLS have some overhead. This is especially true in the JVM world which is not as performant for handling SSL/TLS unless you are using Netty/OpenSSl integration. 

If possible, use no encryption for the `cluster transport` (`storage transport`), and deploy your Cassandra nodes in a private subnet, and limit access to this subnet to the `client transport`. Also if possible avoid using TLS/SSL on the client transport and do client operations from your app tier, which is located in a non-public subnet. 

However, that is not always possible. You may work in an industry that requires the use of encrypted transports like the U.S. Health Insurance Portability and Accountability Act (HIPAA), Germany’s Federal Data Protection Act, 
The Payment Card Industry Data Security Standard (PCI DSS), or U.S. Sarbanes-Oxley Act of 2002. Or you might work for a bank or other financial institution. Or it just might be a corporate policy to encrypt such transports.

Another area of concern is authorization, and encrypted data at rest.
Cassandra’s has essential security features: authentication, role-based authorization, transport encryption (JMX, client transport, cluster transport), as well as data at rest encryption (encrypting SSTables).

This article will focus just on setting up encryption for the Cassandra `client transport` (CQL).

Data that travels over the `client transport` across a network could be accessed by someone you don't want accessing said data with tools like wire shark. If data includes private information, SSN number, credentials (password, username), credit card numbers or account numbers, then we want to make that data unintelligible to any and all 3rd parties. This is especially important if we don't control the network. You can also use TLS to make sure the data has not been tampered with whilst traveling the network. The Secure Sockets Layer (SSL) and Transport Layer Security (TLS) protocols are designed to provide these features (SSL is the old name for what became TLS but many people still refer to TLS as SSL).

Cassandra is written in Java. Java defines the JSSE framework which in turn uses the [Java Cryptography Architecture (JCA)](http://docs.oracle.com/javase/8/docs/technotes/guides/security/crypto/CryptoSpec.html#Design). JSSE uses cryptographic service providers from JCA. 


#### Setting up client config

The client transport encryption protects data as it moves from clients to server nodes in the cluster. 

The `client_encryption_options` are stored in the cassandra.yaml.


```

# enable or disable client/server encryption.
client_encryption_options:
    enabled: false
    # If enabled and optional is set to true encrypted and unencrypted connections are handled.
    optional: false
    keystore: conf/.keystore
    keystore_password: cassandra
    require_client_auth: false
    # Set trustore and truststore_password if require_client_auth is true
    # truststore: conf/.truststore
    # truststore_password: cassandra
    protocol: TLS
    algorithm: SunX509
    store_type: JKS
    cipher_suites: [TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384, TLS_ECDH_anon_WITH_AES_256_CBC_SHA]

```

#### References

* Carpenter, Jeff; Hewitt, Eben (2016-06-29). ***Cassandra: The Definitive Guide: Distributed Data at Web Scale.*** O'Reilly Media. 
* https://developer.jboss.org/wiki/KeystoreFormatsJKSAndPEMCheatsheet
* http://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html#CreateKeystore
* https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/FIPS.html

