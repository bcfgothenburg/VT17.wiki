### Course: VT17 Bioinformatics in Genomics (SC00027)
<hr>

Due to limit in time, we will be working with chr11. The control sample has already been analyzed, so you will be in charge of analyzing the patient sample. 

Let's start by evaluating the quality of the raw sequencing data in comparison to the trimmed data. Run ``fastqc`` on your patient sample, then trim it with **``$trim_galore``**, using these flags: ``-q 20 --phred33 --fastqc  --gzip --length 20``

>Q. How does the quality look like, before and after trimming? How many reads were trimmed for both the control and the patient sample?

Use the trimmed sample and map it towards ``$chr11_ref`` using ``bwa mem``. Don't forget to:

* Convert your alignment to BAM format
* Add some metadata (``java -jar $picard AddOrReplaceReadGroups``)
* Sort it
* Index it


***
### Next: [Exome III: Alignment processing and variant discovery](https://github.com/bcfgothenburg/HT17/wiki/Exome-III:-Alignment-processing-and-variant-discovery)
### Previous: [Exome I: Intro](https://github.com/bcfgothenburg/HT17/wiki/Exome-I:-Intro)
