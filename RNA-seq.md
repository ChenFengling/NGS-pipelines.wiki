
This is a typical RNA-seq pipeline.
data should be prepared: 1.gene annotation data--hg19.gtf 2.bowtie2 index

## 1.Read quality control
apply **fastqc** tool 

        fastqc -o fastqc 0_1.fq

You will get html files, refer to [fastqc document](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/) to see how to what these results mean and how to deal with them.

## 2.Trim the leading bases
apply **[trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)** tool 

        java -jar  ~/.local/bin/trimmomatic-0.35.jar PE -phred33 ${sample[${i}]}_R1.fq.gz ${sample[${i}]}_R2.fq.gz   ${sample[${i}]}_1P.fq.gz ${sample[${i}]}_1U.fq.gz ${sample[${i}]}_2P.fq.gz ${sample[${i}]}_2U.fq.gz LEADING:15

This tool can deal  with both PE and SE reads 

## 3.Mapping reads 
apply **tophat** tool
refer to [tophat protocal](http://www.nature.com/nprot/journal/v7/n3/full/nprot.2012.016.html) to see detailed information

        tophat  -p 24  -G HG19/hg19.gtf -o output/1_thout HG19/Bowtie2Index/hg19 cut/0_1.fq cut/0_2.fq

## 4.Get gene expression (counts or FPKM)
use **cufflinks** to get FPKM 

        cufflinks -p 24 -o output/0_clout  output/0_thout/accepted_hits.bam

use **HTSeq** to get counts

        python -m HTSeq.scripts.count -s no  output/acndsort0.sam HG19/hg19.gtf  counttable0

## 5.DEG calling
apply **DEseq** or **edgeR** tool

	library(DESeq)
	#condition=factor(c("EMPTY","EMPTY","OE","OE"))
	design=read.table("design.txt",header=TRUE)
	cds = newCountDataSetFromHTSeqCount(design)
	cds = estimateSizeFactors( cds )
	cds = estimateDispersions( cds )
	plotDispEsts( cds )
	res = nbinomTest( cds, "EMPTY", "OE")
	plotMA(res)
	resSig = res[ res$padj < 0.1, ]
	head( resSig[ order(resSig$padj), ] )
	library(edgeR)
	x=count
	group=factor(c(1,1,2,2))
	y <- DGEList(counts=x,group=group)
	y <- calcNormFactors(y)
	design <- model.matrix(~group)
	y <- estimateDisp(y,design)
	fit <- glmQLFit(y,design)
	qlf <- glmQLFTest(fit,coef=2)
	topTags(qlf)
