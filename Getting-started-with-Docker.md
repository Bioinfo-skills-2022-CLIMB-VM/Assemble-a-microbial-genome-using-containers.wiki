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
To see a list of downloaded images on your machine, run the following
```
$ docker images
```
You should see the `debian:latest` and `debian:buster` image listed
```
REPOSITORY                          TAG                 IMAGE ID            CREATED             SIZE
debian                              buster              f66b71803fa0        39 hours ago        114MB
debian                              latest              04fbdaf87a6a        39 hours ago        124MB
```

## Running Docker containers
Using the `latest` debian image, we're going to take a look at how to use `docker run` to run containers. To start, try the following
```
$ docker run debian echo "hello from debian"
```
You should now see `hello from debian` printed to the console! So what happened is Docker spun up a debian container, ran the command `echo "hello from debian"` and exited. 

By using the `-it` flag, we are attached to an interactive tty within the container and can run more commands
```
$ docker run -it debian bash
```
Try running
```
$ ls
```
and you will see the filesystem of the container listed. You can interact with the filesystem of the container as you normally would on the command line. Try running 
```
$ cat /etc/os-release
``` 
to check the OS of the container.

You can also create new files within the container
```
$ touch myfile.txt
```
But for any new files to persist once the container is removed, you will have to use volumes (more on this later) or the `docker cp` command

To exit the container run
```
$ exit
```
To find more out about the `docker run` command run
```
$ docker run --help
```

## Docker process status
The `docker ps` command will show you all the containers that are currently running. Try running
```
$ docker ps
```
Since no containers are running you should see a blank line
```
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```
If we include the `-a` flag, this will show us all the containers we just ran. Run
```
$ docker ps -a
```
and that will output a list of all the containers we just ran
```
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS                          PORTS               NAMES
0bbcb390f713        debian              "bash"                   58 seconds ago       Exited (0) 12 seconds ago                           goofy_galois
2f34c2adc5a2        debian              "echo 'hello from de…"   About a minute ago   Exited (0) About a minute ago                       hardcore_rubin
```
Notice the `STATUS` column shows that these containers have been exited. These abanded containers will use up disk space, so we want to delete containers when we are done with them.

## Removing Containers and Images
The `docker rm` command is used to remove containers. We can remove a specific container by specifying its container ID or name, e.g. `docker rm hardcore_rubin`. Or to remove all containers we can run
```
$ docker container prune
```
An older equivalnet command to this that you may come across is `docker rm $(docker ps -aq)`. These commands will only remove stopped containers. The command `docker start/stop $container-id` is used to start/stop a container and the command `docker exec` can be used to run commands in a running container.

Similarly, you can remove an image. Let's remove the `debian:buster` image
```
$ docker rmi debian:buster
```