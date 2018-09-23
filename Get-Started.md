CBM is built on Docker Containers, following the next architecture:

![HLD](https://github.com/mauriciodtdt/ctrlbnchmrk/blob/master/doc/HLD%20Architecture.png)

Docker containers can be found in: https://hub.docker.com/u/mauriciodtdt/
Or you can build your own container, there just need to run OpenFlow Protocol V1 on Port 6633

# Requirements:
1. Pull Docker Containers to your host machine
   Currently, CBM has been tested on Ryu

2. Pull git repository on /opt/

3. Run docker-compose.yml file to create the docker environment (Just one time)
```
root@sdnctrls:~$ docker-compose -f /opt/ctrlbnchmrk/docker/docker-compose.yml up --no-start
```

4. Copy /opt/ctrlbnchmrk/ into docker volume
```
root@sdnctrls:~$ docker volume inspect docker_shareVolume 
[
    {
        "CreatedAt": "2018-09-23T14:40:53+10:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": **"/var/lib/docker/volumes/docker_shareVolume/_data",**
        "Name": "docker_shareVolume",
        "Options": null,
        "Scope": "local"
    }
]
root@sdnctrls:~$ cp /opt/ctrlbnchmrk /var/lib/docker/volumes/docker_shareVolume/_data
``` 


# Usage

The Ruler is in charge to deploy the whole docker environment using docker-compose.yml file (can be customized).

```
root@sdnctrls:/opt/ctrlbnchmrk# ./bin/ruler.sh -D ryu
Deploying the environment
Creating network "docker_ctrlbnchmrk_net" with driver "bridge"
Creating odl     ... done 
Creating ryu     ... done 
Creating cbench  ... done 
Creating mininet ... done 
Starting cbench  ... done 
Starting mininet ... done 
Starting ctrl_ryu ... done
```
## Manual Tests
Mininet and Cbench can be run individually on their respective containers.

To run Cbench manually:
```
root@sdnctrls:/opt/ctrlbnchmrk# docker exec cbench cbench -c 10.0.1.10
cbench: controller benchmarking tool
   running in mode 'latency'
   connecting to controller at 10.0.1.10:6633 
   faking 16 switches offset 1 :: 16 tests each; 1000 ms per test
   with 100000 unique source MACs per switch
   learning destination mac addresses before the test
   starting test with 0 ms delay after features_reply
   ignoring first 1 "warmup" and last 0 "cooldown" loops
   connection delay of 0ms per 1 switch(es)
   debugging info is off
05:32:06.639 16  switches: flows/sec:  50  28  50  28  28  50  50  52  50  50  50  50  50  50  50  50   total = 0.735921 per ms 
...
...
RESULT: 16 switches 15 tests min/max/avg/stdev = 424.00/858.00/674.98/143.13 responses/s
```

To run Mininet manually:

```
root@sdnctrls:/opt/ctrlbnchmrk# docker exec -it --privileged mininet mn --controller=remote,ip=10.0.1.10 --topo=tree,2
*** Error setting resource limits. Mininet's performance may be affected.
*** Creating network
*** Adding controller
*** Adding hosts:
h1 h2 h3 h4 
*** Adding switches:
s1 s2 s3 
*** Adding links:
(s1, s2) (s1, s3) (s2, h1) (s2, h2) (s3, h3) (s3, h4) 
*** Configuring hosts
h1 h2 h3 h4 
*** Starting controller
c0 
*** Starting 3 switches
s1 s2 s3 ...
*** Starting CLI:
mininet> h1 ping h2
PING 10.0.0.2 (10.0.0.2) 56(84) bytes of data.
64 bytes from 10.0.0.2: icmp_seq=1 ttl=64 time=14.8 ms
64 bytes from 10.0.0.2: icmp_seq=2 ttl=64 time=0.182 ms
--- 10.0.0.2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.182/7.517/14.853/7.336 ms
```


## Automated Performance Test
There are 7 tests available to run on the deployed SDN Controller
Currently (1,2,3)

Performance Tests Options:
1. Network Topology Discovery Time
2. Asynchronous Message Processing Time - Cbench Latency
3. Asynchronous Message Processing Rate - Cbench Throughput
4. Reactive Path Provisioning Time
5. Network Topology Change Detection Time
6. Network Discovery Size
7. Network Re-Provisioning Time


### 1. Network Topology Discovery Time

Step 1: Modify ctrlbnchmrk/etc/config.py file to modify number of switches to be deployed in a linear topology (This will be automated in some point)
```
MININET_CONFIG = {
   'SWITCH_NUM': 50
}

```

Step 2: Run Performance Test Number 1 with `./ruler.sh -T ryu 1` (May need root privileges)

```
mauricio@sdnctrls:/mnt/sdncontrollers/ctrlbnchmrk$ sudo ./bin/ruler.sh -T ryu 1
Controller: ryu
50
tshark -q -i br-ec8600b28845 -d tcp.port==6633,openflow -V     | egrep 'Arrival Time|Source Port|ID|In port|OFPT_FEATURES_REPLY|PACKET_(IN|OUT)|dpid|Port component|Reason'
timestamp;test;cpu;ram
2018-09-23 13:57:55,108;DOCKER;0.000000;32
2018-09-23 13:57:57,115;DOCKER;0.116561;33
2018-09-23 13:57:59,120;DOCKER;0.000000;33
2018-09-23 13:58:01,126;DOCKER;0.000000;33
2018-09-23 13:58:03,132;DOCKER;0.015910;33
2018-09-23 13:58:05,140;DOCKER;40.308319;35
2018-09-23 13:58:07,149;DOCKER;33.277814;36
2018-09-23 13:58:09,156;DOCKER;32.756531;36
2018-09-23 13:58:11,159;DOCKER;4.363112;36
2018-09-23 13:58:13,167;DOCKER;4.255724;36
Links: 98
Switches 50
TSHARK_DONE
```

Step 3: Run a linear topology on Mininet (This process will be automated to support more topologies)

```
root@mininet-node:~# mn --controller=remote,ip=10.0.1.10 --topo=linear,50
*** Error setting resource limits. Mininet's performance may be affected.
*** Creating network
*** Adding controller
*** Adding hosts:
...
...
*** Starting 50 switches
```

Step 4: Plot results saved on /opt/ctrlbnchmrk/data folder

```
mauricio@sdnctrls:/opt/ctrlbnchmrk/ctrlbnchmrk$ sudo ./plot_links.py 
Packets: 98
Network Topology Time: 0:00:00.135248
```

![Network Discovery Time](https://github.com/mauriciodtdt/ctrlbnchmrk/blob/master/doc/discovery_links.png)

### 2. Asynchronous Message Processing Time - Cbench Latency

```
root@sdnctrls:/opt/ctrlbnchmrk# ./bin/ruler.sh -T ryu 2
Controller: ryu
timestamp;test;switches;macs;avgflows/s
2018-09-22 05:29:22,926;CBENCH;5;100;791.11
2018-09-22 05:29:25,139;CBENCH;5;100;776.48
```

### 3. Asynchronous Message Processing Rate - Cbench Throughput

```
root@sdnctrls:/opt/ctrlbnchmrk# ./bin/ruler.sh -T ryu 3
Controller: ryu
timestamp;test;switches;macs;avgflows/s
2018-09-22 05:43:38,121;CBENCH;5;100;2059.28

```