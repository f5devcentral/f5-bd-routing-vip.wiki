# Overview

The L7 routing-vips and routes ConfigMaps can be deployed with any automation tool and for convinience Ansible roles are provided.

Two Ansible roles are provided:

* `roles/routing-vip-setup-app-routes`
* `roles/routing-vip-cleanup-app-routes`

They are used to deploy a routing-vip and a set of L7 routes and their cleanup respectively. 

The cleanup role is symmetric to the setup role (basically it performs the actions in reverse) therefore in this page we will focus in the setup role. The setup role expects that has the application backends already deployed. It is recommended that this later should be implemented in its own role for sake of a clean design.

The setup and cleanup roles have two files:

* `roles/routing-vip-{setup,cleanup}-app-routes/tasks/main.yml` - base setup or cleanup (this includes the routing-vip)
* `roles/routing-vip-{setup,cleanup}-app-routes/tasks/routes.yml` - setup or cleanup of all the L7 routes to be attached to the routing-vip

# `main.yml` - base setup or cleanup (this includes the routing-vip)

See the next sections of the file in order as they appear in the yaml file


1. Actions in BIG-IP before the CC Configs can be deployed

   This adds to the BIG-IP library the iApp templates for the L7 routing-vip and the L7 routes but actually doesn't instantate any service

2. Push configurations to BIG-IP Controller / CC - Container Connector

   This deploys the ConfigMap of the routing-vip and has an include_tasks of routes.yml 

# `routes.yml` - setup or cleanup of all the L7 routes to be attached to the routing-vip

  It contains a single task that applies in a loop the ConfigMaps for each L7 route. The ConfigMap names are taken from a list defined in a variables file. See next for more details in this variables file.

The routes.yml task inherits the variables "namespace" and "routes" (a list of all L7 ConfigMaps for the given namespace). This is indicated by the following include_tasks of main.yml:

```
- name: For each namespace, add the routes to the routing-vip in the BIG-IP (outer loop)
  include_tasks: routes.yml
    namespace={{ item.key }}
    routes={{ item.value }}
  with_dict: "{{ route_tmpl_files }}"
```

# Variables file - `main.yml` and `routes.yml` depend on externally defined variables

A sample routing-vip.vars variables file can be found in the ansible folder.

```
# a list of namespaces of the applications
namespaces:
  - demo1

# a list of namespaces where to deploy the BIG-IP controller
ccdeployment_namespaces:
  demo1: demo1

# routing-vip's IP address and port
routingvip: 
  demo1: "209.194.169.145"

# the ConfigMap for the routing-vips
routing_vips:
  demo1: routing-vip.demo1.yaml

# a dictionary with a list of ConfigMap L7 routes for each namespace
route_tmpl_files:
  demo1: { host1.bd.f5.com_.yaml, host1.bd.f5.com_shop.yaml, host2.bd.f5.com_.yaml }
```

# Last but not least

This is a sample automation. Feel free to modify it to handle more elaborated use cases.


