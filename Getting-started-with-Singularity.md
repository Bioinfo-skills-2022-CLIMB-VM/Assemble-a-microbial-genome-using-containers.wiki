In this section we're going to go through some of the basics of interacting with Singularity containers. As there are two of you working on the same VM, first I suggest you make your own directory to work in `mkdir myDirectoryName`

## Pulling images with Singularity
Singularity can pull images from many registries, first let's look at pulling an image from the sylabs container registry
```
$ singularity pull library://sylabsed/examples/lolcow
```
If you run `ls`, you will see that the image `lolcow_latest.sif` has been downloaded. Singularity images take the form of a .sif file.

Singularity can pull images from Docker Hub. Let's see what happens when we pull the debian image from Docker Hub.
```
$ singularity pull docker://debian
```
If you run `ls`, you will see that Singularity converts the debian Docker image into a .sif Singularity image file.

We can also pull images by their tag. Try running
```
$ singularity pull docker://debian:bullseye
```

## Running Singularity containers
Let's try running the lolcow Singularity container. The command `singularity run` invokes the runscript of a container (provided it exists), try
```
$ singularity run lolcow_latest.sif
```
you will see something like the following (quotes will vary!)
```
 ________________
< Chess tonight. >
 ----------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

To run a custom command in a Singularity container, we have to use the command `singularity exec`. Try the following
```
$ singularity exec lolcow_latest.sif cowsay moo
```

## Singularity Shell
You can start a shell in your container, using the `singularity shell` command, like so
```
$ singularity shell lolcow_latest.sif
```
Try running
```
$ ls
```
and you will immediately notice a difference from Docker. This time we can see the files in the current working directory that we launched the container shell from. Try running 
```
$ cat /etc/os-release
``` 
like Docker this will show the OS of the container.

You can also create new files that will now persist on your local filesystem. Try
```
$ touch myfile.txt
```
To exit the container run
```
$ exit
```
If you now run `ls`, you will see that the file `myfile.txt` has persisted.

So what's happening here? Singularity binds some of the directories from the host machine to the container, including the $HOME directory. This is why `myfile.txt` exists even after you have exited the container. For more information on how Singularity binds directories from the host system, take a look at [[2]](https://epcced.github.io/2021-07-29_Singularity_Online/aio/index.html)

## References
[1] https://docs.sylabs.io/guides/latest/user-guide/quick_start.html <br/>
[2] https://epcced.github.io/2021-07-29_Singularity_Online/aio/index.html
