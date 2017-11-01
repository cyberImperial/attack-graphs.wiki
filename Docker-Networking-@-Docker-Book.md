The `docker0` interface is a virtual Ethernet bridge that connects our containers and the local host network. If we look further at the other interfaces on our Docker host, we’ll find a series of interfaces starting with `veth`.

Every time Docker creates a container, it creates a pair of **peer interfaces** that are
like opposite ends of a pipe (i.e., a packet sent on one will be received on the
other):
- one of the peers of the container becomes eth0 interface
- other peer gets a unique name (like **veth**3c6a)

You can think of a veth interface as one end of a virtual network cable. One end is plugged into the docker0 bridge, and the other end is plugged into the container. By binding every veth* interface to the docker0 bridge, Docker creates a virtual subnet shared between the host machine and every Docker container. (thus, every created container gets connected by default to the docker0 network)

```
root@b9107458f16a:/# traceroute google.com
traceroute to google.com (74.125.228.78), 30 hops max, 60 byte packets

172.17.42.1 (172.17.42.1)  
...
```