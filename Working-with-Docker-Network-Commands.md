#### Example

Create two containers. By default both are connected to `bridge` network.
```
$ docker run -itd --name=container1 busybox
$ docker run -itd --name=container2 busybox
```

Create an isolated bridge network.
```
$ docker network create -d bridge --subnet 172.25.0.0/16 isolated_nw
```

Connect container2 to isolated network.Notice that container2 is assigned an IP address automatically. Because you specified a --subnet when creating the network, the IP address was chosen from that subnet.
```
$ docker network connect isolated_nw container2
```

Start a third container, but this time assign it an IP address using the --ip flag and connect it to the isolated_nw network using the docker run command’s --network option. **Because you connected container3 to the isolated_nw when you started it, it is not connected to the default bridge network at all.**
```
$ docker run --network=isolated_nw --ip=172.25.3.3 -itd --name=container3 busybox
```

![](https://docs.docker.com/engine/userguide/networking/images/working.png)