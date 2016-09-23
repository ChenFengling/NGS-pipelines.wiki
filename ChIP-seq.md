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
