# Netwok Topology Datastore

The Network Topology Datastore (NTD) is an open source project to represent multi-layer telecommunication network topologies. Access to topological information is the basis for all orchestration operations in a communications network, and it is therefore imperative to have a common representation for network topologies spanning multiple network and technology layers. 

The NTD project identifies some key requirements for providing topological information which drive the software architecture for the project. 

## Generic Topological Presentation 
Multiple different standards have been proposed to represent topological information in multi-layer networks. The nuances of each of these standards have been developed initially with a specific technology and application scenario in mind, and while they can cover multiple technology layers, no one standard is widely used in for all technologies and deployments. The NTD project uses constructs loosely based on the ITU-T G.805 standards to represent network topologies, and a more detailed description of the topological constructs can be found here [INCLUDE LINK].   

## Storage 
Various application scenarios can impose different requirements on scale (number of elements), redundancy, and access latency on topology stores. No one store is ideally equipped to cover all deployment scenarios, and the NTD therefore incorporates the possibility of using different data stores for storing topological information. The current implementations implement an in-memory store optimized for low latency access, and a persistent data store based on relational databases using JPA. 

## Programmability
A key requirement for integrating the NTD within the telecommunication ecosystem is the ability to interact with other applications in a programmable fashion. By separating the access interfaces from the data store itself, the NTD allows for development of multiple access interfaces that can interact with the same data store in a uniform fashion. Furthermore, the NTD supports asynchronous notifications that indicate changes to topological constructs, which can be used as asynchronous triggers to initiate operations in other applications. 

