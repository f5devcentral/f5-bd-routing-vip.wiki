In this page we explain how to deploy a L7 route using BIG-IP controller and ConfigMaps.

Please note: before deploying a L7 route please deploy the routing-vip otherwise the L7 route will not be created. Likewise before deleting a routing-vip the attached L7 routes should be deleted. The routing-vip will not be effectibely deleted from the BIG-IP configuration until all the L7 routes which depend on this routing-vip are previously deleted.

This routing-vip solution uses a BIG-IP specific ConfigMap for the routing-vip and the L7 routes. These ConfigMaps deploys iApps. In general to deploy iApps with BIG-IP Controller is documented in https://clouddocs.f5.com/products/connectors/k8s-bigip-ctlr/v1.6/#iapps

In our use case the L7 route is implemented by an iApp named f5bd.route and is located in the configmaps directory. This iApp attaches an LTM policy rule to the LTM policy previously created by the routing-vip iApp. Actually, the main parameter of f5bd.route is used to specify the path to the existing LTM policy:

```
          "iappVariables": {
            "var__policy_path": "/demo/demo1-routing-policy",
```
Next is shown all the parameters of the provided f5bd.route iApp. A description is added to the different parameters:
```
          "iappVariables": {

            "var__policy_path": "/demo/demo1-routing-policy",
            # Full path to the LTM policy deployed by the routing-policy. This is where the L7 route will be attached to as a rule.
            "var__asm_policy_path": "/Common/WAF_policy",
            # Full path to an existing ASM policy in the /Common partition.
            # This variable is optional. When the variable is not defined in the ConfigMap there is no ASM policy to be applied.

	    # There are two host parameters for supporting deployments where GSLB. If not using GSLB the parameters can have the same FQDN.

            "var__gslb_host": "host1.bd.f5.com",
            # This is the value of the HTTP Host header to match. It is meant to be used the global FQDN.
            "var__dc_host": "host1.dc1.bd.f5.com",
            # This is the value of the HTTP host header to match. It is meant to be the DC specific FQDN.
	
            "var__uri": "/",
            # This is the path to match   

	    # The remaining parameters are common parameters used for pools

	    # Pool monitor to use, these are standard http/https monitor options
            "monitor__http_or_https": "http",
            "monitor__interval": "5",
            "monitor__timeout": "16",
            "monitor__request": "GET / HTTP/1.0\\r\\nHost: host1.bd.f5.com\\r\\nUser-Agent: BIG-IP\\r\\nAccept: */*\\r\\n\\r\\n",
            "monitor__response": "HTTP/1.[01] 200",

            # Pool specific parameters
            "pool__slow_ramp_setvalue": "30",
            "pool__min_active_members": "1",
            "pool__lb_method": "least-sessions",
            "pool__tcp_queue_enabled_or_disabled": "disabled",
            "pool__tcp_queue_length": "50",
            "pool__tcp_queue_timeout": "500"
          }
```

There are three route ConfigMaps examples in the configmaps directory:

```
	route-host1.bd.f5.com.yaml
	route-host1.bd.f5.com-shop.yaml
	route-host2.bd.f5.com.yaml
```

For convenience I have used a name convention for the file names in the form of route-<fqdn>+<path> where the leading "/" is not used and "/" is replaced with "-". The ConfigMap name also matches this convention.

It is worth to mention that although in this repository only the f5bd.route iApp is provided for creating L7 routes actually each L7 route could use it's own different iApp template. This brings the possibility of having higher flexibility of providing different functionalities for each route. Regardless of which iApp is used to implement a L7 route at the end of the day each route will have it's own LTM policy rule attached to the routing-vip. The ownership of these rules is handled automatically by the iApps framework with the app-service tag. Next is an LTM policy example for the host1.bd.f5.com/ route:

```
### tmsh config

ltm policy demo1-routing-policy {
    app-service /demo/demo_routing-vip.app/demo1_routing-vip
    controls { forwarding asm }
    requires { http }
    rules {
        default_rule {
            app-service /demo/demo_routing-vip.app/demo1_routing-vip
        }
        host1.bd.f5.com_ {
            app-service /demo/demo_host1.bd.f5.com.app/demo_host1.bd.f5.com
            actions {
              [...]
            }
            conditions {
              [...]
            }
        }
```

Where the LTM policy and it's default rule are owned by the demo_routing-vip app-service and the rule for the host1.bd.f5.com/ route is owned by the demo_host1.bd.f5.com app-service.


This f5bd.route iApp could have as many features as desired, LTM policies allow for a huge range of options (see next screenshots) including sending the request to another VIP.

The f5bd.route iApp is not generated with tmsh2iapp (tmsh2iapp doesn't support adding a single rule to an existing LTM policy). Thus if additional features are required modifying the iApp will not be as simple as with the routing-vip but the iApp syntax is not that much different from tmsh.

For completness, next it is shown checking the statistics of the LTM policy rules which is done normally like with any other LTM policy:

```
(Active)(/demo)(tmos)# show ltm policy

---------------------------------
Ltm::Policy: demo1-routing-policy
---------------------------------
Virtual Server Name     N/A
                      
Status                
  Actions invoked   :    30
  Actions succeeded :    30

  --------------------------------------------------------------
  | Rule                              Action  Invoked  Succeeded
  --------------------------------------------------------------
  | default_rule               0 [log write]        6          6
  | default_rule             1 [asm disable]        6          6
  | host1.bd.f5.com_         0 [asm disable]        4          4
  | host1.bd.f5.com_      1 [forward select]        4          4
  | host1.bd.f5.com_shop      0 [asm enable]        3          3
  | host1.bd.f5.com_shop  1 [forward select]        3          3
  | host2.bd.f5.com_          0 [asm enable]        2          2
  | host2.bd.f5.com_      1 [forward select]        2          2
```

Notice that the name of the LTM policy rule uses "_" to replace the "/" symbol.

