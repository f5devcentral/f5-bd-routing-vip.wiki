In this page we explain how to deploy a L7 routing-vip using BIG-IP controller and ConfigMaps.

Please note: before deploying a L7 route please deploy the routing-vip otherwise the L7 route will not be created. Likewise before deleting a routing-vip the attached L7 routes should be deleted. The routing-vip will not be effectibely deleted from the BIG-IP configuration until all the L7 routes which depend on this routing-vip are previously deleted.

This routing-vip solution uses a BIG-IP specific ConfigMap for the routing-vip and the L7 routes. These ConfigMaps deploys iApps. In general to deploy iApps with BIG-IP Controller is documented in https://clouddocs.f5.com/products/connectors/k8s-bigip-ctlr/v1.6/#iapps

The provided L7 routing-vip is implemented by an iApp named f5bd.routing-vip and is located in the configmaps directory. The only hard requirement of this iApp or any other iApp that we might want to use to implmement the routing VIP is that it has to create an LTM policy to which we will attach the L7 routes on demand.

The provided L7 routing-vip iApp has the following parameters in the ConfigMap (see configmaps/routing-vip.demo1.yaml):

```
          "iappVariables": {
            "var__prefix": "demo1", 
            "var__custom_clientssl_profile": "/Common/custom-client-ssl",
            "var__vs_address": "209.194.169.145",
          }

```
Where these variables are:

* `var__prefix`: it's just a convinience to create all iApp generated configuration with this prefix in their names. 
* `var__custom_clientssl_profile`: a clientssl profile that needs to be previously created in the /Common partition
* `var__vs_address`: the IP address of the VIP server

As mentioned above, the routing-vip iApp is instantiated with a BIG-IP ConfigMap. See the example routing-vip/routing-vip.demo1.yaml which deploys the routing-vip in the namespace "demo". From the ConfigMap is worth mentioning the following section:

```
        "backend": {
          "serviceName": "default-backend",
          "servicePort": 8080
        },
```

where a dummy backend is used. The serviceName is just a backend used to trigger the BIG-IP Controller deploy the iApp but the containers of this service are actually not used by the routing-vip: by default_rule of the the LTM (see below) does reset the connection rather than sending it to a default pool. This can be adapted to your needs.

I chose to create the routing-vip iApp with tmsh2iapp. If you need a different configuration for the routing-vip you can easily create your own routing-vip iApp with only tmsh syntax knowledge. See <link> for more information. The only requirement of the routing-vip iApp is to have an LTM policy with an LTM policy with a default rule. 

See next the LTM policy used in the provided routing-vip with a default rule not selecting any pool:

```
ltm policy demo1-routing-policy {
    controls { forwarding asm }
    requires { http }
    rules {
        default_rule {
            actions {
                0 {
                    log
                    write
                    facility local0
                    message "No pool selected. There was no policy rule that selected a pool. Check the deployed ConfigMaps in your Kubernetes or Openshit environment and check if these are instantiated in the BIG-IP."
                    priority info
                }
                1 {
                    asm
                    disable
                }
            }
            ordinal 10000
        }
    }
    status legacy
    strategy /Common/best-match
}
```
One easy modification to this policy could be to select a default pool (the backend specified in the ConfigMap) to service a vanity page when there is no matching L7 route.

