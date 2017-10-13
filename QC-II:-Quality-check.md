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

To run ``fastq_screen`` we need to determine which aligner will be used as well as which databases (or organisms) we want to use. For this exercise we will be using ``bowtie2`` as aligner and _Human, Mouse, PhiX and Leishmania_ as genomes to scan our samples. The _Human_ and _Mouse_ genomes are already in the server together with their corresponding bowtie2 indexes, ready to use! However, we will practice on how to set the _PhiX_ and the _Leishmania_ databases with 2 different approaches.

Create a directory called ``db``, follow the following steps within that directory:


* PhiX: 

  1. [iGenomes](https://support.illumina.com/sequencing/sequencing_software/igenome.html) are a collection of reference sequences and annotation files for commonly analyzed organism. 

  1. Go to the webpage and download the PhiX - Illumina - RTA build with ``wget webaddress`` 

  1. Uncompress it with ``tar -xvzf file``

  1. Check that the bowtie2 index is at ``PhiX/Illumina/RTA/Sequence/Bowtie2Index/genome``

* Leishmania 
  
  1. [Ensembl](http://protists.ensembl.org/Leishmania_infantum_jpcm5/Info/Index) is a huge source for genomic data (among others).

  1. Find your way to the Leishmania infantum JPCM5 webpage in Ensembl

  1. Download ``Leishmania_infantum_jpcm5.ASM287v2.dna.toplevel.fa.gz`` which contains all chromosomes for this protist with ``wget webaddress``

  1. Build the bowtie2 index using ``bowtie2-build -h``

  1. Check that ``*bt2`` files are created


Now that we have all the data needed, we need to tell ``fastq_screen`` where it can find the indexes. Copy the ``fastq_screen.conf.example`` from ``/home/teacher3/doctos``. Have a look and modify the following:

* Set the ``BOWTIE2`` line to ``/usr/local/bin/bowtie2``, uncomment the line
* Set the ``THREADS 8`` line  to ```1``, though this make things quicker, we may overload the server!
* Set the ``DATABASE Human`` to ``/home/erik/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/Bowtie2Index/genome`` 
* Set the ``DATABASE Mouse`` to ``/home/erik/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/Bowtie2Index/genome`` 
* Set the ``DATABASE PhiX`` to ``/your_home_directory/db/PhiX/Illumina/RTA/Sequence/Bowtie2Index/genome``
* Add a new line for Leishmania so it looks like: 

  ``DATABASE<tab>Leishmania<tab>/your_home_directory/db/Leishmania_infantum_jpcm5.ASM287v2.dna.toplevel.fa``  

Create a directory called ``FastQScreen`` and save the results your analyzed samples there. _``fastq_screen`` has not been installed globally, so type **``$fastq_screen``**, this variable contains the path where the tool was installed_

Once you are done, you can run ``multiqc`` on the ``FastQScreen`` to gather your output files. 

>Q. Do you have any contamination in your samples? Does the composition of the samples make sense?


***
### Next: [QC III: Quality filtering](https://github.com/bcfgothenburg/VT17/wiki/QC-III:-Quality-filtering)
### Previous: [QC II: Quality check](https://github.com/bcfgothenburg/VT17/wiki/QC-II:-Quality-check)