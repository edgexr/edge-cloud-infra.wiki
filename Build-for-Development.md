This is a getting started guide for building locally for development and local test. See building for deployment for creating docker images of the services for deployment. This guide is for Macos but the process for Ubuntu is similar.

## Install Tools
* Install go:
  * Switch to golang 1.15.2 (switch to 1.17.6 on 2/2/2022 is postponed).
* Install Docker:
  * https://hub.docker.com/editions/community/docker-ce-desktop-mac
* Install brew (mac osx tool to install other tools) (reference: https://brew.sh/):
  * /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
* Install protoc. Protoc is used to generate code for etcd, grpc, and our own project
  * Reference: https://developers.google.com/protocol-buffers/
  * brew install protobuf
* Install etcd. One of the unit tests assumes etcd is installed locally.
  * brew install etcd
* Install redis, e2e-tests assumes redis server is installed locally (last tested with version 6.2.4)
  * brew install redis
* Install InfluxDB (version: 1.7.6) for metrics.
  * brew install influxdb
  * Make sure installed version is 1.7.6. If it is not, then uninstall it and install it from this tar pkg:
    https://dl.influxdata.com/influxdb/releases/influxdb-1.7.6_darwin_amd64.tar.gz
    * brew uninstall influxdb
    * Download above tar ball & Untar it
    * Copy influxd binary to /usr/local/bin/
* Install PostgresSQL for User database:
  * brew install postgres
  * brew upgrade postgres (fixes issues with initdb on version 10.5 not working)
* Install Hashicorp Vault for secrets management(NOTE: make sure the version is >= v1.1.0) 
  * brew install vault
  * brew install jq (command line Json processor needed by edge-cloud/vault/setup.sh)
* For local kubernetes DIND testing (deprecated, we've since moved to KIND):
  * brew install wget
  * brew install md5sha1sum
  * brew install helm@2
  * brew install helm
    (for now) mv /usr/local/bin/helm /usr/local/bin/helm3
    (for now) ln -s /usr/local/opt/helm@2/bin/helm /usr/local/bin/helm
    If you hit an error "WARNING: "kuberentes-charts.storage.googleapis.com" is deprecated", then you have an old ~/.helm config. Move it away, and run "helm init --client-only"
* For local Chef testing:
  * Install chef workstation from https://downloads.chef.io/chef-workstation
    * Chef Workstation installs to /opt/chef-workstation/ on macOS / Linux and C:\opscode\chef-workstation\ on Windows
    * Make sure above path is accessible by non-root user, otherwise you'll see failures like:
      * Bundler::SudoNotPermittedError
  * After chef is installed, Install ruby and chef-zero using
      * ensure ~/.chefdk/gem/ruby/2.7.0/bin is in your PATH:
        * export PATH=$PATH:$HOME/.chefdk/gem/ruby/2.6.0/bin
      * chef gem install chef-zero

In case you have any issues with an existing brew package, it's probably a good idea to reinstall it rather than uninstalling it and installing it again as it will reinstall the existing version.

For example: "brew reinstall postgres"

## Set up source dir and GOPATH
Go only has one workspace, and it is typically at ~/go/src.

```
mkdir -p ~/go/src/github.com/mobiledgex/
```

If needed, add the following to ~/.bash_profile (create it if it doesn't exist) for bash shell users. If you're using zsh, add it to ~/.zshrc instead. If you're using a different shell, you'll have to figure out which shell config file to add it to. You can check which shell you're using by echo $SHELL.

```
export GOROOT=/usr/local/go
export GOPATH=~/go
export PATH=$PATH:$GOROOT/bin
export PATH=$PATH:$GOPATH/bin
export GO111MODULE=on
```
Open up a new terminal window for the exports to take effect. Check the value of your PATH variable in new terminal window by typing 'echo $PATH'. Both /usr/local/go/bin and ~/go/bin should be in your $PATH variable. 

Install go-swagger for MC API docs generation:
```
go get -u github.com/go-swagger/go-swagger/cmd/swagger
```

### Github setup, if not done already
Create a ~/.gitconfig file:

```
[user]
    name = FirstName LastName
    email = firstname.lastname@mobiledgex.com
[core]
    editor = nano
```

### Check out Code
The following retrieves the source code and updates the vendor dependencies.

Note that for our forked version of grpc-gateway, we clone it under it's original unforked path. This allows all the absolute import paths in the code to remain valid.
```
mkdir -p ~/go/src/github.com/grpc-ecosystem
cd ~/go/src/github.com/grpc-ecosystem
git clone https://github.com/mobiledgex/grpc-gateway.git
cd ~/go/src/github.com/mobiledgex/
git clone https://github.com/mobiledgex/edge-proto.git
git clone https://github.com/mobiledgex/edge-cloud.git
git clone https://github.com/mobiledgex/edge-cloud-infra.git
cd edge-cloud
GO111MODULE=on go mod download
make tools
cd ../edge-cloud-infra
```
Building the code (from edge-cloud-infra dir):
```
make
```
Running unit tests (from edge-cloud dir or edge-cloud-infra dir):
```
make unit-test
```
Running e2e tests (from edge-cloud dir or edge-cloud-infra dir - not that infra will run edge-cloud's e2e tests as well)
```
make test (or make test-debug to stop on error)
```