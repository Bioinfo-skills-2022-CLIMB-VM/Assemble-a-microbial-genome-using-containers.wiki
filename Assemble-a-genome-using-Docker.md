In this section we'll use a Docker container for the bacterial assembler [Shovill](https://github.com/tseemann/shovill) to assemble a genome.

## Pulling the Shovill Image
First pull the latest image for Shovill, from the [quay.io](https://quay.io) registry
```
$ docker pull quay.io/staphb/shovill:latest 
```
Also, let's grab some reads to assemble from the [ENA](https://www.ebi.ac.uk/ena/browser/home)
```
$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR997/005/SRR9971345/SRR9971345_1.fastq.gz
$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR997/005/SRR9971345/SRR9971345_2.fastq.gz
```

## Running the Shovill Container
Next try running a few commands with the Shovill container. First let's check that Shovill has been installed correctly in the container
```
$ docker run -it quay.io/staphb/shovill shovill --check
```
You'll see a list confirming that all of Shovill's dependencies have been installed correctly. Next let's run `shovill --help` to see how to run the software
```
$ docker run -it quay.io/staphb/shovill shovill --help
```
Next we're going to use Shovill to assemble our reads, to do this we're going to mount a volume so Docker has access to reads and so we can save the output from Shovill to our host machine. To do this, navigate to the directory containing your reads and run the following
```
$ docker run -it -v $PWD:/data quay.io/staphb/shovill shovill --kmers 31,51,71 --outdir data --R1 SRR9971345_1.fastq.gz --R2 SRR9971345_2.fastq.gz
```
So with this command we are mounting the directory `$PWD` (our current directory) to the directory `/data` within our container. To ensure the output results from Shovill are saved to our host machine, we then specify the output directory for Shovill to be `data`. This will ensure when the container exits, the output results will persist at `$PWD/data`.