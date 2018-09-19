# Welcome to the SDN CtrlBnchMrk (CBM) Project Wiki!


# INTRODUCTION

Software Defined Networks (SDN) have become a relevant topic in the last decade for networking engineers and computer scientists. In consequence, the number of open SDN controllers introduced to handle network flows among switches and application modules have been arising. Controllers play a key role in this new model because of their capability to manage network flows in a centralised way. They provide a global view of the entire network making easier network administration tasks in a world where IoT, 4g and 5G keep adding devices to the biggest network - The Internet [1]. 

In traditional networking, the data plane and the controlling plane are built into the hardware device. The data plane is the physical part in charge of connect network devices and forward traffic according to some rules committed by the control plane. SDN paradigm takes the control plane out of the hardware device and establishes a different entity in charge to manage and monitor network behaviour [2]. With this approach, networks become more versatile, and new features could be added by network designers and administrator using the northbound APIs and southbound APIs, which managed the SDN controller (Control Plane) and the switches (Data Plane) respectively.

Due to the controller’s importance in SDN networks, performance and scalability are critical metrics that researches and SDN community aim to evaluate. Some questions that arise among researchers are how many and how fast a controller can forward packets to different switches.

Over ten years myriad controllers have been introduced, open and commercial controllers with different architectures and APIs have been developed. It is essential for network designers to select the correct ones according to their performance, scalability capacity and different features like GUI, documentation, programming language, REST API support, OpenFlow version support and OpenStack Neutron support among others; like Khondoker, Zaalouk, Marx and Bayarou [3] proposed on his job about a comparison among controllers using a Multi-Criteria Decision Making (MCD) method. Thus, metrics like throughput, rate of data and latency in terms of RTT will be analysed in this project to benchmark the most relevant SDN controllers in the community. The controllers to be analysed based on popularity are OpenDaylight (ODL), ONOS, Ryu, OpenContrail, Faucet, Floodlight, NOX, POX and Trema.

In this way, this research proposal will explain the significance of the research project, will establish the research question, its aim, its objectives and will delimit the scope of the same. It will explain the methodology and the tasks to follow and the expected outcomes at the end of the project.

1.  Asadollahi, S., Goswami, B., Raoufy, A.S., and Domingos, H.G.J.: ‘Scalability of software defined network on floodlight controller using OFNet’, in Editor (Ed.)^(Eds.): ‘Book Scalability of software defined network on floodlight controller using OFNet’ (2017, edn.), pp. 1-5
2.   Research, P.J., and Raj, P.: ‘Topology-based analysis of performance evaluation of centralized vs. distributed SDN controller’, in Editor (Ed.)^(Eds.): ‘Book Topology-based analysis of performance evaluation of centralized vs. distributed SDN controller’ (2018, edn.), pp. 1-8
3.   Khondoker, R., Zaalouk, A., Marx, R., and Bayarou, K.: ‘Feature-based comparison and selection of Software Defined Networking (SDN) controllers’, in Editor (Ed.)^(Eds.): ‘Book Feature-based 
