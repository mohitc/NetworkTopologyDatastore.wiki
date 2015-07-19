This page describes the topological constructs used in the Network Topology Datastore. These constructs are based loosely on the definitions in ITU-T G.805. 

All topological constructs inherit the _TopologyElement_ interface which provides methods to access generic information such as a unique identifier, a String label and map of properties that can be associated to each topological entity. 


### Connection Points and Ports
A connection point is an entity capable of terminating a connection in the network topology. A port is a special type of connection point, which can have multiple connection points as its children. An example of this relationship can be the RX ans TX connection points contained in an optical port. A connection point can have a parent entity, which is typically a network element. 

### Connections
A Connection represents the capability to traverse between two distinct connection points at a given network layer. A connection between two connection points contained in the same network element is classified as a **CrossConnect** while a connection between connection points on distinct network elements is a **Link**. All connections are associated with a network layer, and a Resource entity, which is used to describe the resources associated with the connection. Connections aslo contain a set of reservations, indicating the resources that have been reserved by services on this connection. 

### Services
Services are a generic abstraction to indicate a set of reservations on connections in a given network layer. A service can span between two connection points (PtpService) or between multiple connection points. Multi-point services are not supported yet, and currently only a special case of PtpServices termed _Trails_ are supported. A trail is characterized as a point to point service where the exact path information (ordered sequence of connections) between two connections points, and the associated resources reserved along this path is known. 

### Resource
A resource entity is used to describe resources (e.g. bandwidth, wavelengths, time slots etc) at a given network or technology layer. The generic resource interface implemented by all resource entities presents three methods for performing set operations such as 
* join() to compute the combined resources as a result of a join on two or more resources. For example, a join on a wavelength resource (D01, D02) with another wavelength resource (D03, D04) results in a wavelength resource (D01, D02, D03, D04). 
* canReserve(res) indicates if a Resource res is a subset of the existing resource. 
* availableResource (res) returns the available resources after the resource res has been reserved on the existing resource. This is equivalent to the set operation _(This - res)_

### NetworkElement
A network element represent an entity potentially capable of performing static (e.g. fixed filters or patch panels) or dynamic (e.g. routers, WSS) switching. A network element typically contains connection points, and _connections_ between connection points are used to traverse the network at any given layer.  

### Adaptation Functions
An adaptation function is a logical mapping that indicates how services in a given (_server_)
 network layer can expose topological entities in another (_client_) network layer. A simple example of this mapping is that of a wavelength trail in the WDM (server) layer that is then used to represent a link in the  
IP (client) layer. 