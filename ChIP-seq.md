This is a ChIP-seq data analysis pipeline.

General Chip-seq pipeline

![](https://github.com/Ts-bioinformatics/shao/raw/master/2013121212511319567.jpg)


This pipeline use mm10 mouse genome and bowtie2 to do the mapping
## 1.Reads quality control (refer to **small skills**)

If it is a sra file,use the following command to  transform them to fastq file

        fastq-dump -O /home/fchen/prdm9/science  SRR1528849.sra 

**tool**:fastqc->cutadapt

        fastqc seqfile

## 2.Bowtie2 mapping
**tool**:bowtie2

prepare genome and index 

download mm10.2bit file from UCSC.

        twoBitToFa mm10.2bit mm10.fa

        bowtie-build mm10.fa mm10

mapping paired end reads 

	bowtie2 -p 8 -x ../0.reference/mouse/mm10B2index/mm10 -1 ${name}_r1_trim.fq -2 ${name}_r2_trim.fq -S ${name}.sam
	samtools view -b -S ${name}.sam > ${name}.bam
	rm ${name}.sam
 
## 3. ChIP-seq QC 
**tool**:ChIPQC

R package **ChIPQC**  use BAM file(generated from bowtie2) and peaks as input to see if ChIP level quality is OK.You can use below command to get a fast report:

	#generate a report for BAM file
	> sample = ChIPQCsample("chip.bam")
	> ChIPQCreport(sample)
## 4. Macs2 peak calling 
**tool**:macs2

        macs2 callpeak  -t ${name}.bam -f BAMPE -n ${name} -g mm  -B
        use --broad when you are dealing with a histome marker.
[more info](https://github.com/taoliu/MACS) 
## 5.Visulization
**tool**:UCSCTools

        #a1.see it on UCSC --signal
        sort -k1,1 -k2,2n sample_treat_pileup.bdg >sample_treat_pileup_sort.bdg
        bedGraphToBigWig sample_treat_pileup_sort.bdg /home/fchen/0.reference/mouse/mm10.chrom.sizes.txt sample.bw
        #a2.see it on UCSC --peak
        cut -f1-3 sample_peaks.narrowPeak>tmp
        sort -k1,1 -k2,2n tmp.sort
        bedToBigBed tmp /home/fchen/0.reference/mouse/mm10.chrom.sizes.txt sample.bb
        #b.see strand on igv  
        ${samtools} sort  sample.bam -o sample_sort.bam
        rm sample.bam
        ${samtools} index sample_sort.bam sample_sort.bam.bai

## 6.Plot heatmap
**tool**:deeptools

	samtools sort input.bam -o outsort.bam
	samtools index outsort.bam
	bamCoverage -b outsort.bam  -o out.bw
	computeMatrix reference-point -S out.bw -R peaks.bed -o outmatrix
	heatmapper -m outmatrix -out out.png
[more info](http://deeptools.readthedocs.io/en/latest/content/list_of_tools.html)

##7.Annotating peak
**tool**:ChIPPeakAnno
##8. GO annotation and Pathway analysis
**tool**:[DAVID](https://david.ncifcrf.gov/tools.jsp)

##9.Identifying motif
**tool**:[MEME Suite](http://meme-suite.org/)

For narrow peaks, you can easily get suitable ranges of sequences with the summits of peaks.And for broad peaks, it will be complicated to get a suitable ranges of sequences.You have to determine ranges with subpeak, TSS, and so on. It depends on your purpose. You can use ChIPPeakAnno package to get sequences around peaks.


# other tips  
## 1. different peaks     
We used MACS2 to identify three types of regions of enrichment: (i) narrow peaks of contiguous enrichment (narrowPeaks) that pass a Poisson p-value threshold of 0.01; (ii) broader regions of enrichment (broadPeaks) that pass a Poisson p-value threshold of 0.1 (using MACS2’s broad peak mode); (iii) gapped/chained regions of enrichment (gappedPeaks) defined as broadPeaks that contain atleast one strong narrowPeak.  

In order to obtain reliable regions of enrichment, we restricted to enriched regions identified using pooled data that were also independently identified in both pseudoreplicates. The coverage and conservation analysis only used histone modification datasets from the Broad Institute Production group.  We used the gappedPeak representation for the histone marks with relatively compact enrichment patterns. These include H3K4me3, H3K4me2, H3K4me1, H3K9ac, H3K27ac and H2A.Z.

For the diffused histone marks, H3K36me3, H3K79me2, H3K27me3, H3K9me3 and H3K9me1, we used the broadPeak representation. These peak calls were not optimally thresholded by design so as to allow for analysis of genomic coverage over a wide range of signal enrichment.  

[the principle of ENCODE peak calling](https://sites.google.com/site/anshulkundaje/projects/encodehistonemods)   
[PNAS paper](https://authors.library.caltech.edu/45939/7/pnas.201318948SI.pdf)   
[a detailed pipe from cli](http://ginolhac.github.io/chip-seq/cli/)