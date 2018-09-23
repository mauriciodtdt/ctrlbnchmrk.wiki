The CBM Project follows the IETF considerations about benchmarking SDN Controllers. 

[IETF Benchmarking Tests Considerations](https://tools.ietf.org/html/draft-ietf-bmwg-sdn-controller-benchmark-meth-09)

This project will cover next scenarios:

| Category | Test Number | Test Name | Test Definition |
|---|---|---|---|
|Performance | 1	| Network Topology Time	| The time taken by controller(s) to determine the complete network topology, defined as the interval starting with the first discovery message from the controller(s) at its Southbound interface, ending with all features of the static topology determined.|
| Performance |	2 |	Asynchronous message processing time |	The time taken by controller(s) to process an asynchronous message, defined as the interval starting with an asynchronous message from a network device after the discovery of all the devices by the controller(s), ending with a response message from the controller(s) at its Southbound interface. |
| Performance | 3 |	Asynchronous Message Processing Rate	| The number responses to asynchronous messages per second (such as new flow arrival notification message, link down, etc.) for which the controller(s) performed processing and replied with a valid and productive (non-trivial) response message.|
| Performance | 4 | 	Reactive Path Provisioning | Time	The time taken by the controller to setup a path reactively between source and destination node, defined as the interval starting with the first flow provisioning request message received by the controller(s), ending with the last flow provisioning response message sent from the controller(s) at its Southbound interface.|
| Performance | 5 | 	Network Topology Change Detection Time	| The amount of time required for the controller to detect any changes in the network topology, defined as the interval starting with the notification message received by the controller(s) at its Southbound interface, ending with the first topology rediscovery messages sent from the controller(s) at its Southbound interface.|
| Scalability | 6 | 	Network Discovery Size	| Measure the network size (number of nodes and links) that a controller can discover, defined as the size of a network that the controller(s) can discover, starting from a network topology given by the user for discovery, ending with the topology that the controller(s) could successfully discover.| 
| Scalability | 7 |	Network Re-Provisioning Time	| The time taken to re-route the traffic by the Controller, when there is a failure in existing traffic paths, defined as the interval starting from the first failure notification message received by the controller, ending with the last flow re-provisioning message sent by the controller at its Southbound interface.|