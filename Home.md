The Edge Cloud platform is a distributed global platform for managing edge infrastructure and application deployments.

## Development

Resources for making changes to the Edge Cloud platform code.

* [Build for Development](https://github.com/mobiledgex/edge-cloud-infra/wiki/Build-for-Development)
* [Repository Overview](https://github.com/mobiledgex/edge-cloud-infra/wiki/Repository-Overview)
* [Architecture Overview](https://github.com/mobiledgex/edge-cloud-infra/wiki/Architecture-Overview)
* [Cloudlet Architecture](https://github.com/mobiledgex/edge-cloud-infra/wiki/Cloudlet-Architecture)

## Deployment

Resources for deploying the Edge Cloud platform. The Edge Cloud platform consists of a set of global services which need some manual setup, and a set of ansible scripts that automate setup and deployment of the rest of the global and regional services.

The deployment scripts are parameterized to deploy to different environments, typically a main or production environment, a QA (testing) environment, and others like staging, dev, and upgrade. You may see references to these different environments in the documentation.

* [DNS Account Requirements](https://github.com/mobiledgex/edge-cloud-infra/wiki/DNS-Account-Requirements)
* Setup Vault
* [Setup Chef Server](https://github.com/mobiledgex/edge-cloud-infra/wiki/Setup-Chef-Server)
* Setup Other Services
* [Current Release](https://github.com/mobiledgex/edge-cloud-infra/wiki/Current-Release)
* [Build Base VM image](https://github.com/mobiledgex/edge-cloud-infra/blob/master/openstack-tenant/packer/README.md) (can be skipped if using current release VM image)
* Build Edge Cloud services container images (can be skipped if using current release container images)
* Run Ansible To Deploy Services

