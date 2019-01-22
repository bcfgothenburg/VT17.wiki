### Course: VT17 Bioinformatics in Genomics (SC00027)
<hr>

As with any other sequencing application, whenever we end up with lists of genes, we would like to investigate 
what are their functions and/or to which pathways they belong to. 

## GO analysis assignment with GOrilla

[GOrilla](http://cbl-gorilla.cs.technion.ac.il) is one of many tools for identifying and visualizing enriched GO terms in ranked lists of genes. It can be used in two ways: a) upload two lists, your chosen significant set and a background or b) 
one single ranked list (ranked by p-value).

For the ``two lists`` approach extract the genes from ``VL_vs_Ctrl_DE.txt`` that are significant using the threshold ``padj < 0.05``. If you wish you can set a cut off for fold-change. It is common to set it to ``-1 > log2 foldchange > 1``. Paste your extracted `Ensemble IDs directly into the tool ``GOrilla``. 

As for the _background_ set, you can use the full set of genes in your ``VL_vs_Ctrl_DE.txt``.

You are free to choose to look at all ontologies or choose a main GO class (process, function, or component) to focus on. 

Tick the option to display results with ``REViGO``.

>Q. Does the GO terms relate to the type of disease we are analyzing?

Try the following:

  * Test to look at up-regulated and down-regulated genes separately and see if you get different results from comparing all significant genes together.

  * Test the single ranked list option.

>Q. Are the results the same as when you use the all significant genes together?

[REViGO](http://revigo.irb.hr/) is a tool that cluster and removes redundant GO-terms. From ``GOrilla`` follow the link ``Visualize output in REViGO`` and ``Start Revigo``.  Explore the table of clustered GO terms and different graph options. Note that you can also download R-scripts to plot your data using R locally.  This makes it possible for you to modify the figures if you like. 

## Functional annotation with DAVID

[DAVID](https://david.ncifcrf.gov) is a Database for annotation, Visualization and Integrated Discovery. Try the ``Functional Annotation``.

>Q. What are the differences with GOrilla? 

## GO enrichment analysis with PANTHER

To find which GO terms are over-represented (or under-represented) in a gene set, it is necessary to perform an enrichment analysis. This can be done with [PANTHER](http://geneontology.org/page/go-enrichment-analysis)

>Q. What are the advantages/disadvantages when using PANTHER?

## Pathway Analysis with Ingenuity

The ``Pathway Analysis`` from [Ingenuity](https://www.qiagenbioinformatics.com/product-login/) is another
alternative for functional analysis.

Upload `VL_vs_Ctrl_DE.txt` and perform a ``Core analysis``

>Q. What kind of pathways/functions are significant? Are these related to the type of disease we are analyzing?

>Q. Are the results from the different tools similar? Which is your favorite tool?


***
### Previous: [RNAseq III: Differential expression analysis](https://github.com/bcfgothenburg/VT17/wiki/RNAseq-III:-Differential-expression-analysis)
***
_Created by Katarina Truvé and Marcela Dávila_

