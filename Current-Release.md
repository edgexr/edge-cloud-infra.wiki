The current release is version [3.0-HF5](https://github.com/mobiledgex/edge-cloud-monorepo/releases/tag/2021-08-14-21). Releases are done via the mobiledgex/edge-cloud-monorepo. R3.0-HF has tag `2021-08-14-21` in the edge-cloud-monorepo, and tag `v3.0.16.10` on the edge-cloud-ui repo.

The [VM base image](https://github.com/mobiledgex/edge-cloud-monorepo/releases/download/2021-08-14-21/mobiledgex-v4.10.0.qcow2), which is used for VM-based platforms (Openstack, VMWare VCD, etc) is part of the R3.0-HF5 release assets.

The [edge-cloud container image](https://github.com/mobiledgex/edge-cloud-monorepo/pkgs/container/edge-cloud) is used by the ansible scripts to deploy our services (MC, Controller, CRM, DME, AutoProv, cluster-svc, etc).

The [console-prod image](https://github.com/mobiledgex/edge-cloud-ui/pkgs/container/console-prod) is used by the ansible scripts to deploy the web UI.

Container images are hosted in Github's container repository which supports docker cli.