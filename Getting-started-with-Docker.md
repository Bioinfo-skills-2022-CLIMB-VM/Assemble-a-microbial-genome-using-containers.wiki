# Getting started with Docker

In this section we're going to go through some of the basics of interacting with Docker containers.

## Pulling Docker images from Docker Hub
The command `docker pull` is used to pull images from Docker Hub. `docker pull` commands take the form `docker pull repository:tag`, where you specify the repository name and the tag. Tags can be used to pull different versions of images. If you do not specify a tag, i.e. 
`docker pull repository`, then docker will pull the `latest` image.

The first image we're going to pull is a debian image. Let's use `docker search` to find the debian image
```
$ docker search debian
```
You should see a list of available debian images outputted, with the following top 2 entries
```
NAME                                               DESCRIPTION                                     STARS               OFFICIAL            AUTOMATED
ubuntu                                             Ubuntu is a Debian-based Linux operating sys…   13592               [OK]                
debian                                             Debian is a Linux distribution that's compos…   4156                [OK]                
```
We want to pull the official debian image. Let's pull the `latest` debian image
```
$ docker pull debian
``` 
At the time of writing, the `latest` tag pulls an image for debian bullseye. Equivalent commands to the above would be `docker pull debian:latest` or `docker pull debian:bullseye`.

Let's also try pulling an older version of debian
```
$ docker pull debian:buster
```
To see a list of downloaded images on your machine, you can run the following
```
$ docker images
```
You should see the debian:latest and debian:buster image listed
```
REPOSITORY                          TAG                 IMAGE ID            CREATED             SIZE
debian                              buster              f66b71803fa0        39 hours ago        114MB
debian                              latest              04fbdaf87a6a        39 hours ago        124MB
```

## Running Docker containers
Using the `latest` debian image, we're going to take a look at how to use `docker run` to run containers. To start, try the following
```
$ docker run debian
```
And nothing happens! This is because no run command has been supplied to container. Some containers will set an ENTRYPOINT or CMD, that will supply a default command to run when `docker run` is invoked, but the debian container has no such command set. So in this case Docker spun up a debian container, ran an empty command and exited. Next let's try supplying `docker run` with a command to run
```
docker run debian echo "hello from debian"
```
So you should now see `hello from debian` printed to the console!