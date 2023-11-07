In this section we'll use a Singularity container for the bacterial assembler [Shovill](https://github.com/tseemann/shovill) to assemble a genome.

## Pulling the Shovill Image
First pull the latest image for Shovill, from the [quay.io](https://quay.io) registry
```
$ singularity pull docker://quay.io/staphb/shovill:latest 
```
If you haven't done so already, grab some reads to assemble from the [ENA](https://www.ebi.ac.uk/ena/browser/home)
```
$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR997/005/SRR9971345/SRR9971345_1.fastq.gz
$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR997/005/SRR9971345/SRR9971345_2.fastq.gz
```

## Running the Shovill Container
Next try running a few commands with the Shovill container. First let's check that Shovill has been installed correctly in the container
```
$ singularity exec shovill_latest.sif shovill --check
```
You'll see a list confirming that all of Shovill's dependencies have been installed correctly. Next let's run `shovill --help` to see how to run the software
```
$ singularity exec shovill_latest.sif shovill --help
```
Next we're going to use Shovill to assemble our reads, as Singularity binds the $HOME directory for us, assuming shovill_latest.sif and your reads are in the same directory we just need to run
```
$ singularity exec shovill_latest.sif shovill --kmers 77 --outdir shovill-out2 --R1 SRR9971345_1.fastq.gz --R2 SRR9971345_2.fastq.gz
```
when the container finishes running we can find the output of Shovill in the directory `shovill-out2` on our host machine.
