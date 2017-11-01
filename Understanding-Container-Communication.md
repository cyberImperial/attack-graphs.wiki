[Reference here.](https://docs.docker.com/engine/userguide/networking/default_network/container-communication/)

#### Communicating to the outside world

Whether a container can talk to the world is governed by two factors. **The first factor is whether the host machine is forwarding its IP packets. The second is whether the host’s iptables allow this particular connection.**

IP packet forwarding is governed by the `ip_forward` system parameter. Packets can only pass between containers if this parameter is 1. Docker sets this to 1 by default, so the **Host** can forward packets from the Docker containers.

#### Communication between containers 

Whether two containers can communicate is governed, at the operating system level, by two factors.

* **Does the network topology even connect the containers’ network interfaces?** By default Docker will attach all containers to a single docker0 bridge, providing a path for packets to travel between them. See the later sections of this document for other possible topologies.

* **Do your iptables allow this particular connection?** Docker will never make changes to your system iptables rules if you set --iptables=false when the daemon starts. Otherwise the Docker server will add a default rule to the FORWARD chain with a blanket ACCEPT policy if you retain the default --icc=true, or else will set the policy to DROP if --icc=false.

You can run the iptables command on your Docker host to see whether the FORWARD chain has a default policy of ACCEPT or DROP:
```
# When --icc=false, you should see a DROP rule:

$ sudo iptables -L -n

...
Chain FORWARD (policy ACCEPT)
target     prot opt source               destination
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0
DROP       all  --  0.0.0.0/0            0.0.0.0/0
...

# When a --link= has been created under --icc=false,
# you should see port-specific ACCEPT rules overriding
# the subsequent DROP policy for all other packets:

$ sudo iptables -L -n

...
Chain FORWARD (policy ACCEPT)
target     prot opt source               destination
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0
DROP       all  --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER (1 references)
target     prot opt source               destination
ACCEPT     tcp  --  172.17.0.2           172.17.0.3           tcp spt:80
ACCEPT     tcp  --  172.17.0.3           172.17.0.2           tcp dpt:80
```


