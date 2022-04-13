The project folder is organized as the following:  
-Code    
-Data    
--FastQC Evaluations  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Figures  
--Trimmed Data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Figures  
--MetaQuast Evaluations     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Figures  
--Assembled sequences  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Figures  
--Contigs  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Figures  
--Bins  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Figures  

***
## Week 1:

* Quality control of untrimmed data --> FastQC _~15 min_
* Trimming of untrimmed sequences (RNA+DNA) --> Trimmomatics _~20-30 min(2 cores)_
* Quality control of trimmed data --> FastQC _~15 min(2 cores)_
* Metagenome assembly --> Megahit  _~6 hours(2 cores)_

***

## Week 2:
* Assembly evaluation --> metaQuast _~45 min(2 cores)_
* Create depth file for binning process --> BWA+Metabat _2 h(2 cores)_
* Do binning --> Metabat _~25-30 min(2 cores)_

***

## Week 3:

* Evaluation of binning --> CheckM _~2 h(2 cores)_
* Bin annotation --> Prokka(structural/functional) _1 h(2 cores)_
* RNA mapping to bins --> BWA _~4-6 h(2 cores)_

***

## Week 4:

* Check the coverage --> SAMtools 
* Phylogenetic placement -->Phyloplan _~6 h(2 cores)_

***

## Week 5:

* Extra analyses:
> * Abundance of different organisms/bins.
> * Refine taxonomic ID of assembled genomes.
> * Metabolic pathway reconstructions for chosen bins
> * Analysis of expression data of chosen gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc).
> * Comparisons across bins (pathways, expression certain genes groups, etc).
> * Comparative genomics of bins
> * Ortholog gene clustering of bins

 
***

## Week 6:

* Extra Analyses.

***

## Week 7:

* Finalizing the analyses.
* Report writing.

***

## Week 8:

* Preparation for the presentation.

