In this section we're going to use the Dockerfile from MRC-CLIMB/containers to build a Docker image for [multiqc](https://github.com/ewels/MultiQC). We'll then build a spython Singularity container and use this to translate the Dockerfile to a Singularity recipe. Finally we will build a Singularity image from the Singularity recipe.

## Building a Docker Image
First let's grab the Dockerfile
```
$ wget -O Dockerfile.multiqc https://raw.githubusercontent.com/MRC-CLIMB/containers/main/multiqc/Dockerfile.multiqc-1.14
```
To build the Docker image from the multiqc Dockerfile
```
$ docker build -t multiqc -f Dockerfile.multiqc .
```
this will build an image called multiqc:latest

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
Let's now use the spython container to translate the multiqc Dockerfile to a Singularity recipe
```
$ singularity exec spython.sif spython recipe Dockerfile.multiqc Singularity.multiqc
```

## Building a Singularity Image
Finally let's build a Singularity image for multiqc
```
$ sudo singularity build multiqc.sif Singularity.multiqc
```