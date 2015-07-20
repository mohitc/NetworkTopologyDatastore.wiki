The Network Topology Datastore consists of multiple Java packages, and uses Ant to compile the projects. A summary of the same is provided below. 

* **TopologyElements**: This package consists of the basic interface definitions for all topological constructs and a _TopologyManager_ interface which is used to perform operations on the corresponding data-store implementations 
* **TopologyProvider**: An in-memory transient data store implementation built for high access speeds, but with limited scalability. 
* **PersistentTopologyProvider**: A persistent data store implementation built using JPA, which is configured with a PostgreSQL server as a back-end by default.
* **TopologyProviderTest**: A collection of JUnit test suites to verify the basic operations of the data store implementations  
* **TopologyWebService**: A web service implementation based on Jetty and Jersey to provide RESTful interfaces to access the data stores. 

The sources of the implementations can be downloaded from GitHub. Most projects depend on the base _TopologyElements_ package, and the _TopologyProviderTest_ and _TopologyWebService_ also depend on the implementation of data store implementation that is being used in the backend. 

To generate notifications, the implementation uses Aspects (AspectJ) and requires that the aspectjweaver jar be included at runtime as a VM argument 
`-ea -javaagent:../TopologyElements/jars/aspectj/aspectjweaver.jar`

