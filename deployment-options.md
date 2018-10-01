Please note that these options can be used in a mix and max way, they are not exclusive and should be used at your deployment's convience.

# Option A - One BIG-IP Controller per namespace, each Controller sitting in the same namespace he is watching objects for.

I find this is the most desirable consideration because there is the highest level of isolation. Containers are isolated in namespaces and in BIG-IP each namespaces corresponds to its own partition which provides additional isolation. Even If the number of namespaces is high BIG-IP Controller is a very lightweight process resource usage will be low anyway. On the other hand, If the VIPs in the BIG-IP use public addresses and the number of namespaces is high this might not be a suitable option.

![Deployment option A](https://raw.githubusercontent.com/wiki/f5devcentral/f5-bd-routing-vip/images/diagram_configuration_a.png)

# Option B - One BIG-IP Controller for all namespaces or a set of namespaces

In this case several namespaces will share the same routing-vip and partition. Although this doesn't provide the additional isolation of independent BIG-IP controllers and separate partitions for each namespace this option optimizes the number of IP addreses required by the VIPs.

![Deployment option B](https://raw.githubusercontent.com/wiki/f5devcentral/f5-bd-routing-vip/images/diagram_configuration_b.png)

A variation of this method would be to setup a BIG-IP controller for a set of namespaces. BIG-IP Controller can be configured to track a list of namespaces or namespaces matching a given label.

In both cases the BIG-IP Controller will need rights to watch configuration channel of the namespaces it is configured to track.

# Option C - One BIG-IP Controller per namespace, each namespace with it's own VIP but sharing the IP address

In this case we are talking about the following scenario:

- We want to have the same IP address for several namespaces.
- We want to have independent routing-vips for each namespace. Each routing-vip will be in a different port.

In general this option is not useful when using private addresses because there is no reason why to run short of private addresses. In the case of public addresses, in general this is not useful either when using web browsers or other applications that expect servers to be listening at a specific port.

![Deployment option C](https://raw.githubusercontent.com/wiki/f5devcentral/f5-bd-routing-vip/images/diagram_configuration_c.png)

Although this option is not useful for most use cases it can certainly usefulness for some less common use cases.

This option is like Option A but before deploying the routing-vip iApp the virtual-address that is going to be shared amongst the different routing-vips has to be created in partition /Common. Creating this shared virtual-address can be done in an automated manner too.

