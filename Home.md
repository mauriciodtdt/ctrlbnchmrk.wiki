# Welcome to the SDN CtrlBnchMrk (CBM) Project Wiki!


# INTRODUCTION

Software Defined Networks (SDN) and SDN Controllers play a key role because of their capability to manage network flows in a centralised way and provide a global view of the entire network; making easier network administration tasks in a world where IoT, 4g and 5G keep adding devices to the biggest network - The Internet [1]. 

In traditional networking, the data plane and the controlling plane are built into the hardware. The data plane is the physical part in charge of connect network devices and forward traffic according to some rules committed by the control plane. SDN paradigm takes the control plane out of the hardware device and establishes a different entity in charge to manage and monitor network behaviour [2]. With this approach, networks become more versatile, and new features could be added by network designers and administrator using northbound APIs and southbound APIs, which managed the SDN controller (Control Plane) and the switches (Data Plane) respectively.

Due to the controller’s importance in SDN networks, performance and scalability are critical metrics that researches and SDN community aim to evaluate. Some questions that arise among researchers are how many and how fast a controller can forward packets to different switches. The CBM Project aims to answer this question and build a benchmarking tool to analyze metrics like throughput, rate of data and latency in terms of RTT to benchmark any SDN controller existing in the market.

This project will emphasis on next SDN Controllers:

1. OpenDaylight (ODL)
2. ONOS
3. Ryu
4. OpenContrail
5. Faucet
6. Floodlight
7. NOX
8. POX 
9. Trema.

1.  Asadollahi, S., Goswami, B., Raoufy, A.S., and Domingos, H.G.J.: ‘Scalability of software defined network on floodlight controller using OFNet’, in Editor (Ed.)^(Eds.): ‘Book Scalability of software defined network on floodlight controller using OFNet’ (2017, edn.), pp. 1-5
2.   Research, P.J., and Raj, P.: ‘Topology-based analysis of performance evaluation of centralized vs. distributed SDN controller’, in Editor (Ed.)^(Eds.): ‘Book Topology-based analysis of performance evaluation of centralized vs. distributed SDN controller’ (2018, edn.), pp. 1-8
