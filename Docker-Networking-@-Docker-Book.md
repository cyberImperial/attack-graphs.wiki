The `docker0` interface is a virtual Ethernet bridge that connects our containers and the local host network. If we look further at the other interfaces on our Docker host, we’ll find a series of interfaces starting with `veth`.

Every time Docker creates a container, it creates a pair of **peer interfaces** that are
like opposite ends of a pipe (i.e., a packet sent on one will be received on the
other):
- one of the peers of the container becomes eth0 interface
- other peer gets a unique name (like **veth**3c6a)

You can think of a veth interface as one end of a virtual network cable. One end is plugged into the docker0 bridge, and the other end is plugged into the container. By binding every veth* interface to the docker0 bridge, Docker creates a virtual subnet shared between the host machine and every Docker container. (thus, every created container gets connected by default to the docker0 network)

```
root@container:/# traceroute google.com
traceroute to google.com (74.125.228.78), 30 hops max, 60 byte packets

172.17.42.1 (172.17.42.1)  
...
```

We see that the next hop from our container is the docker0 interface gateway IP 172.17.42.1 on the host network. Docker networking enables this connectivity via firewall rules and NAT configuration.

There is no default access into our containers. We specifically have to open up ports to communicate to them from the host network. We see one example of this in the DNAT, or destination NAT, rule that routes traffic from our container to port 49161 on the Docker host.

```
Chain DOCKER (2 references)
target prot opt source destination
DNAT tcp 0.0.0.0/0
--
0.0.0.0/0
tcp dpt:49161 to
:172.17.0.18:6379
```

##### Docker network connection types

![ ](https://i.imgur.com/QoSg4tG.png)

#### Docker bridge

![ ](https://i.imgur.com/9A1fLbd.png)