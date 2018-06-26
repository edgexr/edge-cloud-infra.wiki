# CRM 

CRM is Cloud Resource Manager. It deals with platform issues and helps out with other components: Controller, DME.
The following are initial attempts to answer some outstanding questions as of June, 2018.  This page will evolve over time.

## CRM front and back

The front CRM server interacts with Controller and others.

The CRM agent, in the back, run inside each cloudlet and communicates with CRM servers, underlying Cloudlet platform, clusters of kubernetes, external services such as Cloudflare and route-53.

## Machine level vs PaaS level resource info

Often the Operator/provider of the platform such as Openstack cloudlet will not give us access to the baremetal or host level.

We will deal with this reality to minimize dependencies on the providers.  As long as we can get the sufficient level of resource and control on the platform, our software should function well.


## CRM provides resource information to Controller

The content of the resource information being provided to Controller is not finalized due to on-going negotiations with the provider (TDG).

At high level, the kinds of information that may be available will be Openstack (and equivalent) platform level information.  Not machine-level information from the hosting nodes.

We are targeting `horizon` level equivalent information: vCPU, mem, volume, network information for the platform.  These can be gleaned from various endpoints.  Most of them require `admin` permission on the platform.  TDG for example may not grant us this.   We only are granted project level admin, not the whole platform.   We are in discussion with them and Cisco who is acting as TDG integrator for the first Cloudlet in Bonn.

Ceilometer is an escape option for getting basic telemetry like cpu, etc.  But it is deprecated and insufficient. Nevertheless, it is an option we can use to get the basic info.  I am suggesting to TDG that we can be unblocked if that can be provided.

In the worst case, we should have some info regarding:

* vCPUs, cores, load, allocations, types, ...
* memory, types, total, available, high water, ...
* storage, avail GB, usage, types, ...
* network, type, metadata, load, security profiles, routing, address allocation, ...

at the platform level.



## Flavors for clusters

CRM creates a set of VM instances on the platform, for now Openstack.  On top of these VMs, we create Kubernetes cluster, as a kind of portability layer for our PaaS.  This layer will work consistently on various underlying PaaS such as AWS, Azure, GCP as well as Openstack, for example.

For each tenant we provide different `flavors` of clusters they can create.  This is similar to flavors available by Openstack, AWS, GCP, etc.  Instead of `m1.large` for example, we can provide flavors like `x1.large`, `x1.small`, etc.   Each `x1` flavor being description of the kubernetes cluster. Not VM instances.  For example, `x1.small` may be three VM instance nodes that form a three node kubernetes cluster, with one master node and two worker nodes.    

The flavor contains things like:

* How many nodes, node flavors, ...
* Network requirements

The flavor may contain optional declarations such as:

* Locality: geo location, telco assisted fine grained location info
* Policies: redundancy, SLA, latency, priority, ACLs

## Controller and Flavors

Controller can create flavor profiles and tell CRM about them.  For example, Controller can specify, in YAML, what `x1.small` consists of.   That can be sent to CRM along with other flavors that are predefined or custom created.  Controller keeps track of which flavors are available to each CRM.  Or Controller can ask each CRM dynamically to get that information.

This is equivalent to `openstack flavor` API.  Admin users can create flavors and use them.  Similarly, Controller can create the MEX cluster flavor profiles and assign them to CRM.

Controller is aware of Platform level info, i.e. Openstack ceilometer type info, as well as the list of flavors that are specific to each CRM(s).  Controller may deal with individual CRM instance or a group of them of a `type` as needed for scale.

Controller decides which CRM to host a tenant based on the platform info and flavors available on CRMs.  Then creates a CRM tenant cluster instance by requesting the work to be done by CRM chosen based on the resource requirements of the tenant, including the locality and SLA.

## Tenants per cluster

Initially we will create a Kubernetes cluster per tenant at the request of Controller.  Each cluster will be hosted on its own private `virtual` network for isolation.  The nodes of the cluster will be VM instances. A given tenant is totally isolated from another, on top of Openstack.

Controller can then issue requests to CRM to create `apps` within the Kubernetes cluster for the tenant.

A tenant cluster may host one or more such `apps` depending on various factors.  A tenant may, for example, choose to share the same cluster for multiple apps.  There are provisions within Kubernetes to allow such sharing to be done in a reasonable way with respect to the resources being shared.   For example, if a tenant has one `app` that is accessing a distributed database with multiple instances of data nodes, it is possible to tell Kubernetes to place data nodes on different VM (or machine if bare metal) instances with separate storage volumes, via `affinity` and `anti-affinity` and `tolerance` rules.   These rules can be part of the `policy` within the cluster flavor profile.

## Apps per tenant

Controller issues / forwards requests to create apps for the tenant to CRM.  CRM will expect different `types` of such requests.

App deployment types:

* Plain processes: statically linked binaries that can be run on the cluster, wrapped by a generic container. No containerizing required, but limited due to generic nature of such cookie-cutter containerization.
* Kubernetes simple:  A dockerized application with generic features, nothing special. Each app is pre-containerized.
* Kubernetes deployment:  A deployment/service YAML templates used. Fully Kubernetes feature capable.
* Openstack simple:  A simple VM image based application, generic. Each `app` is pre-imaged into a QCOW2.
* Openstack deployment: A template (HEAT or TOSCA) based deployment of custom application deployment.



## Networking within a Cloudlet

Different PaaS (Openstack, AWS, etc.) require different remedies for consistent networking architecture that can be used via Kubernetes layer.  We will deal with one platform at a time, in a way that does not restrict our use cases in the future.  And also in a way that deals with the realistic restrictions imposed on us by the operators and platform providers.  For example, TDG has flat external network with DHCP enabled. They actually don't even use floating IPs.  We expect oddities from each Operator. We need to be flexible here.

##  Private network per tenant

A flat private network is created per tenant VM instances.  A router instance is created which will route between this private network and the external `provider` network.   The router will implement SNAT, firewall, and other features needed for secure operation.

This is done when Controller requests to CRM to create a cluster for a given tenant.

Many such private per tenant network may exist per Cloudlet. 

## DNS

### Kubernetes DNS

Within kubernetes cluster.local kubernetes-DNS service built into the cluster functions as a kind of Dynamic DNS (DDNS) for the ephemeral pods as they go in out of service.  Within cluster it is possible to address services via the cluster.local domain name.

Cluster.local domain are subdivided into `namespaces`.  

A given tenant per cluster may have one or more `namespaces`.   Each `app` will be placed into own namespace.

The Kubernetes-DNS and internal Pod addresses and Cluster IP are all not accessible from outside private LAN.  On top of the Openstack private network, in which kubernetes cluster lives, there are additional virtual networks created by Kubernetes.  Kubernetes pods, as defined by deployments and services, are placed within virtual networks of their own, sometimes multi-layered, depending on the deployment options.  Kube-DNS solves addressing issues within cluster only.

### VM names

When cluster flavor for the tenant is issued to create a new kubernetes cluster, each of the KVM instances will be named based on tenant name, instance name, and domain base.

For example, a tenant called `ABC` which is granted a `x1.small` cluster creation will require creation of KVM instances:

* instance-1.ABC.medge.gq
* instance-2.ABC.medge.gq
* instance-3.ABC.medge.gq

Where `medge.gq` is the base domain name being used for the given Cloudlet(s), managed by us.  `ABC` is tenant name given.  `instance` is a prefix that can be specified by the tenant. 

Each of these KVM instances will live in a private network.  

### DNS names managed by us

We use public providers such as Route-53 or Cloudflare.   The `medge.gq` is an example test domain currently acquired via freenom, and registered via Cloudflare.  It is a test domain being used for development on Packet.net Openstack and TDG openstack cloudlets.

Modern DNS providers allow API drive programing of records per domain.  Cloudflare API is used to update the A,AAAA, SRV, TXT records on the fly.   A neutral library can be shimmed to allow different backend DNS providers.
 

###  Kubernetes master node

One or more KVM nodes may run kubernetes master roles.  For example `instance-1.ABC.medge.gq` may be tagged to be `k8smaster`.   When KVM instance is booted off a custom QCOW image called `mobiledgex-16.04` which is available in the `glance`, prepared previously in advance, the Linux boot up systemd level action triggers kubernetes master installation.   The `instance-2` and `instance-3` are tagged to be `k8snodes` not masters.  They join the master. All of this happens programmatically and automatically via API.

The master node `instance-1.ABC.medge.gq` gets pointed by a MEX CRM agent to allow access to apps running in the cluster from the Internet.  These KVM instance names are not directly exposed externally.

###  Kubernetes services

When an `app` is deployed into Kubernetes cluster, and exposed via `service`, the service `endpoint` will be registered to the kubernetes control plane.  This is watched by  CRM agent.

Such `app` service endpoint is exposed as `LoadBalancer` type in the kubernetes service lingo.  It is however not assigned `External IP` dynamically by the load balancer.   In GCP, Azure, AWS, and other public cloud, the `External IP` will be assigned to the service tagged typed `LoadBalancer`.   But this will not work on bare-metal Openstack private cloudlet since there is no load balancer of that kind yet.

This is handled in a custom fashion via CRM agent to allow service exposure properly.

### Service name exposure

Given global DDNS capability, we can expose tenant services names via DNS on demand. Any ephemeral or switching nature of the IPs and nodes behind the scene is handled out of the way.

For example, `app1.tenant1.medge.gq` can be resolvable from Internet once the `app1` is deployed within Cloudlet.
The resolution happens transparently and the records are realtime updated.  In the case of Cloudflare, the updates are almost instantaneous, and available via their Anycast global network.   Route-53 and others are equally realtime but a bit slower.

The programming of the DNS servers is mostly done by CRM agents as services status change. 

### Ingress, routing, load balancing, etc.

CRM agent implements custom routing, ingress and load balancing for the clusters to enable external access to the apps.

### TLS termination

Certificates management and TLS termination happen at CRM agent. CRM agent dynamically requires and renews certficates for the app endpoints as needed. This is done using `Lets-encrypt` API and dynamic DNS.


## Agent and Cluster flavors

There can be multiple flavors, as defined by Controller.  Initially the base type flavor `x1.small` may be a simple three KVM instances with kubernetes cluster in them. This cluster will interface with the Cloudlet default CRM Agent which is shared among all cluster flavors that share the CRM agent.

Another flavor may be called `x1.small-private` which is similar to the `x1.small` except that it will have its own CRM agent.  Each CRM Agent has its own Internet exposed IP address. A Given cloudlet may have one or more such CRM Agents.

Yet another cluster flavor may be for the cases where there is no kubernetes cluster at all. In this flavor, raw KVM instances run. Each KVM instance is capable of running binaries.  Each KVM instance may be based on a tenant specificied image. Each KVM instance may or may not be directly exposed to the Internet, depending on the tenant specification.  This is raw model where everything is manually provisioned and managed. Scaling replicas or HA have to be done manually.

Additional flavors may exist. Flavors can be dynamically created.  Each type of flavor may need some additional plugin support code.
