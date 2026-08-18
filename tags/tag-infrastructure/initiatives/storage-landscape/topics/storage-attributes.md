# 3 Attributes of a storage interface or system

Storage systems and services have a variety of interfaces which are suitable for different use cases and tend to be composed of multiple layers which each impact different attributes of the system.

When choosing an overall storage solution, the different attributes of the desired solution need to be considered.

It is important to note that different storage systems are built with different design objectives, and may be architected to optimise for one or more storage attributes which may in turn impact another storage attribute.

## 3.1 Availability
Availability of a storage system defines the ability to access the data during failure conditions.   The failures may be due to failures in the storage media, transport, controller or any other component in the system.

Availability defines how access to the data continues during a failure condition and also how access to the data is re-routed (or failed-over) to another access node in the event that the node that is accessing the data is unavailable.

The availability attribute can sometimes be referred to as a Recovery Time Objective (RTO) after a failure i.e. the time between a failure occurring and service being recovered.

Availability can be measured in Uptime as a % of availability (e.g. 99.9% uptime) as well as MTTF (mean time to failure) or MTTR (mean time to repair) which are measured in units of time.
## 3.2 Scalability
Scalability of a storage system can be measured by a number of criteria.   Different criteria may be important for different use cases and each define a set of architectural patterns that will need to be implemented in a storage system.

Criteria used to measure scalability include :

1. the ability to scale the number of clients that can access the storage system
2. the ability to scale throughput (e.g. MB/sec) or number of operations (e.g. per second) of a single interface
3. the ability to scale the capacity, in terms of data stored, of a single deployment of the storage system/service. This could be with respect to storage volume (GB/TB/PB) and/or number of individual items.
4. ability to scale the number of components in a storage system to facilitate (a), (b), or (c)
## 3.3 Performance
Similar to scalability, the performance of a storage system can be measured against different criteria, the relative importance of each depending on the use case.

Performance of a storage system is typically measured in terms of one or more of:

- latency to perform a storage operation
- the number of storage operations that are possible per second
- the throughput of data that can be stored or retrieved per second
## 3.4 Consistency
Consistency attributes of a storage system refer to the ability to access newly created data or updates to the same after it has been committed and applies to both:

- “read” operations returning the correct data after a “write”, “update” or “delete” - with or without a delay.
- any delays that occur between performing the data storage operation and the data getting committed to a non-volatile store or being fully protected.

Systems that have delays between read operations returning up-to-date data, and/or delays before all data is protected after getting committed are defined as being “eventually consistent”.   If there are no delays, the system is defined as being “strongly consistent”.  Consistency is discussed in further detail in the Appendix.

The consistency attribute can sometimes be referred to as a Recovery Point Objective (RPO) after a failure i.e. the amount of tolerated data loss (usually measured in time, based on the consistency delay) when a component or service in the storage system has suffered a failure.
## 3.5 Durability
Durability covers the attributes of a storage system that impact the ability for a data set to endure as opposed to just being accessible.   Multiple factors can impact the durability of a storage system, including:

- the data protection layers, such as how many copies of the data are available
- the levels of redundancy of the system
- the endurance characteristics of the storage media that is holding the data (e.g. SSD vs spinning disks vs tape)
- the ability to detect corruption of data (e.g. due to component failure or wear/usage) and the ability to use data protection functions to rebuild or recover the corrupted data (sometimes referred to as “bit-rot”)

## 3.6 Instantiation & Deployment
A storage system can be deployed or instantiated on-premises or in a cloud environment in a variety of ways which defines where the storage solution or service can be deployed and/or consumed:

Hardware: deployed as hardware solutions in a datacenter.   This limits the portability of the application and generally means that such systems cannot be deployed in a public cloud environment
Software: deployed as software components on commodity hardware, appliances or cloud instances.   Software solutions tend to be more platform agnostic and can be installed both on-premises as well as cloud environments.   Some software defined storage systems can also be deployed as a container and deployment can be automated by an orchestrator.
Cloud Services: consumed from public cloud providers.   Cloud services provide storage services in cloud environments.
