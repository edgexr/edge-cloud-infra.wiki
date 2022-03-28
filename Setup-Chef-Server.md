## Setup Chef Server
Following are steps required to setup Chef server on Ubuntu (any latest version) and configure the Chef to work with MobiledgeX services

### Download & install Chef server package
```
wget https://packages.chef.io/files/stable/chef-server/13.2.0/ubuntu/16.04/chef-server-core_13.2.0-1_amd64.deb
dpkg -i chef-server-core_13.2.0-1_amd64.deb
chef-server-ctl reconfigure
```

### Verify if installation is successful
```
curl -D - <http://localhost:8000/_status>
```
### Create Chef admin user
```
chef-server-ctl user-create chefadmin <username> <email-address> <password> --filename ./chefadmin.pem
```

### Create new organization
```
chef-server-ctl org-create mobiledgex "MobiledgeX Inc." --association_user chefadmin --filename mobiledgex-validator.pem
```

### Add user to organization
```
chef-server-ctl org-user-add mobiledgex chefadmin
```

### Setup ACLs
* Remove group `users` (create,update,delete,grant) permissions from all containers
```
knife acl remove group users containers nodes create,update,delete,grant
knife acl remove group users containers clients create,update,delete,grant
knife acl remove group users containers policies create,update,delete,grant
knife acl remove group users containers policy_groups create,update,delete,grant
knife acl remove group users containers cookbooks create,update,delete,grant
knife acl remove group users containers data create,update,delete,grant
knife acl remove group users containers environments create,update,delete,grant
knife acl remove group users containers groups create,update,delete,grant
knife acl remove group users containers roles create,update,delete,grant
knife acl remove group users containers sandboxes create,update,delete,grant
knife acl remove group users containers cookbook_artifacts create,update,delete,grant
```

* Remove group `users` permission from existing objects
```
knife acl bulk remove group users clients '.*' create,update,delete,grant
knife acl bulk remove group users nodes '.*' create,update,delete,grant
knife acl bulk remove group users policy_groups '.*' create,update,delete,grant
knife acl bulk remove group users cookbooks '.*' create,update,delete,grant
```
* For databags, remove read permissions as well, so that non-admin user cannot access it
```
knife acl bulk remove group users data '.*' create,update,delete,grant,read
```
* Allow non-admin users to read,update policies. This is required for cloudlet upgrade
```
knife acl add group users containers policies read,update
knife acl bulk add group users policies '.*' read,update

knife acl add group users containers sandboxes read,update,create
knife acl add group users containers cookbook_artifacts read,update,create
```

### Install Knife CLI
* Because we use Knife CLI to interact with Chef-server, following are steps on how to install it and set it up to talk to Chef-server
* Follow this guide to install Chef-Workstation on your system. Chef-Workstation includes all the binaries we require: https://docs.chef.io/workstation/install_workstation/
* Once above is installed, verify knife is installed and of appropriate version (better to have of version 15 or above):
```
❯ knife -v
Chef Infra Client: 15.10.12
```
* Also verify chef binary is installed:
```
❯ chef -v
Chef Workstation version: 0.18.3
Chef Infra Client version: 15.10.12
Chef InSpec version: 4.18.111
Chef CLI version: 2.0.10
Test Kitchen version: 2.5.0
Cookstyle version: 6.3.4
```
* For Knife to talk to Chef-server it needs config file to be setup up. Create a file in this path `~/.chef/knife.rb` with following contents:
```
current_dir = File.dirname(__FILE__)
home_dir = Dir.home

log_level                 :info
log_location              STDOUT
node_name                 "chefadmin"
client_key                "#{current_dir}/chefadmin.pem"
chef_server_url           "https://chef.mobiledgex.net/organizations/mobiledgex"
cookbook_path             [ "#{home_dir}/go/src/github.com/mobiledgex/edge-cloud-infra/chef/cookbooks/" ]
```
* Make sure `chefadmin.pem` is present in the current working direction (.i.e. at `~/.chef/`). Also, ensure that cookbook path is to `chef/cookbooks` directory under edge-cloud-infra repo
* Once above is setup you should be able to use Knife commands to get info from Chef-server. For example:
```
❯ knife node list
dev-EU-chef-berlin-1-TDG-pf
dev-EU-chef-berlin-2-TDG-pf
```

### Setup data bags required for MobiledgeX services
* We use data bags to store docker registry credentials and maintain mapping between container versions and their respective release tags
```
❯ knife data bag create mexsecrets

❯ cat reg_pass.json
{
  "id": "docker_registry",
  "mex_docker_username": "*******",
  "mex_docker_password": "*******"
}

❯ knife data bag from file mexsecrets reg_pass.json

❯ knife data bag create mex_releases
Created data_bag[mex_releases]

❯ cat release_map.json
{
  "id": "containerversion_release_map",
  "2021-08-06": "R3.0 RC2",
  "2022-02-21": "Yet to be tagged"
}

❯ knife data bag from file mex_releases release_map.json
Updated data_bag_item[mex_releases::containerversion_release_map]
```

### Upload all the cookbooks
* Following will upload all the cookbooks in your repo:
```
knife upload cookbooks
```

* Verify that the cookbook of required version is uploaded to chef-server:
```
knife cookbook show <cookbook-name>
```

### Push all the policygroups from MobiledgeX edge-cloud-infra repository to appropriate setup
* Setup can be `main/qa/stage/upg` etc
```
cd ~/go/src/github.com/mobiledgex/edge-cloud-infra/chef/policyfiles
chef install docker_crm.rb
chef install base.rb
chef install k8s_crm.rb
chef install k8s_worker_crm.rb
chef push <setup> docker_crm.rb
chef push <setup> base.rb
chef push <setup> k8s_crm.rb
chef push <setup> k8s_worker_crm.rb
```