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
NAME                                  DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
ubuntu                                Ubuntu is a Debian-based Linux operating sys…   16559     [OK]       
debian                                Debian is a Linux distribution that's compos…   4829      [OK]       
```

We want to pull the official debian image. Let's pull the `latest` debian image
```
$ docker pull debian
``` 
At the time of writing, the `latest` tag pulls an image for debian bookworm. Equivalent commands to the above would be `docker pull debian:latest` or `docker pull debian:bookworm`. Note that there are two of you sharing a VM, so the first person who pulls the image will see it download and the second person will see a message confirming the image has already been downloaded and is up to date.

Let's also try pulling an older version of debian
```
$ docker pull debian:bullseye
```
To see a list of downloaded images on your machine, run the following
```
$ docker images
```
You should see the `debian:latest` and `debian:bullseye` image listed
```
REPOSITORY    TAG        IMAGE ID       CREATED        SIZE
debian        bullseye   7dc90053c747   6 days ago     124MB
debian        latest     fd7391105260   6 days ago     117MB
```

## Running Docker containers
Using the `latest` debian image, we're going to take a look at how to use `docker run` to run containers. To start, try the following
```
$ docker run debian echo "hello from docker"
```
You should now see `hello from docker` printed to the console! So what happened is Docker spun up a debian container, ran the command `echo "hello from docker"` and exited. 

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
But for any new files to persist once the container is removed, you will have to use volumes (more on this later).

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
$ docker ps -a
```
it will output a list of all the containers we just ran
```
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS                          PORTS     NAMES
d2d51cdd83d1   debian    "bash"                   About a minute ago   Exited (0) 29 seconds ago                 amazing_leakey
8c14fe0dfbcf   debian    "echo 'hello from do…"   About a minute ago   Exited (0) About a minute ago             agitated_napier
```
Notice the `STATUS` column shows that these containers have been exited. These abandoned containers will use up disk space, so we want to delete containers when we are done with them.

## Removing Containers and Images
The `docker rm` command is used to remove containers. We can remove a specific container by specifying its container ID or name, e.g. `docker rm agitated_napier`. Or to remove all stopped containers we can run
```
$ docker container prune
```
An older equivalent command to this that you may come across is `docker rm $(docker ps -aq)`

Similarly, you can remove an image. Let's remove the `debian:bullseye` image
```
$ docker rmi debian:bullseye
```

You can also tell Docker to remove the container after it's finished running using the `--rm` flag. Try
```
$ docker run --rm debian echo "hello from docker"
```
and run
```
$ docker ps -a
```
You will see that Docker ran the container, then deleted it.
