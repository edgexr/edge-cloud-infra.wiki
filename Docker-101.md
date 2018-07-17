# Basic Docker info

## How to build a docker image?

https://github.com/mobiledgex/edge-cloud/tree/master/docker

For example, 

```
docker build -t mobiledgex/edge-cloud -f docker/Dockerfile.edge-cloud .

```

The `docker build` takes the name you specify as docker image name, in the above case `mobiledgex/edge-cloud` .  You specify the `Dockerfile` to use. This file describes what should go into the docker image.  The last `.` means to run `docker build` in the current directory.   Usually, you want to run it where the source tree is. 

The content of the `Dockerfile` looks like this:

```
#
# docker build -t mobiledgex/edge-cloud -f Dockerfile.edge-cloud .
# docker run -it --rm mobiledgex/edge-cloud 
#   entry point here is bash. Inside docker ls /go/bin, you will
#   see protoc-gen-gomex
# This is just a starting point. It let's you compile Go code here.
# Once service is coded, entry point will point to service.
# Also, please see Dockderfile.protoc. That one will let you 
# create the protocol buffer stubs from proto files.
# All the tools will be inside the docker.
#

FROM mobiledgex/build AS build

WORKDIR /go/src/github.com/mobiledgex/edge-cloud/
ENV GOPATH=/go
ENV PATH="/go/bin:${PATH}"
COPY . .
RUN go get github.com/grpc-ecosystem/grpc-gateway; exit 0
RUN make tools
RUN make clean
ENV CGO_ENABLED=0
RUN make

FROM alpine:latest

COPY --from=build /go/bin/controller /usr/local/bin
COPY --from=build /go/bin/crmctl /usr/local/bin
COPY --from=build /go/bin/crmserver /usr/local/bin
COPY --from=build /go/bin/dme-server /usr/local/bin
COPY --from=build /go/bin/edgectl /usr/local/bin

ADD docker/edge-cloud-entrypoint.sh /usr/local/bin
RUN chmod +x /usr/local/bin/edge-cloud-entrypoint.sh

ENTRYPOINT [ "edge-cloud-entrypoint.sh" ]
CMD []
```

Note that the example above, `Dockerfile.edge-cloud` depends on another docker image called `mobiledgex/build'.   That image should exist in your docker image repo.  So if this is the first time you follow this tutorial, please build `mobiledgex/build' first if you are using your own docker image repo (dockerhub, quay.io, or something else).

If you are using `registry.mobilegex.net:5000` docker image repo, which is our own, then the `mobiledgex/build` image should already be there.

Please note that building `mobiledgex/build' take a while because it has to set up so many things.  But you don't build that image often. Only when build toolchains like go compiler or grpc protoc compiler, etc. have to change or upgraded.  You do this once in a while and keep using the same image.    

Other images like `mobiledgex/edge-cloud` depend on the `mobilegex/build` image to actually build binaries.  The resulting binaries go into `mobiledgex/edge-cloud` which produces significantly smaller images with all the statically linked binaries in the `edge-cloud` repo, and ready to deploy.


## Image is built now what?

Once the image is built it exists in your local docker installation on your laptop or computer.

You can do:

```
docker image list
```

and see that the images are there.


## How to push to image repo

There are many choices here, including dockerhub. 

To use `registry.mobiledgex.net:5000` you need to login first.  The username and password will be required when you do `docker login`.

Talk to Bob about username and password.

 To push to our own docker image repo at `registry.mobiledgex.net:5000` first tag the image.

```
docker tag mobiledgex/edge-cloud registry.mobiledgex.net:5000/mobiledgex/edge-cloud
```

You can suffix version information to the name of the image as an option.

Once the image is tagged, you can push.

```
docker push registry.mobiledgex.net:5000/mobiledgex/edge-cloud
```

