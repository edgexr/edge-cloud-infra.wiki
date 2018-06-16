# To answer this:

> That would be good Bob. BTW, can you write up a short description justifying the agent (what it does and why we can’t get work done otherwise), how will it get installed (hopefully it can be docker container), what system privileges it needs (hopefully we are looking at just read privileges - any actual config change goes through Openstack APIs), etc. 

## what it does

Agent at minimum runs on Openstack node which has admin api access credentials and able to perform platform level tasks without hinderance.  Ideally it can also run on each node which is in the cluster. 

Agent gateways MEX API to Openstack API. It also deals with k8s API inside k8s cluster which is hosted on KVM instances via nova. Potentially there are multiple such k8s clusters. 

Agent implements APIs that can be used to instantiate k8s clusters on multiple KVM instances on demand per tenant. 

Agent facilitates creation of networks and subnets and floating IPs via neutron. It may also set up ml2 or bridge or other network plugins. It will also need to set up iptables rules for forward and masquerade for networks and bridges. It also acts as a load balancer and reverse proxy, not just for KVM instances, but also k8s pods. It sets up k8s CNI networks on top of neutron subnets. It adjusts neutron routers to cope with k8s BGP based CNI subnets. Agent carries out paths spanning many subnets, NAT, overlay networks, port mappings, and external IP management, to facilitate mobile apps access the deployment in k8s. It provides TLS and other security termination endpoint, MEX specific token credentials for network resources, per tenant. 

Agent provides dynamic MEX internal DNS service for k8s pods, services, deployments, Openstack KVM instances and other resources. 

Agent collects platform level (i.e. Openstack and k8s) and machine and app level telemetry, and aggregate or filter them before processing, promptly reacting, and forwarding them for further logging and analysis. 

Agent monitors platform runtime, resources, instance health, and react, remedy, report and recover as needed. When needed, agent will contact CRMs to handle these issues, involving other agents potentially. 

Agent mainly facilitates CRMs to coordinate and orchestrate cloudlets. CRMs use a list of agents to delegate platform specific handling of resources and provisioning. A given CRM may deal with a large number of agents. Each agent will represent a cloudlet instance under its management, done on behalf of the CRM master.

Agent makes tenant billing, quota, and security and isolation possible via a variety of plugins. Agent is able to collect data about the applications runtime behavior and status. Some of this data is used for administrative purposes.

## why it is needed 

If we do not have agents, all control and manipulation of a PaaS and its resources have to happen remotely via remote initiated API. While this is not theoretically impossible, in practice it is not quite easy to accomplish. Many APIs lack certain features that are restricted for certain types of activities. For example, there is no remote API to allow iptables manipulation directly.  There are many such corner case issues that hinder the practical deployment of MEX stack without agents.  Agents also provide the needed aggregation point for application endpoints which are running inside k8s, not directly on the Openstack.   Load-balancing ingress reverse proxy feature need to be available on the platform.  Agent fills that role. Without this, it is not always practical to achieve connectivity from mobile clients talking `directly` with app servers running in a k8s pod.

Agent is a critical architectural element in CRM design. The features listed above are only possible when agent is placed properly with sufficient credentials and access level on the platform. 


## how it will get installed

Agent has to run as a standalone daemon.  A static 64bit binary will be installed on the host. It can be containerized and run inside docker but that is insufficient. Agents need full access to the host. 

Because agent has to manage some part of the platform host, it is necessary to have root permission.


## what system priviledge needed

Agent needs to be installed and run as a root capable daemon. 
