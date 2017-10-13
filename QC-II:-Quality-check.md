### Course: HT17 Analysis-of-next-generation-sequencing-data (SC00024)
<hr>

The first thing to do when you receive data is to check its quality and the composition of the sample. There are different tools for doing so, so let's try a couple

## Quality check

[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program
that generates general statistics from high throughput data (and pipelines). It creates an HTML 
report.

Create a directory called ``Fastq``

Within this directory, create a soft link to the samples you will be analyzing. Soft links are a special type of files that serve as a reference to another file or directory, this will avoid having several copies of the same data, saving space. Just have in mind that some programs do not work with soft links:

```
ln -s file1 link1
```

Create a directory called ``FastQC``

Run FastQC on your samples. (Remember that you can run any tool using ``-h`` to check how to run it):

```
fastqc -h
```
Once you are done, inspect the ``html`` files and fill in this [table](https://docs.google.com/spreadsheets/d/1i8wKOCiH4siMBE48e4gt9E9db4w_BS6OoxZDsObmgMY/edit#gid=572001456).

As you noticed, it is a little tedious to inspect every output file one by one. [MultiQC](http://multiqc.info/) is a tool that summarizes different types of analysis into a single report.

Run ``multiqc -h`` to know how to run the tool. Run it and inspect the output file .

>Q. What type of data was sequenced? What do you think about the overall quality? 

## Library composition

With [FastQ Screen](https://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/) you can check that your libraries  contain the genomes that are supposed to have, along with PhiX, Vectors or other contaminants commonly seen in sequencing experiments. 

To run ``fastq_screen`` we need to determine which aligner will be used as well as which databases (or organisms) we want to use. To do this, copy the ``fastq_screen.conf.example`` from ``/home/teacher3/doctos`` and have a look.

For this exercise we will be using ``bowtie2`` as aligner and Human, Mouse, PhiX and Leishmania as genomes to scan our samples.

The Human and Mouse genomes are already in the server together with their corresponding bowtie2 indexes, ready to use!

However, we will practice on how to set the PhiX and the Leishmania databases with 2 different approaches:


* PhiX: 

  [iGenomes](https://support.illumina.com/sequencing/sequencing_software/igenome.html) are a collection of reference sequences and annotation files for commonly analyzed organism. 

  Go to the webpage and download the PhiX - Illumina - RTA build with ``wget webaddress`` 

  Uncompress it with ``tar -xvzf file``

  Check that the bowtie2 index is at ``PhiX/Illumina/RTA/Sequence/Bowtie2Index/genome``

* Leishmania 
  [Ensembl](http://protists.ensembl.org/Leishmania_infantum_jpcm5/Info/Index) is a huge source for genomic data (among others).

  Find your way to the Leishmania infantum JPCM5 webpage in Ensembl

  Download ``Leishmania_infantum_jpcm5.ASM287v2.dna.toplevel.fa.gz`` which contains all chromosomes for this protist with ``wget webaddress``

  Build the bowtie2 index using ``bowtie2-build -h``








Open the file and modify the following:

* Comment the ``THREADS 8`` line  (add a ``#`` at the beginning of the line), though this make things quicker, we may overload the server!
* Set the ``DATABASE Human`` to ``/home/erik/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/Bowtie2Index/genome`` 
* Set the ``DATABASE Human`` to ``/home/erik/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/Bowtie2Index/genome`` 


As you can see, 





## QC filtering 

There are several protocols to follow in order to leave only good quality reads. And it is recommended
to perform this step even when the data looks fine. Again, there are different tools to do this, some are specific for certain types of data and some others are quite general. 

Let's run some of them trying to use the same options (whenever possible) so our comparison is as fair as possible.

fastx_clipper


### [FastX](http://hannonlab.cshl.edu/fastx_toolkit/) 

This a collection of command line tools that preprocess FASTA/FASTQ files. We can generate graphs, remove adapters,
trim based on quality, etc. 

Make use of: fastq_quality_filter and fastq_quality_trimmer

### 




F
astQC


 Since we have a lot of samples, it is convenient to 
merge all the reports and stats files. We can achieve this by using :

```
fastqc -o . AS_1_R1_001.fastq.gz 
fastqc -o . AS_1_R2_001.fastq.gz 
multiqc .
```


***
### Next: [QC III: Quality filtering](https://github.com/bcfgothenburg/VT17/wiki/QC-III:-Quality-filtering)
### Previous: [QC II: Quality check](https://github.com/bcfgothenburg/VT17/wiki/QC-II:-Quality-check)