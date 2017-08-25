**The aim of this practical is to get familiar with some statistical and bioinformatics methods to analyze QMS data, such as clustering, statistical significance among two groups, graphical representation and pathway analysis.**

## The Data

Your input data should be in the following format: 

.. image:: proteomics.png 

Save it as a tab delimited file (txt).

>Make a note of the number of columns and rows (excluding the header)

## Data preprocessing

Let's read the data into ``R`` so we can process it.

Start ``R``. 

Select the directory where you have stored your data: ``File -> Change dir``  and point where you have your text file stored.

The next command, will read the data into a variable that we can then manipulate and analyze.``header`` tells R that you have headers in your input data, ``sep`` indicates how the columns are identified, in our case with tabs; and ``dec`` indicates the character that is used as decimal point. Check which decimal point you have in your file and use ``dec="."`` if it's a dot, otherwise use:

```r
data <- read.delim("your_input_file.tsv", header=TRUE, sep="\t", dec=",")
```

The ``head`` command above will let you see the first columns of your variables, quite handy if you want to know what is stored in the different variables:
	
```r
head(data)
```

The  ``tail`` command will show you the last lines of your variables:

```r
tail(data)
```
	
In some cases there would be columns and/or rows annotated as ``NA``. These are tricky columns/rows so let's remove them. For instance if you have ``695`` rows and ``8`` columns with data (excluding the header), use:
	
```r
data <- data[1:695,1:8]
```

Check the data with::

```r
head(data)
tail(data)
```
	
Now let's select data columns that have the protein expression:

```r
exp <- data[,3:8] 	
head(exp)
```

Let's add the name of the proteins to each row. We can access them with the ``row.names`` function:

```r
head(data[,1])
row.names(exp) <- data[,1]
head(exp)
```
  
To check how many values (or proteins we have):
 
```r
nrow(exp)
```

It is common that in some experiments, we would have proteins without expression values, it is then necessary to remove those ``NA`` values. We can remove them with
the ``na.omit`` function:

```r
exp <- na.omit(exp)
```
 
>Q. Did you have any NA values? Hint: use ``nrow(exp)``

Sometimes when the data is skewed to the right (as in this case) it is a good idea to log-transform, to get closer to a normal distribution:

```r
exp<-log2(exp)
```

## Principal Component Analysis (PCA)

Now that the data is pre-processed, let's calculate the principal component among the samples. 
PCA is a mathematical procedure which reveals the internal structure of the data, in other words, it explains the variance in the data. 

Since we have the data per protein, and we want to check the difference per sample and not per gene (at least not yet), we need to transpose the data (changing the columns to rows):

```r
exp.t <- t(exp)
head(exp.t)
```
 
We then save the PCA calculation:

```r
exp.t.pc<-prcomp(exp.t, center=TRUE, scale=TRUE)
```

And by plotting it, we can identify which PC's are the ones that explain the variability of most of the data:

```r
plot(exp.t.pc)
```
 
>Q. Which PC's would be important to have a look at?

Now, let's visualize the PCA for the samples:

```r
pc <- exp.t.pc$x
plot(pc[1:4,1], pc[1:4,2], xlim=c(-40,40), ylim=c(-40,40), col="white", xlab="PC1", ylab="PC2")
text(pc[1:3,1], pc[1:3,2], colnames(exp)[1:3])
text(pc[4:6,1], pc[4:6,2], colnames(exp)[4:6], col="red")
```

``xlim`` and ``ylim`` defines the coordinates to be plotted, ``col`` sets the color, while ``xlab`` and ``ylab`` sets the labes for the *x* and *y* axis.
 	
>Q. What can you conclude from this plot?


## Fold change

Fold changes are commonly used in the biological sciences as a mechanism for comparing the relative size of two measurements. 

As a first step, we need to merge our biological replicates, so let's calculate the mean, for both the "plus-oxygen" and the "minus-oxygen", using the ``mean`` function:

```r
mean(as.numeric(exp[1,1:3])) 
```

In principal we would need to do this for every row!, however, R helps us to analyze all the data in one single step. The ``apply`` function tells R to do the same calculation over the entire data (How to use ``apply`` is out of the scope for this practical, but feel free to ask if you are curious):

```r
head(apply(exp[,1:3], 1, mean))
```

Now, we will use ``cbind`` to add the results (in this case the calculated means) as 2 extra columns at the end of our data matrix:
	
```r
cbind(exp, apply(exp[,1:3], 1, mean), apply(exp[,4:6], 1, mean)) -> means
head(means)
```
  
As you can see these last 2 columns have strange column names, so let's modify them with more descriptive ones:

```r
colnames(means)[7:8]<-c("mean_plus", "mean_minus")
head(means)
```
 
Now, let's use the ``foldchange`` function:

```r
install.packages("gtools")
library(gtools) 
foldchange(means[1,7], means[1,8])
```
	
Let's calculate the foldchanges for all the data and add them as a separate colum:

```r
cbind(means, foldchange(means[,7], means[,8])) -> foldchanges
colnames(foldchanges)[9] <- "Fold_change"
head(foldchanges)
```
	
For this example we are going to filter the data with fold changes of ``+/-2``, but in principal you can use any threshold:

```r
foldchanges[ which(foldchanges$`Fold_change` > 2), ]
foldchanges[ which(foldchanges$`Fold_change` < -2), ]
```

Make a note of proteins with high/small foldchanges. 


## Calculating statistical significance

Now that we have identified differentially expressed candidates, it is necessary to determine if these changes are statistically significant, or not.
Let's use the ``t.test`` function:

```r
t.test(foldchanges[1,1:3],foldchanges[1,4:6])
```

``apply`` and ``cbind`` will help us again, to calculate the pvalues for every protein:
	
```r
cbind(foldchanges, apply(foldchanges, 1, function(x) {t.test(x[1:3], x[4:6])$p.value})) -> pvalues
colnames(pvalues)[10] <- "pvalue"
head(pvalues)
```

When we are testing for potential differences between datasets, the incidence of false positives (in this case, peptides that are falsely called differentially expressed when they are not) will increase when we increase the amount of tests performed. It is therefore necessary to perform a multiple testing correction, which will adjust the individual p-value for each peptide while keeping the overall error rate (or false positive rate).

The ``p.adjust`` function harbours several methods to correct our pvalues. In this case we will use the Benjamin and Hochberg test, which deals with the false discover rate (FDR): the expected proportion of false discoveries amongst the rejected null hypotheses:

```r
cbind(pvalues, p.adjust(pvalues$`pvalue`, method="BH")) -> adjusted
colnames(adjusted)[11] <- "fdr"
head(adjusted)
```

>Q. Are the protein candidates you identified before, statistically significant?

To count the number of statistically significant changes, we can:

```r
nrow(adjusted[ which(adjusted$`pvalue` < 0.05), ])
nrow(adjusted[ which(adjusted$`fdr` < 0.05), ])
```

>Q. Why are there less statistically significant changes when we filter our data based on FDR?

Save the results as an Excel file:

```r
write.table(adjusted, file="Any_name_you_want.txt", col.names=TRUE,row.names=TRUE, sep="\t", quote=FALSE)
```
	
## Graphical representation of the data

It is always nice to have a graphical representation of the data. In this case we will create heatmaps, where the individual values will be represented as colors.

First, we need to create a matrix with the data:
 
```r
heatdata <- as.matrix(adjusted[,1:6])
```

And then the heatmap:

```r
heatmap(heatdata, Colv=NA, margins=c(10,5))
```

``Colv`` sets if we want to create a column dendogram while ``margins`` sets a space between the text and the outer margin.

>Q. What can you say from this plot?
	
Now let's create another heatmap where we use only those peptides with a ``p-value <= 0.05``:
	
```r
set <- na.omit(adjusted[ adjusted$`fdr`<=0.05,1:6 ])
heatdata2 <- as.matrix(set[,1:6])
heatmap(heatdata2, Colv=NA, margins=c(10,5))
```

You can save the plots by clicking on ``Plots -> Save as PDF``.

## Pathway analysis

A pathway analysis of our statistically significant proteins would help us to identify relationships, mechanisms, functions and pathways of relevance. To do this we will use IPA (Ingenuity Pathway Analysis). 

Go to IPA's login page (http://www.ingenuity.com/products/login), load the data (the excel sheet where you have calculated the p-values and ratios) and run the ``Core analysis``. Feel free to explore all you want.

