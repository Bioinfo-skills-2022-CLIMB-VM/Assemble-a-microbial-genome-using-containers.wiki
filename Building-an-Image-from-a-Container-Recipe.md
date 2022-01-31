In this section we're going to use the Dockerfile in the top level of this repository to build a Docker image for trim_galore. We'll then build a spython Singularity container and use this to translate the Dockerfile to a Singularity recipe. Finally we will build a Singularity image from the Singularity recipe.

## Building a Docker Image
First let's grab the Dockerfile
```
$ wget -O Dockerfile.trim_galore https://raw.githubusercontent.com/Bioinfo-skills-2022-CLIMB-VM/Assemble-a-microbial-genome-using-containers/main/Dockerfile.trim_galore
```
To build the Docker image from the trim_galore Dockerfile
```
$ docker build -t trim_galore -f Dockerfile.trim_galore .
```
this will build an image called trim_galore:latest

## Building a spython Singularity Image
Next let's build a spython image using Singularity. First grab the Singularity recipe from the spython GitHub repository
```
$ wget -O Singularity.spython https://raw.githubusercontent.com/singularityhub/singularity-cli/master/Singularity
```
Then we can use `singularity build` to build the image
```
$ sudo singularity build spython.sif Singularity.spython
```
Notice the use of sudo!

## Using spython to translate a Dockerfile to a Singularity Recipe
Let's now use the spython container to translate the trim_galore Dockerfile to a Singularity recipe
```
$ singularity exec spython.sif spython recipe Dockerfile.trim_galore Singularity.trim_galore
```

## Building a Singularity Image
Finally let's build a Singularity image for trim_galore 
```
$ sudo singularity build trim_galore.sif Singularity.trim_galore
```