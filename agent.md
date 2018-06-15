# To answer this:

> That would be good Bob. BTW, can you write up a short description justifying the agent (what it does and why we can’t get work done otherwise), how will it get installed (hopefully it can be docker container), what system privileges it needs (hopefully we are looking at just read privileges - any actual config change goes through openstack APIs), etc. 

## what it does

Agent at minimum runs on openstack node which has admin api access credentials and able to perform platform level tasks without hinderance.  Ideally it can also run on each node which is in the cluster. 

Agent gatways mex api to openstack api. It also deals with k8s api inside k8s cluster which is hosted on kvm instances via nova. Potentially there are multiple such k8s clusters. 

Agent implements apis that can be used to instantiate k8s clusters on multiple kvm instances on demand per tenant. 

Agent facilitates creation of networks and subnets and floating ips via neutron. It may also set up ml2 or bridge or other network plugins. It will also need to set up iptables rules for forward and masquerade for networks and bridges. It also acts as a load balancer and reverse proxy, not just for kvm instances, but also k8s pods. It sets up k8s cni networks on top of neutron subnets. It adjusts neutron routers to cope with k8s bgp based cni subnets. Agent carries out paths spanning many subnets, nat, overlay networks and port mappings, external ip management, to facilitate mobile apps access the deployment in k8s. It provides tls and other security termination, mex specific token credentials for network resources per tenant. 

Agent provides dynamic dns service for pods, services, deployments, nova instances and other resources. 

Agent collects platform level (i.e. openstack and k8s) as well as machine and app level telemetry and aggregate and filter them before processing,  reacting, and forwarding them. 

Agent monitors platform runtime, resources, instance health, and react, remedy, report and recover. 

Agent facilitates CRM to coordinate and orchestrate cloudlets. 

Agent makes tenant billing, quota, and security and isolation possible via a variety of plugins.

## why it is heeded 


Agent is a critical architectural element in CRM design. The features listed above are only possible when agent is placed properly with sufficient credentials and access level on the platform. 


## how it will get installed

Agent has to run as a standalone daemon.  A static 64bit binary will be installed on the host. It can be containerized and run inside docker but that is insufficient. Agents need full access to the host. 

Because agent has to manage some part of the platform host, it is necessary to have root permission.


## what system priviledge needed

Agent needs to be installed and run as a root capable daemon. 
